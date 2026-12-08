# Backup, restore, and host secrets — readiness plan

> GameHub currently runs MySQL **in a container on the EC2 host** (ADR-002) with a named Docker volume. This document defines **backup/restore readiness** for that reality, the **migration path to RDS** when durability requirements grow, and a **plan to move runtime secrets off plaintext host files** into AWS-managed stores. No live infrastructure changes are made by this document.

## 1) Current state (what exists today)

- **Database:** MySQL 8.4 container; schema seeded from `db/init.sql`; schema evolution via `db/migrations/` and `scripts/migrate.sh`.
- **Persistence:** Docker named volume (see `docker-compose.yml`) on the instance’s root EBS volume (encrypted gp3, per `infra/backend.yaml`).
- **Runtime config:** `/opt/gamehub/.env` is written by EC2 user data at boot (Cognito ids, `CORS_ORIGIN`, DB passwords). File is host-local and **not** in Git/images, but it is still plaintext on disk for the root/compose workflow.
- **Recovery posture:** no automated DB backups, no multi-AZ, no managed patching — explicitly accepted in ADR-002. A host loss without a snapshot/backup means **data loss**.

## 2) Backup readiness (container-on-EC2)

### 2.1 EBS snapshots (host/volume-level)

**Goal:** point-in-time copy of the block device(s) holding Docker volumes.

**Recommended baseline**
- Enable **EBS snapshots** for the root volume (and any separate data volume if introduced later) on a schedule (e.g. daily) with retention aligned to RPO (e.g. 7–30 days).
- Use **AWS Backup** or **Data Lifecycle Manager (DLM)** policies tagged to the GameHub instance/volumes (`Project=GameHub`, `Stage=prod`).
- Prefer **application-consistent** practices for MySQL: snapshot during low write activity and/or after `FLUSH TABLES WITH READ LOCK` in a controlled window; at minimum, document that snapshots are crash-consistent and validate restores.

**Operator checks**
```bash
# Identify volumes attached to the instance
aws ec2 describe-instances --region eu-central-1 --instance-ids <i-...> \
  --query 'Reservations[].Instances[].BlockDeviceMappings[].Ebs.VolumeId' --output text

# List recent snapshots for a volume
aws ec2 describe-snapshots --region eu-central-1 --owner-ids self \
  --filters Name=volume-id,Values=<vol-...> \
  --query 'Snapshots | sort_by(@,&StartTime)[-5:].{Id:SnapshotId,Time:StartTime,State:State}' --output table
```

### 2.2 Logical database backups (recommended complement)

EBS alone can be coarse for a single database. Add **logical dumps** for faster, portable restores:

- Run `mysqldump --single-transaction --routines --triggers` (or equivalent) against the running MySQL container on a schedule (cron on host via SSM Run Command, or a sidecar/job).
- Encrypt and store dumps in **S3** with SSE-KMS, versioning, lifecycle/retention, and least-privilege IAM (write-only from host role if possible; read restricted to restore operators).
- Record: dump frequency, retention, encryption key, and tested restore procedure.

**Example (manual, from host over SSM session)**
```bash
cd /opt/gamehub
docker compose exec -T db mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases gamehub \
  | gzip > /tmp/gamehub-$(date -u +%Y%m%dT%H%M%SZ).sql.gz
# Upload to a dedicated backup bucket (operator-managed) — do not commit dumps
```

## 3) Restore procedures

### 3.1 Restore from EBS snapshot

1. **Decide scope:** whole root volume restore (fastest to return to prior host state) vs attach a restored volume and copy only MySQL data.
2. **Create volume from snapshot** in the same AZ (or copy snapshot if AZ/region constraints apply).
3. **Stop writes:** stop the compose stack (`docker compose down`) to avoid divergence.
4. **Attach/mount** restored volume (or replace root via AMI/instance workflow — higher risk; practice in non-prod first).
5. **Start stack**, run `./scripts/migrate.sh` only if schema must catch up to application revision (migrations are checksummed/idempotent as designed).
6. **Validate:** `GET /api/ready`, smoke checks, spot-check critical rows/counts, confirm alarm/canary recovery.

### 3.2 Restore from logical dump

