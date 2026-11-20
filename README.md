# blog-rustfs-s3-backups

Companion code for the blog post
[Setting up RustFS S3 Storage with Docker for Kubernetes Backups](https://webuildyourcloud.com/setting-up-rustfs-s3-storage-with-docker-for-kubernetes-backups/).

It builds the setup from the post on two Ubuntu 24.04 VMs:

- **Backup server (Part 1).** Docker CE, then RustFS 1.0.6 from the post's `docker-compose.yml`, with the root
  credentials in files (`RUSTFS_ACCESS_KEY_FILE`/`RUSTFS_SECRET_KEY_FILE`), the console off and Traefik labels for
  TLS. The role creates the `gitlab-backup`/`keycloak-backup`/`sonarqube-backup` buckets with versioning and the
  post's lifecycle rules (current versions 15 days, noncurrent versions 7 days, expired delete markers removed), and
  one user per backup job with a policy limited to its bucket (list, put, get; no delete).
- **Kubernetes (Part 2).** A single-node k3s cluster with the post's backup CronJob: an init container copies the
  static `rc` binary from `rustfs/rc:v0.1.38`, a `postgres:16.16-alpine` container runs `pg_dump | gzip` under
  `set -eo pipefail`, uploads with `rc put`, and `trap notify_failure EXIT` sends the ntfy alert.

Credentials come from plain Kubernetes Secrets by default. Set `rustfs_backup_secret_source: external-secrets` to get
the post's ExternalSecrets instead (External Secrets Operator and a `vault-backend` ClusterSecretStore must exist,
with the values stored in Vault as the post shows).

## What's in here

| Path | What it does |
| --- | --- |
| `terraform/` | Two Proxmox VE VMs from the Ubuntu 24.04 cloud image (bpg/proxmox provider): `rustfs` and `k8s`. Outputs an Ansible inventory. |
| `ansible/roles/docker_engine` | Docker CE, containerd and the Compose v2 plugin. |
| `ansible/roles/rustfs` | Steps 1-8 of Part 1. Secret files and the data directory are owned by uid/gid 10001 (the container user). It creates the Traefik network if missing, starts RustFS, sets the `rc` alias `local` inside the container, and manages buckets, versioning, lifecycle rules, policies and users with `docker exec rustfs rc`. |
| `ansible/roles/k3s` | k3s v1.37.2+k3s1, Helm v3.19.0, and a virtualenv with the kubernetes Python client. |
| `ansible/roles/rustfs_backup` | Part 2: a namespace per job, the `rustfs-credentials` and `<app>-db-password` Secrets (or ExternalSecrets), and the CronJob. |
| `ansible/site.yml` | RustFS, then k3s, then the CronJobs. |
| `tests/demo-db.yml` | A throw-away `postgres:16.16-alpine` as `gitlab-postgres.gitlab.svc` with 500 rows, for testing without a real GitLab. |
| `tests/verify.yml` | `kubectl create job --from=cronjob/gitlab-backup`, waits for it, checks the log and lists the dump in RustFS. |
| `tests/restore.yml` | The post's restore: streams the newest dump with the job's own user into an empty database and checks the 500 rows. |

## Requirements

- Terraform >= 1.6 and a Proxmox VE API token (only if you want Terraform to create the VMs).
- Ansible >= 2.16 (ansible-core) and the collections in `ansible/requirements.yml`.
- SSH access with sudo to both machines. The Terraform cloud-init user is `ubuntu`.
- Traefik on the backup server with a certificate resolver (see `blog-traefik-letsencrypt-docker`), and DNS for
  `backups.example.com`. Without Traefik, set `rustfs_publish_ports` and point `rustfs_backup_url` at the published
  port.
- An ntfy topic for the failure alerts.

## Quick start

```bash
# 1. Machines (optional; any two Ubuntu 24.04 hosts work)
cd terraform
cp terraform.tfvars.example terraform.tfvars   # fill in endpoint, token, node, IPs, SSH key
terraform init
terraform apply
terraform output -raw ansible_inventory > ../ansible/inventory.yml

# 2. Configuration
cd ../ansible
ansible-galaxy collection install -r requirements.yml
$EDITOR group_vars/all/vars.yml                  # rustfs_host, buckets, users, jobs, ntfy URL
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
$EDITOR group_vars/all/vault.yml                 # root keys, user secret (openssl rand -hex ...), DB password
ansible-vault encrypt group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass

# 3. Optional end-to-end check
ansible-playbook ../tests/demo-db.yml --ask-vault-pass   # only without a real database
ansible-playbook ../tests/verify.yml --ask-vault-pass
ansible-playbook ../tests/restore.yml --ask-vault-pass   # needs the demo database
```

## Variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `rustfs_image` | `rustfs/rustfs:1.0.6` | As in the post |
| `rustfs_root_access_key` / `rustfs_root_secret_key` | from the vault | Root user; never given to the backup jobs |
| `rustfs_host` | `backups.example.com` | Traefik host rule |
| `rustfs_data_dir` | `/data-pool/backups` | Data on the host (a dedicated disk or ZFS dataset) |
| `rustfs_traefik_network` / `rustfs_traefik_certresolver` | `traefik_network` / `production` | Traefik network and resolver |
| `rustfs_publish_ports` | `[]` | Extra published ports, e.g. `["127.0.0.1:9000:9000"]` |
| `rustfs_buckets` | the post's three buckets | `{name, expire_days (15), noncurrent_expire_days (7)}`; all versioned; `expire_days: 0` = no lifecycle rules |
| `rustfs_users` | `gitlab-backup` | `{name, secret_key, bucket}`; gets policy `<name>-rw` |
| `rustfs_backup_url` | `https://{{ rustfs_host }}` | Endpoint the CronJobs upload to |
| `rustfs_backup_ntfy_url` | `https://ntfy.example.com/backups` | ntfy topic for failures |
| `rustfs_backup_jobs` | `gitlab-backup` at 03:00 | `{name, schedule, bucket, access_key, secret_key, db_host, db_user, db_name, db_password, namespace}` |
| `rustfs_backup_secret_source` | `kubernetes` | `kubernetes` (plain Secrets) or `external-secrets` (the post's ExternalSecrets) |
| `rustfs_backup_rc_image` / `rustfs_backup_postgres_image` | `rustfs/rc:v0.1.38` / `postgres:16.16-alpine` | Where `rc` comes from, and the dump image (match your server's major version) |

An existing user keeps its secret: the role does not rotate it. To rotate, remove the user
(`docker exec rustfs rc admin user remove local/ <name>`), change the vault value and re-run.

## Tested

`site.yml` was run against fresh Ubuntu 24.04 systemd containers (Docker 29, k3s v1.37.2+k3s1). The second run
reported `changed=0`. RustFS was reached directly over HTTP (`rustfs_publish_ports`); no Traefik in front.
`tests/demo-db.yml`, `tests/verify.yml` and `tests/restore.yml` passed:
- The job logged `Backup completed successfully`, and the dump was in `gitlab-backup/db/`.
- Restoring it with the job's own user into an empty database gave all 500 rows back.
- A failing run (wrong database password) sent the ntfy alert: `Backup Failed: gitlab-backup`, priority high, tag
  `rotating_light`.

The post itself (Traefik with an ACME certificate, the CronJob over HTTPS, the ExternalSecret with Vault, the
least-privilege checks and the version restore) was tested separately. The `external-secrets` mode of this repo was
not run. ansible-lint (production profile), yamllint, `terraform validate` and tflint are clean. The Terraform code
has not been applied against a real Proxmox cluster.

## License

MIT
