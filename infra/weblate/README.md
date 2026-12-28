# Weblate

[Weblate](https://docs.weblate.org/) is deployed with the upstream
[Weblate chart](https://github.com/WeblateOrg/helm) and managed by Argo CD
(`infra/argo-apps/weblate.yaml`, automated sync).
Renovate opens PRs for new chart versions.

| | |
|---|---|
| URL | `https://translate.commitglobal.org` (ingress-nginx, `letsencrypt` issuer) |
| Namespace | `weblate` |
| Weblate pod | 1 replica (web + Celery in one container), `Recreate` strategy |
| Database | Existing PostgreSQL on the old server (not managed here) |
| Cache | Bundled Valkey subchart, no persistence (cache + task queue) |
| Data volume | PVC `weblate`, 10Gi RWO, mounted at `/app/data` |

## Configuration

- **Non-secret settings**: `extraConfig` in `helm-chart-values/values.yaml`
  (env vars from the
  [Docker environment reference](https://docs.weblate.org/en/latest/admin/install/docker.html#docker-environment)).
- **Secret settings** (`WEBLATE_*` client secrets, tokens): the `weblate-env`
  Secret. Every key becomes an env var.
- **Python settings** not covered by env vars: `configOverride` (unused for now).
  It runs after Weblate's env-based settings.

## Secrets

Both Secrets are SealedSecrets. Plaintext templates live in gitignored folders
next to this file: fill them in and seal them with the command at the top of
each template. The sealed files must stay directly in `infra/weblate/`: Argo CD
applies only that folder's top level, not its subfolders.

`weblate-credentials` (sealed into `credentials-sealed-secret.yaml`), used through the
chart's `existingSecret`, which requires all seven keys:

| Key | Used for |
|-----|----------|
| `postgresql-user` / `postgresql-password` | Existing Weblate database |
| `redis-password` | Bundled Valkey and Weblate (same key for both) |
| `email-user` / `email-password` | Dedicated SES SMTP credentials |
| `admin-user` | Admin display name (`WEBLATE_ADMIN_NAME`) |
| `admin-password` | **Keep empty.** A non-empty value resets the `admin` user's password on every start |

`weblate-env` (sealed into `env-sealed-secret.yaml`): loaded as env vars into
the Weblate container.

| Key | Used for |
|-----|----------|
| `DB_HOST` / `DB_NAME` | Existing database, referenced as `$(DB_HOST)` and `$(DB_NAME)` in the values file |
| `EMAIL_HOST` / `EMAIL_PORT` | SES SMTP endpoint (`email-smtp.eu-central-1.amazonaws.com`, `587`) |
| `SERVER_EMAIL` / `DEFAULT_FROM_EMAIL` | Sender addresses, verified in SES |
| `WEBLATE_GITHUB_HOST` / `WEBLATE_GITHUB_USERNAME` / `WEBLATE_GITHUB_TOKEN` | Opening GitHub pull requests (see below) |
| `WEBLATE_SOCIAL_AUTH_GOOGLE_OAUTH2_KEY` / `_SECRET` / `_WHITELISTED_DOMAINS` | Google login (see below) |
| `SENTRY_DSN` | Sentry error reporting (environment defaults to the site domain) |
| any `WEBLATE_*` | Other secret Weblate settings, e.g. social auth client secrets |

The chart always renders the email and database settings as plain env values,
and a plain `env` entry wins over a Secret loaded with `envFrom`. So the values
file sets them to `$(EMAIL_HOST)`, `$(DB_HOST)` and so on, which Kubernetes
fills in from `weblate-env` when the container starts. A missing key is not an
error: the literal `$(NAME)` text is used instead, so check all six keys exist.

## Google login

Sign-up is closed except through Google (`WEBLATE_REGISTRATION_ALLOW_BACKENDS`).
The OAuth client ID (`WEBLATE_SOCIAL_AUTH_GOOGLE_OAUTH2_KEY`), client secret
(`_SECRET`) and allowed account domains (`_WHITELISTED_DOMAINS`, which limit
login as well as sign-up) are all in `weblate-env`.
The Google client (web application) must list this authorized redirect URI:

    https://translate.commitglobal.org/accounts/complete/google-oauth2/

Reusing the old instance's client works: add the redirect URI there if the
hostname changed. Existing users keep their Google association, since it is
stored in the restored database.

## GitHub pull requests

`WEBLATE_GITHUB_HOST`, `WEBLATE_GITHUB_USERNAME` and `WEBLATE_GITHUB_TOKEN` are
all in `weblate-env`. The token must belong to that user and
needs read and write access to **Contents** and **Pull requests** (forking
private repositories may also need **Administration**). A fine-grained token
covers a single organization only.

These credentials only make pull requests available. Each component opens them
once its version control system is set to **GitHub** in the Weblate UI;
components set to **Git** keep pushing directly over SSH.

## What lives on the data volume

| Path | Contents | Lost if the volume is lost? |
|------|----------|------------------------------|
| `secret` | Django secret key | Sessions and signed links break |
| `ssh/` | Weblate's SSH key, used to push to GitHub | Pushes fail until a new key is added to the GitHub user |
| `media/` | Screenshots and other uploads | Gone (the database still references them) |
| `vcs/` | Git checkouts of all components | Re-cloned, but commits not yet pushed are lost |

## Cutover from the old instance

The old instance's database is kept; only its data dir (`/app/data`) is copied
over. On first start Weblate migrates the database from
5.17.1 to the chart's version, so the old instance can't use it afterwards.

### PR 1: everything except the Weblate pod

1. Fill in and seal both Secrets.
2. Make sure the old server's PostgreSQL (firewall and `pg_hba.conf`) accepts
   connections from the cluster nodes' public IPs.
3. Merge PR 1 (`replicaCount: 0`). Argo CD syncs it automatically and creates
   Valkey, the PVC and the ingress. The certificate is issued through Route53
   DNS01, so it works before DNS points here.

### Restore the data

1. On the old instance, wait for the Celery queues to empty
   (`weblate celery_queues`).
2. Stop the old Weblate (web and Celery). Keep its PostgreSQL running, so the
   data dir matches the live database.
3. On the old server, archive the data dir (`/app/data` inside the container;
   use the host path of its volume) and copy the archive to your machine:

   ```bash
   tar -C <old-data-dir> -czf weblate-data.tgz .
   ```

4. Copy it into the PVC through a temporary pod running as uid 1000, the user
   the Weblate image runs as:

   ```bash
   kubectl -n weblate apply -f - <<'EOF'
   apiVersion: v1
   kind: Pod
   metadata:
     name: weblate-restore
   spec:
     securityContext:
       runAsUser: 1000
       runAsGroup: 1000
       fsGroup: 1000
     containers:
       - name: restore
         image: busybox:1.37
         command: ["sleep", "3600"]
         volumeMounts:
           - name: data
             mountPath: /app/data
     volumes:
       - name: data
         persistentVolumeClaim:
           claimName: weblate
   EOF
   kubectl -n weblate wait --for=condition=Ready pod/weblate-restore --timeout=5m
   kubectl -n weblate cp weblate-data.tgz weblate-restore:/tmp/weblate-data.tgz
   kubectl -n weblate exec weblate-restore -- tar -xzf /tmp/weblate-data.tgz -C /app/data
   kubectl -n weblate exec weblate-restore -- ls -la /app/data /app/data/ssh
   kubectl -n weblate delete pod weblate-restore
   ```

   Keep the `ssh/` folder from the archive in the team password manager, then
   delete the local copy.

### PR 2: start Weblate

Sync is automated: merging starts Weblate and migrates the database, so finish
the restore first.

1. Set `replicaCount: 1` and merge. Follow the pod logs: the first start
   runs the database migration. The liveness probe restarts the pod after about
   10 minutes (300s delay, then 10 failed checks 30s apart). If the migration
   needs longer, raise `livenessProbe.initialDelaySeconds` for the first start.
2. Point `translate.commitglobal.org` at the ingress-nginx load balancer.
3. Check that you can log in, the projects and screenshots are there, and
   pushing a component to GitHub works over SSH.
4. If the old database had no user named `admin`, the first start creates one
   with a random password. Delete or disable it.

## Upgrades

Renovate bumps the chart version in `infra/argo-apps/weblate.yaml`. Each bump
usually changes the Weblate version, and the pod migrates the database on start
(`Recreate`, so a few minutes of downtime). Read the
[release notes](https://docs.weblate.org/en/latest/changes.html) before merging:
sync is automated.