1. Provision empty DB (same MySQL major/minor line as source when possible).
2. `gunzip -c dump.sql.gz | docker compose exec -T db mysql -u root -p"$MYSQL_ROOT_PASSWORD"`
3. Run migrations if restoring an older schema snapshot to a newer app revision.
4. Validate as above.

### 3.3 Restore drill (readiness evidence)

- **Quarterly (minimum):** perform a restore into an isolated environment (or a cloned host/stack) and record: time to restore (RTO), data point achieved (RPO), and gaps found.
- Track drills in ops notes/tickets; a backup that has never been restored is unproven.

## 4) Migration path to RDS (managed database)

When cost/ops trade-off changes (need automated backups, Multi-AZ, managed patching, point-in-time recovery):

1. **Provision** Amazon RDS for MySQL in `eu-central-1` (Multi-AZ for HA), parameter group aligned with workload, storage autoscaling as needed, automated backups + PITR window per policy.
2. **Network:** place RDS in private subnets; allow ingress from the app host/security group only (no public DB).
3. **Secrets:** store master/app credentials in **AWS Secrets Manager** (rotation policy where applicable); remove plaintext DB passwords from host `.env` (see §5).
4. **Migrate data:** dump/restore or AWS DMS for cutover; schedule a write freeze window for consistency.
5. **Cutover:** update compose/app config to point `DB_HOST`/credentials to RDS endpoint; deploy; run smoke + `GET /api/ready`.
6. **Decommission** in-container MySQL only after validation and a fallback snapshot/export exist.
7. **Update docs:** ADR (superseding/augmenting ADR-002), runbook, and observability (RDS metrics/alarms).

## 5) Host secret migration to SSM Parameter Store / Secrets Manager

### 5.1 Target end state

- **Secrets Manager:** DB passwords (and any future API secrets) with encryption, access audit, and optional rotation.
- **SSM Parameter Store:** non-secret configuration if desired (e.g. feature flags) — not required; keep secrets in Secrets Manager.
- **Host bootstrap:** instance role granted `secretsmanager:GetSecretValue` (and `kms:Decrypt` if CMK) scoped to specific secret ARNs; user data or an entrypoint script fetches secrets at boot/deploy time and materializes env for Compose **without** baking secrets into the AMI or git.
- **CI/CD:** continue using OIDC; never store DB passwords in GitHub secrets unless explicitly required and scoped — prefer runtime fetch on host via IAM.

### 5.2 Migration steps (staged, low risk)

1. **Create secrets** (one per logical secret or a structured JSON secret) in `eu-central-1`: e.g. `gamehub/prod/db-app`, `gamehub/prod/db-root`.
2. **Attach IAM policy** to `gamehub-<stage>-ec2-role` allowing `secretsmanager:GetSecretValue` on those ARNs only (and KMS decrypt on the key).
3. **Update boot/deploy path:** replace heredoc plaintext in user data / rollout with a fetch step (AWS CLI `secretsmanager get-secret-value` or a small helper) that writes a root-only env file or passes env to Compose.
4. **Rotate values** after cutover (generate new strong passwords, update secret, restart DB/users as required) — plan for a brief maintenance window if credentials change.
5. **Remove plaintext sources:** stop passing passwords as long-lived stack parameters stored outside a secure change process; prefer dynamic references/secure pipelines where feasible.
6. **Validate:** redeploy, confirm `/api/ready`, confirm no secrets in git, images, or CloudFormation console-echoed outputs.

### 5.3 Interim hardening (until migration)

- Restrict host access to SSM principals only; keep EBS encrypted (already in template).
- Treat `/opt/gamehub/.env` permissions as sensitive (`root` readable only where possible).
- Rotate DB/Cognito-related operational credentials on personnel/process changes.

## 6) Readiness checklist

- [ ] EBS snapshot policy (AWS Backup/DLM) enabled and tagged
- [ ] Logical DB dump job to encrypted S3 with retention
- [ ] Restore drill completed and documented (RTO/RPO)
- [ ] RDS migration decision recorded (date/trigger) even if deferred
- [ ] Secrets Manager secrets created + instance role scoped + boot path updated
- [ ] Plaintext host secrets removed/rotated after migration
