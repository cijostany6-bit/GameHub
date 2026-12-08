# AWS connection & operations — GameHub

> How to connect to, deploy, operate, and verify this project on AWS. This is an **operator guide**, not a claim that any given workstation is currently authenticated.

## Current environment status (this workspace)

- AWS CLI: **installed** (`aws-cli/2.39.3`, `/opt/homebrew/bin/aws`). `aws --version` works.
- Credentials/profile: **not configured in this environment** (`~/.aws` absent, no `AWS_PROFILE`/`AWS_ACCESS_KEY_ID`/`AWS_SESSION_TOKEN` observed). As a result, **`aws sts get-caller-identity` cannot succeed here until you authenticate**.
- Live AWS mutations: **not performed** from this workspace. All steps below are the verified project procedures; run them only from an account/profile you are authorized to use.

## Prerequisites

- AWS account with permissions for CloudFormation, Cognito, S3, CloudFront, EC2, IAM, Route 53, ACM (in `us-east-1` for CloudFront certs), SNS, CloudWatch, Lambda, EventBridge, SSM, and WAFv2 (if edge hardening is enabled).
- GitHub repository admin access to configure the OIDC deploy role variables/secrets (see [Deploy](#cicd-github-oidc-deploy)).
- Docker (for local parity) and Node 22+ for local tooling.

## Regions

| Purpose | Region |
|---|---|
| Primary application stacks (Cognito, site, backend, observability, GitHub OIDC) | `eu-central-1` |
| ACM certificate for CloudFront custom domain | `us-east-1` (CloudFront requirement) — stack `gamehub-dns` |

Always pass `--region eu-central-1` for the primary stacks and `--region us-east-1` for `infra/dns.yaml`.

## 1) Authenticate (AWS IAM Identity Center / SSO recommended)

Configure a named profile (example name `gamehub-prod`) and sign in:

```bash
# One-time profile setup (interactive)
aws configure sso --profile gamehub-prod
#   SSO start URL / SSO region: per your organization
#   Account + role: the account/role that may deploy GameHub
#   Default region: eu-central-1
#   Default output: json

# Sign in (refreshes cached SSO token)
aws sso login --profile gamehub-prod

# Use the profile for subsequent commands
export AWS_PROFILE=gamehub-prod
export AWS_REGION=eu-central-1
```

Alternative (temporary keys for a break-glass session only): `aws configure --profile gamehub-prod` or export `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN`. Prefer SSO; avoid long-lived keys.

## 2) Verify identity and target account

```bash
aws sts get-caller-identity --profile "${AWS_PROFILE:-default}"
# Expect: Account, Arn, UserId for the intended identity

aws configure get region --profile "${AWS_PROFILE:-default}" || echo "$AWS_REGION"
```

**Blocker if this fails:** expired SSO session (`aws sso login`), wrong profile, missing credentials, or no network access to AWS endpoints. Do not proceed with deploys until identity is confirmed.

## 3) CloudFormation stack order (deploy)

All templates live in [`infra/`](../infra/). Stack outputs feed the next stack (no manual id spreadsheet). Record outputs as you go.

```bash
export AWS_REGION=eu-central-1
export ZONE_ID=<route53-hosted-zone-id>   # aws route53 list-hosted-zones

# 1. Cognito user pool + app client
aws cloudformation deploy --region "$AWS_REGION" \
  --stack-name gamehub-cognito --template-file infra/cognito.yaml \
  --parameter-overrides Stage=prod

# Capture: CognitoUserPoolId, CognitoClientId (stack outputs)

# 2. ACM certificate in us-east-1 (DNS validation handled by the stack)
aws cloudformation deploy --region us-east-1 \
  --stack-name gamehub-dns --template-file infra/dns.yaml \
  --parameter-overrides \
    DomainName=gamehub.worldofvpc.online \
    HostedZoneId="$ZONE_ID"

# Capture: CertificateArn

# 3. Site (S3 + CloudFront) — first pass WITHOUT API origin
aws cloudformation deploy --region "$AWS_REGION" \
  --stack-name gamehub-site --template-file infra/site.yaml \
  --parameter-overrides \
    Stage=prod \
    CustomDomain=gamehub.worldofvpc.online \
    CertificateArn=<gamehub-dns CertificateArn> \
    HostedZoneId="$ZONE_ID"

# Capture: BucketName, DistributionId, SiteUrl, DistributionDomain

# 4. Backend EC2 host (compose stack). Requires strong DB passwords.
aws cloudformation deploy --region "$AWS_REGION" \
  --stack-name gamehub-backend --template-file infra/backend.yaml \
  --parameter-overrides \
    Stage=prod \
    CognitoUserPoolId=<pool-id> \
    CognitoClientId=<client-id> \
    SiteOrigin=<https://distribution-domain-or-custom-origin-as-documented> \
    DbPassword=<16+ chars> \
    RootDbPassword=<16+ chars>

# Capture: InstanceId, OriginDomain, PublicIp

# 5. Re-deploy site WITH API origin attached (repeat ALL params — omitted params revert to defaults)
aws cloudformation deploy --region "$AWS_REGION" \
  --stack-name gamehub-site --template-file infra/site.yaml \
  --parameter-overrides \
    Stage=prod \
    BackendOriginDomain=<backend OriginDomain> \
    CustomDomain=gamehub.worldofvpc.online \
    CertificateArn=<gamehub-dns CertificateArn> \
    HostedZoneId="$ZONE_ID"

# Publish static artifact
AWS_REGION=$AWS_REGION ./scripts/deploy-frontend.sh

# 6. Observability (deploy BEFORE agent writes first log line to avoid AlreadyExists log groups)
aws cloudformation deploy --region "$AWS_REGION" \
  --stack-name gamehub-observability --template-file infra/observability.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    Stage=prod \
    InstanceId=<InstanceId> \
    SiteUrl=http://gamehub.worldofvpc.online.s3-website.eu-central-1.amazonaws.com \
    AlarmEmail=<optional-you@example.com>
```

**Notes:** `SiteOrigin`/backend user-data behavior and custom-domain nuances are documented in `infra/backend.yaml` and [ADR-018](decisions.md#adr-018). Tear down in reverse stack order when decommissioning.

## 4) CI/CD (GitHub OIDC deploy)

The deploy workflow (`.github/workflows/deploy.yml`) assumes a scoped IAM role via OIDC (no stored AWS keys) and runs after a successful CI run on `main` for the tested commit.

### One-time infra
Deploy `infra/github-oidc.yaml` (role + trust policy restricted to this repo/branch as defined in the template) and capture the role ARN.

### GitHub repository **variables** (Settings → Secrets and variables → Actions → Variables)
Set (names used by the workflow): `AWS_REGION`, `AWS_DEPLOY_ROLE_ARN`, `SITE_BUCKET`, `DISTRIBUTION_ID`, `INSTANCE_ID`, `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`.

### GitHub repository **secrets**
`SMOKE_USER_EMAIL`, `SMOKE_USER_PASSWORD` — credentials for the dedicated Cognito smoke-test identity used by post-deploy verification (see [ADR-016](decisions.md#adr-016) and [runbook](runbook.md#8-escalation-and-evidence)).

### Manual deploy
`workflow_dispatch` is enabled; it still checks out the intended ref per workflow logic — prefer letting CI gate production.

## 5) Operate and access the host (no SSH)

Administration is via **AWS Systems Manager (SSM)** Session Manager / Run Command. The instance must be SSM-managed (instance profile includes `AmazonSSMManagedInstanceCore`, agent online).

```bash
export AWS_REGION=eu-central-1
INSTANCE_ID=$(aws ec2 describe-instances --region "$AWS_REGION" \
  --filters Name=tag:Name,Values=gamehub-prod* Name=instance-state-name,Values=running \
  --query "Reservations[].Instances[].InstanceId" --output text | awk '{print $1}')

# Interactive shell (requires Session Manager plugin locally for best UX; Run Command works without it)
aws ssm start-session --target "$INSTANCE_ID" --region "$AWS_REGION"

# One-off command
aws ssm send-command --region "$AWS_REGION" --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["docker compose -f /opt/gamehub/docker-compose.yml ps"]' \
  --query Command.CommandId --output text
```

Check command output with `aws ssm get-command-invocation --command-id <id> --instance-id <id>`.

**Readiness/health from your workstation:**
```bash
curl -sS -o /dev/null -w '%{http_code}\n' http://gamehub.worldofvpc.online.s3-website.eu-central-1.amazonaws.com/
curl -sS -o /dev/null -w '%{http_code}\n' http://gamehub.worldofvpc.online.s3-website.eu-central-1.amazonaws.com/api/health
```

## 6) Observability validation

After `gamehub-observability` is deployed and traffic/schedules have run:

```bash
# Alarms present and not stuck in INSUFFICIENT_DATA unexpectedly
aws cloudwatch describe-alarms --region "$AWS_REGION" \
  --alarm-name-prefix gamehub-prod \
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue,Reason:StateReason}" --output table

# Recent metric datapoints (examples)
aws cloudwatch get-metric-statistics --region "$AWS_REGION" \
  --namespace "GameHub/prod" --metric-name Requests \
  --start-time "$(date -u -v-1H +%FT%TZ 2>/dev/null || date -u -d '1 hour ago' +%FT%TZ)" \
  --end-time "$(date -u +%FT%TZ)" --period 300 --statistics Sum

# Invoke canary manually
aws lambda invoke --region "$AWS_REGION" \
  --function-name gamehub-prod-canary --log-type Tail /tmp/canary.out >/dev/null && cat /tmp/canary.out

# Log groups exist with retention
aws logs describe-log-groups --region "$AWS_REGION" \
  --log-group-name-prefix /gamehub/prod --query 'logGroups[].{name:logGroupName,retention:retentionInDays}' --output table
```

See [runbook](runbook.md) for per-alarm response and [slo](slo.md) for objectives.

## 7) Troubleshooting connection/auth issues

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unable to locate credentials` / `ExpiredToken` | No session or expired SSO token | `aws sso login --profile …`, re-export `AWS_PROFILE` |
| `AccessDenied` on a specific API | Role missing permission or wrong account | Confirm `sts get-caller-identity`, review IAM/stack role policies |
| `start-session` fails: target not connected | SSM agent offline, no network path, or missing instance policy | Check instance state, IAM instance profile, VPC endpoints/NAT as applicable; try Run Command to inspect from console/API if permitted |
| CloudFormation `AlreadyExists` for log groups | Agent created groups before observability stack | Deploy observability first; or import/adopt groups per AWS guidance (change-managed) |

## Related documents

- [Runbook](runbook.md) — alarm-by-alarm response
- [Backup, restore & secrets migration](backup-restore-and-secrets.md) — EBS/RDS path and SSM/Secrets Manager migration plan
- [Decisions](decisions.md) — ADRs (Compose parity, MySQL-in-container, OIDC, etc.)
- [Step 4 — auth & live](step-4-auth-and-live.md), [Step 5 — observability](step-5-observability.md)
