# Hosting SuiteCRM on CapRover — Deployment Guide

SuiteCRM 7.8.2 • PHP 7.4.33 (PHP2Shell backport) • MySQL 5.5

Complete step-by-step deployment guide for containerising SuiteCRM 7.8.2 and MySQL 5.5 on CapRover. Includes image build/push, database setup, dump import, Azure Files upload-share mounting, domain + HTTPS, and verification.

## Contents

- Step 0 — Stage everything from the source host
- Step 0b — Mount the Azure upload share (required, before deploying)
- Step 1 — Build and push the two images
- Step 2 — The MySQL app (do this first)
- Step 3 — Import the dump
- Step 4 — The CRM app
- Step 5 — Seed the migrated runtime data
- Step 6 — The domain and HTTPS
- Verify
- Things that will bite you

---

## Prerequisites

- A working CapRover server; root domain set; `captain.<root-domain>` reachable.
- **DNS:** an `A` record for `crm.anaxee.com` → the CapRover server IP, plus the wildcard the root domain needs.
- **Ports `80/tcp` and `443/tcp` open** — `80` is required for the HTTP-01 certificate challenge.
- **Docker on a build host.** (This source box has no Docker at all — build on the new host.)
- CapRover CLI: `npm install -g caprover`, then `caprover login -u https://captain.<root>`
- Staged data from the source host (Step 0 below).

---

## Step 0 — Stage everything from the source host

On **this** box (read-only against the running system):

```bash
cd /root/containerize
./scripts/01-stage-export.sh
rsync -avhP stage-crm/ newhost:/opt/containerize/stage-crm/
```

Produces `stage-crm/db/*.sql.gz` (the dump), `stage-crm/code/suiteCRM-*.tar.gz` (the code), `stage-crm/state/runtime/*.tar.gz` (cache/logs/db-backup) and `stage-crm/env.dbpass` (the DB password, mode 0600).

It also writes `stage-crm/state/mounts.txt` + `state/smbcredentials/`, because **the upload directory is an Azure Files share, not local disk** — see the next step.

---

## Step 0b — Mount the Azure upload share (required, do this before deploying)

`config.php`'s `upload_dir` (`349b-upload2s3/`) is a CIFS mount on the source host holding **~299 GB / 248,795 attachments**. It is deliberately **not copied** by the migration. Mount it on the CapRover host instead:

```bash
cd /opt/containerize
sudo ./scripts/03-restore-mounts.sh
```

This installs the SMB credentials, mounts the share at **`/mnt/crm-uploads`**, adds an fstab entry so it survives reboots, and **exits non-zero if the share comes up empty** (wrong credentials / share name → every attachment would 404).

> Mount it at `/mnt/crm-uploads`, **not** inside any application tree. A 5T network mount sitting in a directory that gets rebuilt is a footgun.

If you mount it somewhere else, say so consistently:

```bash
sudo UPLOADS_HOST_PATH=/data/crm-uploads ./scripts/03-restore-mounts.sh
```

---

## Step 1 — Build and push the two images

```bash
cd /opt/containerize          # the copy on the new host
REG=docker.io/<your-user> ./caprover/build-and-push.sh
```

This builds and pushes:

- **`$REG/anaxee-php:7.4`** — PHP 7.4.33 compiled with the sha256-pinned PHP2Shell backport. The build **fails** unless `zend_mm_safe_error_ex` is present in both the CLI binary and `libphp7.so`, so a green build means the patch landed.
- **`$REG/anaxee-mysql:5.5`** — `mysql:5.5` + the shared `mysql/my.cnf` (server-side `max_allowed_packet`, `sql_mode`, charset, InnoDB sizing).

Then wire the base image into the app definition — set the `FROM` line near the top of `caprover/crm/Dockerfile`:

```dockerfile
FROM docker.io/<your-user>/anaxee-php:7.4
```

> CapRover does not reliably forward build args, so the default on that line is what actually gets used.

**Registry visibility:** public repos need nothing extra. If you push **private**, add pull credentials in the dashboard under **Cluster → Registries** *before* creating the apps, or the pulls fail.

---

## Step 2 — The MySQL app (do this first)

1. Dashboard → **New App**, name it e.g. `mysql-crm`. (Pick one name and use it everywhere below.)
2. In **App Config**, mark it **“Do not expose as web app”** — a database must not sit behind the public nginx. Leave the HTTP port unset.
3. **Persistent Directories** → add container path **`/var/lib/mysql`**. This is the entire database; without it a redeploy loses all data.
4. **Environment Variables:**

   | Key | Value |
   |-----|-------|
   | `MYSQL_ROOT_PASSWORD` | a long random string |
   | `MYSQL_DATABASE` | `anaxeecr_crm` |
   | `MYSQL_USER` | `anaxeecrm` |
   | `MYSQL_PASSWORD` | **the same value as `CRM_DB_PASS`** from `stage-crm/env.dbpass` |

