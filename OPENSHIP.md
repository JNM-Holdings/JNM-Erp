# Deploy with OpenShip

`openship.json` points OpenShip at `compose.openship.yaml`, a single-file production stack for ERPNext: MariaDB, Redis cache, Redis queue, configurator, backend, frontend, websocket, two queue workers, scheduler, site creation, and migrations.

## Requirements

- An **x86_64 (amd64) Linux server** is recommended. Upstream `compose.yaml` pins `linux/amd64`, and OpenShip ignores Compose `platform` and uses the host architecture. `frappe/erpnext:v16.63.0` also publishes arm64 manifests, but arm64 is not what the upstream production Compose file pins.
- **2 vCPU, 4 GB RAM, 50 GB SSD minimum** per frappe_docker's server guidance; **4 vCPU, 8 GB RAM, 80 GB SSD recommended** for a single busy site.
- **Self-hosted OpenShip** with a destination that runs Docker, either local to the controller or a connected Linux server. Self-hosted Docker destinations provide full Compose volume semantics, so the shared `sites`, `db-data`, and `redis-queue-data` volumes work normally. OpenShip installs Docker, Git, OpenResty, and Certbot on the target as needed.
- If the OpenShip controller and ERPNext share one machine, size for both. The Compose-mode controller also runs the API, dashboard, PostgreSQL, Redis, and OpenResty, so 8 GB or more total is sensible; a separate controller or connected server keeps the ERPNext host clean.
- Self-hosted OpenShip has no running-service count restrictions. The stack's 12 services are fine.

## First deploy

1. In OpenShip, create a project from this repository. OpenShip reads `openship.json` and uses `composePath: compose.openship.yaml`.
2. Choose the destination: **Local** (the OpenShip controller host) or a **connected server**.
3. Set these project environment variables (mark `DB_PASSWORD` and `ADMIN_PASSWORD` as secrets):

   | Variable         | Required                    | Purpose                                                                                                       |
   | ---------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------- |
   | `DB_PASSWORD`    | Yes                         | MariaDB root password. The deploy is blocked until it is set.                                                 |
   | `ADMIN_PASSWORD` | For automatic site creation | ERPNext `Administrator` password.                                                                             |
   | `SITE_NAME`      | For automatic site creation | Public hostname, for example `erp.example.com`. It must exactly match the hostname users open in the browser. |

   Optional variables:

   | Variable                                                   | Default          | Purpose                                                                                                                                 |
   | ---------------------------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
   | `ERPNEXT_VERSION`                                          | `v16.63.0`       | Image tag. Pinned as the default in `openship.json`.                                                                                    |
   | `MIGRATE_SITES`                                            | `false`          | Set `true` for one deploy to run `bench --site all migrate`.                                                                            |
   | `CUSTOM_IMAGE`, `CUSTOM_TAG`                               | `frappe/erpnext` | Point the stack at a custom image built from this repository.                                                                           |
   | `FORWARDED_ALLOW_IPS`                                      | `*`              | Gunicorn forwarded-header trust. Keep `*` for this controlled stack or set a narrower list.                                             |
   | `GUNICORN_WORKERS`, `GUNICORN_THREADS`, `GUNICORN_TIMEOUT` | `2`, `4`, `120`  | Backend tuning.                                                                                                                         |
   | `HTTP_PUBLISH_PORT`                                        | `8080`           | Host loopback port for `frontend`.                                                                                                      |
   | `FRAPPE_SITE_NAME_HEADER`                                  | `$host`          | Header used to resolve the Frappe site. Leave the default so the public hostname selects the site.                                      |
   | `UPSTREAM_REAL_IP_ADDRESS`                                 | `172.16.0.0/12`  | CIDR OpenShip's edge uses to reach `frontend`. Set this to the actual edge source CIDR if Frappe logs all clients as the proxy address. |

4. Deploy to the server.
5. Add the domain to the **`frontend` service**, container port **8080** (for example `erp.example.com`). OpenShip verifies DNS and issues TLS. The domain must match `SITE_NAME`; `FRAPPE_SITE_NAME_HEADER=$host` uses the request hostname to find the site.
6. If `SITE_NAME` was not set when the domain became known, set it to the domain and redeploy. The `create-site` service runs `bench new-site` on the next deploy.
7. Verify:
   - The `create-site` service log shows `Creating ERPNext site <domain>`.
   - `https://<domain>` loads the ERPNext login page.
   - Log in as `Administrator` with `ADMIN_PASSWORD`.
   - Realtime updates work (the `frontend` nginx proxies `/socket.io` to `websocket`).

## Site creation without the environment variables

If you leave `SITE_NAME` or `ADMIN_PASSWORD` unset, `create-site` skips and exits successfully. Create the site once from the OpenShip service terminal on **`backend`**:

```bash
bench new-site --mariadb-user-host-login-scope=% \
  --db-root-username=root \
  --db-root-password='<DB_PASSWORD>' \
  --admin-password='<ADMIN_PASSWORD>' \
  --install-app erpnext \
  --set-default erp.example.com
```

The `sites` volume is shared by `backend`, `frontend`, `websocket`, workers, and `scheduler`, so the site is visible to every service immediately.

## Upgrades

1. Take a backup (see below).
2. Change `ERPNEXT_VERSION` (or `CUSTOM_IMAGE` / `CUSTOM_TAG`) in the OpenShip environment.
3. Set `MIGRATE_SITES=true`.
4. Redeploy and confirm the `migrator` log reports `Migrating all sites` and finishes successfully.
5. Set `MIGRATE_SITES=false` so later deploys do not migrate automatically.

The image tag is frozen into each OpenShip deployment snapshot, so rollback restores the previous application image. Rollback does not undo database migrations; restore the matching backup if a schema rollback is required.

## Backups

- Add an OpenShip backup policy for the `db` service (`db-data` volume) and for `sites`, writing to an external S3-compatible or SFTP destination.
- For a Frappe logical backup, run this from the `backend` service terminal:

  ```bash
  bench --site all backup --with-files
  ```

  `--with-files` includes uploaded public and private files, matching the repository's backup guide. The archive is written under `sites/<site>/private/backups`. Copy it to external storage, or use the repository's `push_backup.py` helper from the same container.

## Adding HR & Payroll (Custom Image)

This repository builds a multi-architecture custom image (`ghcr.io/jnm-holdings/jnm-erp`) from [`apps.json`](apps.json) via [`.github/workflows/build-custom-image.yml`](.github/workflows/build-custom-image.yml). It pins the exact running framework and ERPNext versions alongside Frappe HRMS:

- `frappe`: `v16.65.0`
- `erpnext`: `v16.63.0`
- `hrms`: `v16.61.0`

Published tags: `v16.63.0-hrms-v16.61.0` (pinned) and `v16-hrms` (rolling v16).

### Production rollout checklist

1. **Back up everything off-server first.** Run `bench --site all backup --with-files` in the `backend` terminal, download the backup files from `sites/<site>/private/backups`, and ensure your OpenShip `db-data` and `sites` volume backups are current. Rolling back the container image does not undo database schema changes made by `install-app hrms`.
2. **Ensure GHCR image pull access.** If the `ghcr.io/jnm-holdings/jnm-erp` package on GitHub is private, either make the package public or configure GHCR registry credentials in OpenShip before deploying.
3. **Switch OpenShip to the custom image.** In your OpenShip project environment variables, set:
   - `CUSTOM_IMAGE=ghcr.io/jnm-holdings/jnm-erp`
   - `CUSTOM_TAG=v16.63.0-hrms-v16.61.0`
   - `MIGRATE_SITES=false`
4. **Deploy.** During startup, `configurator` updates `sites/apps.txt`, `entrypoint.sh` relinks `sites/assets`, and `create-site` skips your existing site.
5. **Install `hrms` on your live site.** Open the OpenShip service terminal on **`backend`** and run:

   ```bash
   bench --site <your-site-name> set-maintenance-mode on
   bench --site <your-site-name> install-app hrms
   bench --site <your-site-name> migrate
   bench --site <your-site-name> clear-cache
   bench --site <your-site-name> clear-website-cache
   bench --site <your-site-name> set-maintenance-mode off
   ```

6. **Restart the stack once in OpenShip** (keeping `MIGRATE_SITES=false`) so long-lived `backend`, `queue-short`, `queue-long`, `scheduler`, and `websocket` processes load HRMS hooks and scheduled jobs.
7. **Verify:**
   - `bench --site <your-site-name> list-apps` lists `frappe`, `erpnext`, and `hrms`.
   - Desk shows the **HR** and **Payroll** workspaces, and `/hrms` and `/roster` load cleanly.

## Notes

- OpenShip's edge owns ports 80 and 443. This stack does not include the repository's Traefik or nginx-proxy overrides.
- TLS terminates at the OpenShip edge. `TRUST_UPSTREAM_FORWARDED_PROTO=on` lets the `frontend` container keep `https://` links, OAuth redirects, and secure cookies correct.
- Because several services share the writable `sites` volume, OpenShip replaces this stack without overlapping old and new containers. Expect a short interruption during deploy.
- To use extra Frappe apps, build an image with this repository's `docker-bake.hcl` or GitHub Actions workflow, push it to a registry, and set `CUSTOM_IMAGE` and `CUSTOM_TAG` in OpenShip. Do not rely on OpenShip to build `images/layered/Containerfile` directly, because it uses a BuildKit secret for `apps.json` and Compose secrets are not modeled by OpenShip.
