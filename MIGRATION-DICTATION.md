# SuiteCRM Migration — Full Dictation / Handoff

> **Purpose:** a complete, self-contained record of this migration so another
> session (or another Claude) can pick it up without re-deriving anything.
> Written 2026-11-18. Every claim below was checked against the live source
> host unless marked otherwise.
>
> **Read order if you're in a hurry:** §1 → §8 (blocked/next) → §6 (bugs).

---

## 1. Objective

> **Containerize SuiteCRM and MySQL.**

That is the whole job. SuiteCRM 7.8.2 (`crm.anaxee.com`) runs today on a bare
Ubuntu 14.04 host — Apache, PHP and MySQL all installed directly on the box.
The goal is to put **SuiteCRM** and **MySQL** into containers so the app is
portable, reproducible, and off 14.04.

Requirements attached to that objective:

- **Code as-is** — *"as it is"* means SuiteCRM 7.8.2 is not upgraded, not
  refactored, not patched. Same version, same behaviour as the source host.
- **MySQL stays 5.5** — matches the source (`5.5.62-0ubuntu0.14.04.1`), so the
  dump imports cleanly and MyISAM tables survive.
- **PHP carries the PHP2Shell fix** — CVE-2026-109618 / CVE-2026-109619, the
  official 7.4 backport.
- **Target is CapRover with a SQL database**, since that's what was asked for.

Two supporting asks that came out of it:

1. *"exitcheck fullchain.pem and privkey.pem install this ssl on crm.anaxee.com"*
   → cert audit + correcting false "expired" claims in four files (§4).
2. *"i want as it is code to host crm on caprover server with sql"* → the
   `caprover/` deployment tree (§5).

And one that turned out to matter most: *"check mount point of crm uploads
too"* → the Azure Files discovery (§6.5), which would have broken the
containerization in five separate ways.

---

## 2. Environment — hard constraints