5. Deploy the image:

   ```bash
   caprover deploy -a mysql-crm -i docker.io/<your-user>/anaxee-mysql:5.5
   ```

   (Deploying does **not** reset the env vars / persistent directory you set.)

The official MySQL image creates `MYSQL_USER` **`@'%'`** — i.e. reachable over the network from the `crm` app — with `ALL` rights on `MYSQL_DATABASE` only. That is exactly what the app needs and it means **no init SQL is required** (this path avoids the `CHANGE_ME_CRM` placeholder problem the compose stack has in `mysql/init/01-grants.sql`).

Give the app roughly **2 GB**: `my.cnf` sizes `innodb_buffer_pool_size = 1024M` plus `key_buffer = 64M`.

Watch the logs until it reports it is ready:

```bash
docker service logs captain_mysql-crm --since 5m
```

### Verify the settings actually took effect

```bash
docker exec -i <mysql-container> mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N -e \
  "SHOW VARIABLES WHERE Variable_name IN ('max_allowed_packet','sql_mode','character_set_server','version');"
```

Expect `max_allowed_packet = 536870912` (512M), `sql_mode = ''`, `character_set_server = utf8`, `version = 5.5.x`. The **512M packet size is not optional** — see the warning in `mysql/my.cnf`.

---

## Step 3 — Import the dump

The dump has **no `CREATE DATABASE` and no `USE`**, so it must be imported against an explicit database name.

```bash
DUMP="$(ls -1t stage-crm/db/*.sql.gz | head -1)"
echo "importing $DUMP  (360M source / 8.9GB SQL -- several minutes)"

gzip -dc "$DUMP" | docker exec -i <mysql-container> \
  mysql -uroot -p"$MYSQL_ROOT_PASSWORD" \
        --default-character-set=utf8 \
        --max_allowed_packet=512M \
        anaxeecr_crm
```

Idempotence / sanity check (re-run safe — skip if it already has rows):

```bash
docker exec -i <mysql-container> mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N -e \
  "SELECT COUNT(*) FROM anaxeecr_crm.accounts;"
```

---

## Step 4 — The CRM app

### 4a. Put the code in the build context

CapRover builds from `caprover/crm/`, so the SuiteCRM tree must be there:

```bash
tar -xzf stage-crm/code/suiteCRM-*.tar.gz -C caprover/crm/
ls caprover/crm/suiteCRM/index.php     # must exist
```

`caprover/crm/.dockerignore` keeps the ~700MB of runtime state out of the image (the same file the compose app uses).

### 4b. Create the app and configure it

1. **New App**, name e.g. `crm`.
2. **Container HTTP Port = `80`** (Apache listens on 80; the process binds `0.0.0.0`).
3. **Environment Variables** — these are what `docker-entrypoint.sh` writes into `config.php` on every start:

   | Key | Value |
   |-----|-------|
   | `DB_HOST` | the MySQL app's name, e.g. `mysql-crm` |
   | `DB_NAME` | `anaxeecr_crm` |
   | `DB_USER` | `anaxeecrm` |
   | `DB_PASS` | from `stage-crm/env.dbpass` (`CRM_DB_PASS`) |
   | `SITE_HOST` | `crm.anaxee.com` |
   | `SITE_URL` | `https://crm.anaxee.com/` |
   | `UPLOADS_MOUNT` | `required` — refuse to boot if the Azure share is absent |

4. **Persistent Directories** — the runtime-writable dirs. A fresh volume mounts *over* the image's directory, so they start empty and the entrypoint re-chowns them each boot:

   | Container path | Type | Holds |
   |----------------|------|-------|
   | `/var/www/html/suiteCRM/cache` | volume | SuiteCRM cache |
   | `/var/www/html/suiteCRM/upload` | volume | (unused — dir does not exist) |
   | `/var/www/html/suiteCRM/uploads` | volume | (unused — dir does not exist) |
   | `/var/www/html/suiteCRM/349b-upload2s3` | **host bind mount** | **`upload_dir` — the Azure share, ~299 GB** |
   | `/var/www/html/suiteCRM/db-backup` | volume | DB backups |
   | `/var/www/html/suiteCRM/logs` | volume | **`log_dir` — `suitecrm.log`** |
   | `/suitecrm-config` | volume | `config_override.php` (admin changes) |

   > **`349b-upload2s3` is the important one and it is NOT a named volume.**
   > Add it as a **host path** binding:
   >
   > ```
   > container path: /var/www/html/suiteCRM/349b-upload2s3
   > host path:      /mnt/crm-uploads
   > ```
   >
   > A named volume here would mount an empty volume *over* the share and the app would see zero attachments. The entrypoint's `UPLOADS_MOUNT=required` check exists precisely to catch this misconfiguration at boot.

   > `/suitecrm-config` matters: SuiteCRM rewrites `config_override.php` during *Quick Repair and Rebuild*. The entrypoint symlinks the docroot file onto this volume, so admin changes survive a redeploy instead of being thrown away with the image.

5. **Keep instance count at 1.** The container runs `cron`, and PHP sessions are files — multiple replicas would run the scheduler twice and split sessions.

### 4c. Deploy

```bash
cd caprover/crm
caprover deploy -a crm
```

The CLI packages this directory; `captain-definition` must stay at its root. Deploying does not reset the env vars or persistent directories.

---

## Step 5 — Seed the migrated runtime data

The persistent directories start empty, but the source host's `cache/`, `db-backup/` and `logs/` contain real state (including `suitecrm.log`). Copy it in once, only when a directory is empty:

```bash
C="$(docker ps --format '{{.Names}}' | grep -m1 crm)"
APP=/var/www/html/suiteCRM

seed() {  # $1 = dir name under $APP, $2 = staged tarball pattern
    local t; t="$(ls -1t stage-crm/state/runtime/$2 2>/dev/null | head -1)"
    [ -n "$t" ] || { echo "no staged tarball for $1 -- skipping"; return 0; }
    local n; n="$(docker exec "$C" sh -c "ls -A '$APP/$1' 2>/dev/null | wc -l")"
    if [ "${n:-0}" -eq 0 ]; then
        echo "seeding $1 from $(basename "$t")"
        docker exec -i "$C" sh -c "mkdir -p '$APP/$1' && tar -xzf - -C '$APP/$1' --strip-components=1" < "$t"
        docker exec "$C" chown -R www-data:www-data "$APP/$1" || true
    else
        echo "$1 already has $n entries -- not overwriting"
    fi
}
seed cache           'cache-*.tar.gz'
seed db-backup       'db-backup-*.tar.gz'
seed logs            'logs-*.tar.gz'
```

**`349b-upload2s3` is deliberately absent from that list.** It was never staged — it is the Azure share, already attached by Step 0b. Confirm it is live inside the container:

```bash
docker exec "$C" sh -c \
  "awk '\$2==\"$APP/349b-upload2s3\"{f=1} END{exit !f}' /proc/self/mounts" \
  && echo "mounted" || echo "NOT MOUNTED"
docker exec "$C" sh -c "find $APP/349b-upload2s3 -maxdepth 1 | wc -l"   # expect ~248,796
```

`config_override.php` needs **no** manual step — it is inside the staged code tree, baked into the image, and the entrypoint seeds `/suitecrm-config` from it on first boot.

> On the source host `upload/` and `uploads/` do not exist at all (the app only ever writes to `349b-upload2s3/`), so there is nothing staged for them.

---

## Step 6 — The domain and HTTPS (this answers the SSL question)

**You do not install `fullchain.pem` / `privkey.pem` on CapRover.** CapRover runs Certbot itself and issues **and renews** a certificate per hostname:

1. Point `crm.anaxee.com` (A record) at the CapRover server.
2. Open `80/tcp` (HTTP-01 challenge) and `443/tcp`.
3. On the `crm` app → **Custom Domains** → add `crm.anaxee.com`.
4. Enable **Force HTTPS**.

CapRover obtains the Let's Encrypt certificate and renews it automatically — no PEM files, no manual renewal. (The certs on the source host are irrelevant here: `anaxee.crt` is a wildcard `*.anaxee.com` valid to **2027-01-28** and the Let's Encrypt `fullchain.pem` for `crm.anaxee.com` is valid to **2026-12-17** — both are only used by the compose/nginx stack.)

---

## Verify