| Fact | Detail |
|---|---|
| **Source box has NO Docker** | no `docker` binary, no `/var/run/docker.sock`. **Nothing can be built or tested here.** All builds happen on the new host / CapRover. |
| Working dir | `/root/containerize` (not a git repo) |
| SuiteCRM path | `/var/www/html/suiteCRM` |
| DB | `anaxeecr_crm`, user `anaxeecrm`, password `@@@root$$$` |
| MySQL root login | **denied** — query the DB with the app credentials |
| MySQL version | `5.5.62-0ubuntu0.14.04.1` |
| MySQL running now | yes (so step 01 won't need to start it) |
| Out of scope apps | `client`, `fut`, `tasks`, `drsearch` |

### Source facts that are load-bearing

- `crm.anaxee.com` vhost = **`DocumentRoot /var/www/html/suiteCRM`** (both :80/:443),
  `AllowOverride All`.
- `config.php`: `site_url = 'http://crm.anaxee.com/'`, `host_name = 'anaxeecrm.com'`,
  `db_host_name = '127.0.0.1'`, `'collation' => 'utf8_general_ci'`.
  **The six config keys are NESTED** inside `$sugar_config['dbconfig']` etc., not
  flat assignments — this drives the sed patterns.
- `config_override.php` exists (7842 bytes) and contains **none** of the six keys.
- `error_reporting = 22519` (excludes `E_DEPRECATED`/`E_NOTICE`/`E_STRICT`) —
  **load-bearing**: suppresses `each()` deprecation noise on PHP 7.4.
- `.htaccess` is real and load-bearing: `RedirectMatch 403` on
  `soap|cache|xtemplate|data|examples|include|log4php|metadata|modules`
  `*.php|tpl` + `jsLanguage` rewrites. (The nginx vhost comments rely on this.)
- **Scheduler was DEAD on the source host**: crontab ran SuiteCRM's cron from
  `/var/www/html/development/suiteCRM`, **which does not exist**.
- **No `imap`**: last inbound email 2016-06-08.
- `site_url` must become **`https://crm.anaxee.com/`** or you get a
  cookie/login loop (source is `http://`).

### Extension / language audit (decided from these)

| Feature | Count on source | Decision |
|---|---|---|
| `each()` | 19 files / 48 call sites | **blocks PHP 8.0+** → forces 7.4 |
| `create_function`, `preg /e`, `money_format`, `wddx_*`, `mysql_*`, `intl` | **0** | drop all |
| `mcrypt` | used (`enc_key` empty ⇒ functionally unreachable) | **keep** via PECL 1.0.4, for source parity |
| `imap` | not installed | drop |
| APCu | 0 usages / not in source | drop |

### DB charset (settled — *not* a bug)

Source server default is `character_set_server=latin1` (the untouched MySQL 5.5
default), **but 285 of 286 tables are `utf8_general_ci`** and `config.php`'s
collation is `utf8_general_ci`. Key tables (`accounts`, `contacts`,
`emails_text`, `users`) are all `utf8_general_ci`. → Container's
`--character-set-server=utf8` is **correct**; do not "fix" it to latin1.

### Source MySQL settings (copied verbatim into `mysql/my.cnf`)

```
max_allowed_packet = 67108864 (64M)     sql_mode = ''
character_set_server = latin1           key_buffer = 64M
query_cache_size = 64M                  query_cache_limit = 16M
max_connections = 1000                  wait_timeout = 300
innodb_buffer_pool_size = 4G  ← on a 3.9G host: over-committed. Container uses 1024M.
```

### Dump facts

- 360M on disk → **8.9GB** of SQL. Inflation is `emails_text` (307MB MyISAM)
  expanding ~29× through SQL escaping. **Expected, not corruption.**
- **No `CREATE DATABASE`, no `USE`** → must import against an explicit DB name.

---

## 3. Decisions (with rationale)

| # | Decision | Why |
|---|---|---|
| 1 | **PHP 7.4.33 + official PHP2Shell backport** (CVE-2026-109618 / CVE-2026-109619) | Highest version SuiteCRM 7.8.2 runs **unmodified** — `each()` was removed in PHP 8.0. Multi-stage build from `php:7.4.33-apache`. |
| 2 | **Keep MySQL 5.5** | Matches source; dump imports cleanly; MyISAM intact. Documented as a follow-up, not done. |
| 3 | **Drop** imap / APCu / mysql_* / wddx / intl | 0 usages or absent on source. |
| 4 | **Keep mcrypt** via PECL 1.0.4 | Source parity (`enc_key` empty ⇒ unreachable, but keep it). |
| 5 | **SSL on CapRover = auto-provisioned** (user's answer) | CapRover's Certbot issues + renews per hostname via HTTP-01. **No manual PEM install.** The PEMs on this box are unused there. |
| 6 | **MySQL on CapRover = a separate private app** | `mysql:5.5` image still on Docker Hub (tag inactive, last pushed 2019-05-10, digest `sha256:12da85ab…`). |
| 7 | **Push PHP base to a registry** (user's answer) | `caprover/crm` Dockerfile `FROM`s `anaxee-php:7.4`. CapRover's remote builder cannot see local images. |
| 8 | **`config.php` written from ENV at runtime on CapRover** | CapRover does not forward build args; secrets stay out of the image; DB host changes without a rebuild. |
| 9 | **Upload share is re-mounted, never copied** | §6.5. |

---

## 4. TLS — the correction (user ask #1)

**My earlier claim "`anaxee.crt` EXPIRED 2026-10-30" was WRONG.** That file was
*renewed* that day. Verified 2026-11-18:

| Cert | SANs | Valid to | Key matches? |
|---|---|---|---|
| `/etc/ssl/ssls-certs/anaxee.crt` + `.key` | `*.anaxee.com`, `anaxee.com` | **2027-01-28** (71d) | ✅ |
| `letsencrypt/live/crm.anaxee.com/fullchain.pem` + `privkey.pem` | `crm.anaxee.com` only | **2026-12-17** (29d) | ✅ |

Both pairs were checked to **match their own key** (pubkey fingerprint md5).

**Corrected in all four files:** `README.md`, `docker-compose.yml`,
`nginx/nginx.conf`, `scripts/02-import-and-run.sh`.

**`02` now also** prints subject/issuer/dates of the active cert, warns if it
expires within 30 days, and **fails hard if cert and key don't match**.

**On CapRover:** none of this applies. Steps are DNS A record → open 80/443 →
attach `crm.anaxee.com` → enable *Force HTTPS*. CapRover handles issuance and
renewal.

---

## 5. File inventory

### Compose path (repo root)

```
docker-compose.yml        stack; reads .env; 349b is a BIND MOUNT not a volume
.env.example              + UPLOADS_HOST_PATH=/mnt/crm-uploads
base-php/Dockerfile       PHP 7.4.33 + PHP2Shell backport, Apache, exts, cron
crm/Dockerfile            SuiteCRM tree, config rewrite, DocumentRoot, scheduler
crm/crm-cron              /etc/cron.d entry for SuiteCRM's Job Queue
crm/.dockerignore         keeps ~700MB runtime state out of the image
mysql/my.cnf              SINGLE SOURCE OF TRUTH for both paths
mysql/init/01-grants.sql  app grants (5.5 syntax) — 02 fills the password
nginx/nginx.conf          http block, TLS, port-80 redirect, /healthz
nginx/conf.d/vhosts.conf  crm.anaxee.com -> php-crm (proxy_pass, no URI part)
scripts/01-stage-export.sh    OLD host — stage everything
scripts/02-import-and-run.sh  NEW host — build, import, seed, verify
scripts/03-restore-mounts.sh  NEW host — re-mount the Azure upload share
```

### CapRover path

```
caprover/README.md               full step-by-step walkthrough
caprover/build-and-push.sh       pushes anaxee-php:7.4 + anaxee-mysql:5.5
caprover/crm/captain-definition  schemaVersion 2 -> builds ./Dockerfile
caprover/crm/Dockerfile          FROM the registry base; sets DocumentRoot
caprover/crm/docker-entrypoint.sh  writes config.php from ENV on each start
caprover/crm/{crm-cron,.dockerignore}
caprover/mysql/Dockerfile        mysql:5.5 + the SHARED ../../mysql/my.cnf
```

### Scripts' execution order

```
OLD host:  ./scripts/01-stage-export.sh
           rsync -avhP stage-crm/ newhost:/opt/containerize/stage-crm/
NEW host:  sudo ./scripts/03-restore-mounts.sh     ← MUST be before 02
           ./scripts/02-import-and-run.sh
```

---

## 6. Bugs found and fixed (all proved against the source)

> These are the reason this doc exists. Every one of them would have failed
> **only at runtime**, not at build time.

### 6.1 DocumentRoot never set → root URL 404s

- **Evidence:** source vhost is `DocumentRoot /var/www/html/suiteCRM` and
  `site_url` is the root (no `/suiteCRM/`). The `php:apache` base leaves
  DocumentRoot at `/var/www/html`, which in the image holds *only* the
  `suiteCRM/` subdir. `nginx` does `proxy_pass http://php-crm;` (**no URI part**
  → forwards `/` unchanged). Base also sets `Options -Indexes`, so no listing
  fallback.
- **Result without fix:** every request 404s.
- **Fix:** a vhost setting `DocumentRoot /var/www/html/suiteCRM` +
  `<Directory>` (`Options FollowSymLinks -Indexes`, `AllowOverride All`,
  `Require all granted`) + `apache2ctl -t`, in **both** `crm/Dockerfile` and
  `caprover/crm/Dockerfile`.
- **Note:** `AllowOverride All` is load-bearing — SuiteCRM's `.htaccess` 403s
  `soap|cache|data|include|metadata|modules/*.php`.

### 6.2 `max_allowed_packet` never set server-side

- **Evidence:** source runs **64M** (`67108864`). MySQL 5.5's own default is
  **1M**. `--max_allowed_packet=512M` appears only on the **client** side
  (dump/import) — that does **not** raise the server's limit.
- **Result without fix:** import dies with *"Got a packet bigger than
  max_allowed_packet"* on the first oversized `emails_text` INSERT; runtime
  `1153` errors saving large email bodies/notes.
- **Fix:** `mysql/my.cnf` → `max_allowed_packet = 512M`, plus source-parity
  `key_buffer=64M`, `query_cache_size=64M`, `query_cache_limit=16M`,
  `max_connections=1000`, `wait_timeout=300`, `sql_mode=''`,
  `myisam_recover_options=BACKUP` (full name — 5.5 warns on the short form).

### 6.3 `CHANGE_ME_CRM` never substituted → *Access denied*

- **Evidence:** `mysql/init/01-grants.sql` ships the literal placeholder.
  MySQL's `/docker-entrypoint-initdb.d` **does not expand env vars inside
  `.sql` files**. `02` only *verified* grants existed, never substituted.
- **Result without fix:** `anaxeecrm` is created with password
  `CHANGE_ME_CRM` while the app authenticates with `CRM_DB_PASS` → every
  query fails.
- **Fix:** `02` substitutes `CRM_DB_PASS` into the file **before MySQL's first
  boot** (init runs only on an empty volume, so re-runs are no-ops).
- **CapRover path sidesteps this entirely** using `MYSQL_USER`/`MYSQL_PASSWORD`.
  Confirmed against the official `docker-entrypoint.sh` that it does:
  ```sql
  CREATE USER '$MYSQL_USER'@'%' IDENTIFIED BY '$MYSQL_PASSWORD';
  GRANT ALL ON `$MYSQL_DATABASE`.* TO '$MYSQL_USER'@'%';
  ```
  → `'%'` (network) access, no init SQL needed.

### 6.4 False "EXPIRED" cert claims in four files → §4

### 6.5 ★ The Azure upload mount (the big one)

**Discovery:** `config.php`'s `upload_dir` (`349b-upload2s3/`) is **not local
disk** — it is a CIFS mount:

```
//awsgcpoldstorage2azure.file.core.windows.net/prod-crm-mount
  5.0T total · 299G used · 4.8T free · 248,795 files
  options: file_mode=0777,dir_mode=0777,soft,persistenthandles,nounix,actimeo=30
  fstab: credentials=/etc/smbcredentials/awsgcpoldstorage2azure.cred, nofail
```

It is the **only** mount in the tree. `cache` (536M), `logs` (93M),
`db-backup` (empty) are local. `upload/` and `uploads/` **do not exist**.
`349b-upload` is a symlink → `/var/www/html/349b-upload` (empty).

**Four bugs this caused:**

| # | Bug | Consequence | Fix |
|---|---|---|---|
| a | `01`'s runtime loop tars every dir | would gzip **299G over SMB** to ship it, then re-upload it | skips mountpoints; records them to `state/mounts.txt`; stages SMB key (0600) |
| b | `01`'s code tarball had no fs guard | one typo'd `--exclude` → reads 299G | added `--one-file-system` |
| c | `02` seeded it from a tarball | never staged → silently empty | seeding removed; now **checks the mount before the slow build** |
| d | compose had named volume `crm_349b` | a named volume mounts *over* the share → app sees **zero** attachments | replaced with host bind mount `${UPLOADS_HOST_PATH:-/mnt/crm-uploads}` |
| e | CapRover entrypoint `chown` unconditionally | CIFS has no POSIX ownership → `chown` returns `EOPNOTSUPP` → **`set -e` kills the container at every boot** | tolerant `chown` (mode already 0777) |

**New script: `scripts/03-restore-mounts.sh`** — installs credentials to
`/etc/smbcredentials/` (0600), mounts at **`/mnt/crm-uploads`** (deliberately
*outside* any app tree — a 5T network mount inside a directory that gets
`rm -rf`'d is a footgun), appends an fstab entry, and **exits non-zero if the
share comes up empty**.

**A bug in `03` was caught by testing:** v1 grabbed the first `cifs` line from
`mounts.txt`, which is the `/proc/mounts` entry — that records *effective*
options (`username=…`) and has **no `credentials=` path**, so it would have
died immediately. Confirmed against a generated file and fixed to prefer the
fstab line (grep `credentials=`).

**Guard layers, in order:**
1. `01` skips mounts + `--one-file-system` — **proven**: tar reports
   `file is on a different filesystem; not dumped` and reads **0 files** from it
2. `03` refuses to finish if the share is empty
3. `02` refuses to *start* if the path isn't a non-empty mount (seconds, pre-build)
4. CapRover entrypoint refuses to boot when `UPLOADS_MOUNT=required`
5. `02`'s verify step confirms the share is mounted **inside the container**

---

## 7. What was verified vs. what was NOT

### ✅ Verified (on this box)

- All five scripts pass `bash -n`; entrypoint passes `sh -n` (POSIX sh).
- `docker-compose.yml` parses as YAML; `crm_349b` confirmed removed from
  top-level `volumes`.
- `captain-definition` is valid JSON: `{schemaVersion: 2, dockerfilePath: Dockerfile}`.
- **No comments inside backslash-continued RUN blocks** in any Dockerfile
  (Docker ends an instruction at an uncontinued line — a comment splits the RUN).
- `APACHE_LOG_DIR` **is** set at runtime (`apache2-foreground` sources
  `/etc/apache2/envvars`) → the vhost's log paths resolve to stdout/stderr.
- `mysql:5.5` still published on Docker Hub (amd64, last pushed 2019-05-10).
- Both cert/key pairs match; SANs and dates as in §4.
- `is_mountpoint()` tested **from the actual files** — accepts the real CIFS
  mount (248,795 entries), rejects local/unmounted paths.
- `--one-file-system` tested in **create mode** (the only mode it supports):
  tar refuses to descend and reads **0 files** from the share.
- `03`'s parsing tested against a `mounts.txt` generated by `01`'s exact code —
  all fields, `credentials=` extraction, and `NEW_OPTS` rewrite correct.
- PECL mcrypt URL verified HTTP 200; patch sha256
  `d059c1b4…4b5eaa4`, commit `712e60f9edfd03f0960fc4fc3c2c375f42b90aa2`.

### ❌ NOT verified — nothing has been built

**There is no Docker on this source box.** Every image, the entrypoint, and
`03-restore-mounts.sh` (end-to-end, needs `cifs-utils` + real Azure contact)
are **untested**. First build happens on the new host.

Watch for:
- `archive.debian.org` apt fetches in the PHP build
- `pecl install` from a local tarball
- the new `apache2ctl -t` and entrypoint fail-fasts — they will stop the
  build/container **loudly** rather than ship broken (that's intended)
- PHP 7.4 patch side effect: hitting `memory_limit` calls `_exit(1)` → empty
  response / 502, error only on stderr

---

## 8. Status & next steps

### Done
- Full audit of all project files.
- PHP 7.4.33 rewrite + PHP2Shell backport with fail-fast symbol checks
  (`zend_mm_safe_error_ex` grepped in **both** `/usr/local/bin/php` and
  `libphp7.so`).
- Version retag 7.1 → 7.4 everywhere.
- TLS correction across all four files + `02` cert self-checks.
- Three runtime bugs fixed: DocumentRoot, `max_allowed_packet`, grants password.
- Azure mount: discovery, four fixes, new `03-restore-mounts.sh`, docs.
- Complete `caprover/` deployment tree.
- Both READMEs updated (CapRover section, Files list, verify-after-cutover,
  "Fixed along the way").

### Not done — the actual migration
1. **`./scripts/01-stage-export.sh` has never been run.** No `stage-crm/`,
   `.env`, `certs/`, `state/`, or `import/` exist yet.
2. Nothing built (no Docker here).
3. Follow-ups explicitly deferred: MySQL 5.5 → 8.4 (+ SuiteCRM upgrade, which
   would unlock PHP 8.2.35+), imap re-evaluation, `anaxee.crt` renewal before
   **2027-01-28** if staying on the compose stack.

### Suggested first action on the new host
A pre-flight check that runs before the first deploy: patched-symbol check,
cert dates + key match, `max_allowed_packet` confirmation, and the Azure
mount non-empty assertion.

---

## 9. Key values quick reference

```
DB name        anaxeecr_crm          DB user     anaxeecrm
DB password    @@@root$$$            DB host     mysql (compose) / <mysql-app-name> (CapRover)
site_url       https://crm.anaxee.com/            (must be https, trailing slash)
host_name      anaxeecrm.com
log_dir        logs/                 upload_dir  349b-upload2s3/
cache_dir      cache/                docroot     /var/www/html/suiteCRM
error_reporting 22519                upload_maxsize 30000000 (~28MB)
PHP            7.4.33 + PHP2Shell    MySQL       5.5 (EOL since Dec 2018)
Azure mount    /mnt/crm-uploads  (299G / 248,795 files)
Certs          anaxee.crt → 2027-01-28   LE fullchain → 2026-12-17
```

**Patch verification marker:** `zend_mm_safe_error_ex` must be present in
`/usr/local/bin/php` **and** `/usr/lib/apache2/modules/libphp7.so`.
`php -v` says `7.4.33` either way — it proves nothing.

**Do not "fix" these — they are deliberate:**
- `character-set-server = utf8` (not source's `latin1`)
- `innodb_buffer_pool_size = 1024M` (not source's over-committed 4G)
- `error_reporting = 22519` (suppresses `each()` noise)
- `session.upload_progress.enabled = Off` (closes the CVE-2026-109619 trigger)