```bash
# 1. App started and the config rewrite succeeded (entrypoint prints FATAL and
#    exits non-zero if any of the six keys failed to rewrite):
docker service logs captain_crm --since 10m

# 2. Site answers over https:
curl -I https://crm.anaxee.com/

# 3. PHP2Shell backport really present (version says 7.4.33 either way):
docker exec "$C" sh -c \
  'grep -q zend_mm_safe_error_ex /usr/local/bin/php && grep -q zend_mm_safe_error_ex /usr/lib/apache2/modules/libphp7.so && echo PATCHED'

# 4. The app can authenticate to the DB over the overlay network (proves
#    DB_HOST/creds are right):
docker exec "$C" php -r 'require "/var/www/html/suiteCRM/config.php";
  $c=new mysqli($sugar_config["dbconfig"]["db_host_name"],
               $sugar_config["dbconfig"]["db_user_name"],
               $sugar_config["dbconfig"]["db_password"],
               $sugar_config["dbconfig"]["db_name"]);
  echo $c->connect_error ? "FAIL: ".$c->connect_error : "OK: connected as ".$c->host_info, "\n";'

# 5. Scheduler actually firing (it was DEAD on the source host):
docker exec "$C" sh -c 'grep -c "Run Job" /var/www/html/suiteCRM/logs/suitecrm.log | tail -1'

# 6. The ~299G Azure upload share is actually attached (if this fails, every
#    existing attachment 404s and new ones vanish on redeploy):
docker exec "$C" sh -c \
  'awk "\$2==\"/var/www/html/suiteCRM/349b-upload2s3\"{f=1} END{exit !f}" /proc/self/mounts' \
  && echo "upload share MOUNTED" || echo "upload share NOT MOUNTED"
docker exec "$C" sh -c 'find /var/www/html/suiteCRM/349b-upload2s3 -maxdepth 1 | wc -l'
#    expect ~248,796. A low number means the share came up empty.

# 7. ...and that it is writable by the app user (not just present):
docker exec "$C" sh -c \
  'touch /var/www/html/suiteCRM/349b-upload2s3/.write-test && rm -f /var/www/html/suiteCRM/349b-upload2s3/.write-test && echo WRITABLE'
```

---

## Things that will bite you

- **The upload share is the single biggest failure mode.** `349b-upload2s3/` holds ~299 GB / 248,795 attachments in Azure Files. If it is not mounted — or is mounted as a *named volume* instead of a host bind mount — the app boots happily against an empty directory and every attachment 404s, while new uploads are written into the container's writable layer and **disappear on the next redeploy**. Guards, in order: `03-restore-mounts.sh` refuses to finish if the share is empty, and the entrypoint refuses to boot when `UPLOADS_MOUNT=required` and the path is not a non-empty mount point.
- **`DB_HOST` must be the MySQL app's name.** CapRover ≥ 1.15 resolves an app by its name on the overlay network. If the connection fails with *Unknown host*, inspect the actual service name: `docker service inspect captain_mysql-crm --format '{{.Spec.TaskTemplate.Networks}}'` — servers upgraded from before 1.15 may still use the `srv-captain--<name>` alias.
- **Instance count must stay 1** for `crm` (cron + file-based sessions).
- **Private registry images** need credentials under Cluster → Registries before the apps can pull.
- **`max_allowed_packet` must stay at 512M** — MySQL 5.5 defaults to 1M, which kills the import and large email/note inserts. It comes from the shared `mysql/my.cnf`; don't drop the custom image in favour of bare `mysql:5.5` without re-adding it.
- **MySQL 5.5 is EOL** (no security patch since Dec 2018) and has no backport of any kind. It is pinned only to match the source and import the dump cleanly — plan a move to 8.4 plus a SuiteCRM upgrade (which would also unlock PHP 8.2.35+).
- **PHP 7.4 is a stopgap**, not a preference: it is the highest version SuiteCRM 7.8.2 runs on unmodified (`each()` was removed in PHP 8.0). See `base-php/Dockerfile` and the repo README for the full rationale.

---

## Migration summary (old host → new host)

| Host | Step | Command |
|------|------|---------|
| Old (source) | 0 | `./scripts/01-stage-export.sh` ✅ done |
| Old → New | rsync | `rsync -avhP stage-crm/ newhost:/opt/containerize/stage-crm/` |
| New | 0b | `sudo ./scripts/03-restore-mounts.sh` (before deploying) |
| New | 1 | `REG=docker.io/<user> ./caprover/build-and-push.sh` |
| New | 2 | Create `mysql-crm` app in CapRover dashboard |
| New | 3 | Import `stage-crm/db/*.sql.gz` |
| New | 4 | Create `crm` app + env vars + persistent dirs |
| New | 5 | Seed cache/logs/db-backup |
| New | 6 | Add `crm.anaxee.com` domain + Force HTTPS |
