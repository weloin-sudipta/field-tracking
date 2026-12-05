# Step 17 — Deployment (Shared Hosting + GitHub Actions)

Put the Laravel backend (website + admin + API) live on shared hosting (cPanel) and point the Android app at it. **GitHub Actions** builds, tests and deploys every release tag over SSH; rollback is one click. Done in four phases, **in order, never skipping a gate**:

```
A. Collect      every account, credential and server requirement (17.2–17.4)
      │  gate: checklist 17.4 fully ticked, GitHub variables + secrets filled (17.5)
B. Verify       CI green + automatic checks on the server (17.5)
      │  gate: `php artisan tracker:preflight` all green
C. Deploy       first install (17.6), then smoke tests (17.7)
      │  gate: smoke tests green → release Android app (17.8, sideloaded APK)
D. Operate      updates, rollback (17.9), backups + restore (17.10), monitoring (17.10)
```

**When:** do a **skeleton deploy right after Step 4** (login + `/ping` exist): 17.2 #1–6 + #10, 17.3, 17.5 Variables/Secrets, 17.6 steps 1–6 + 9 (roles, preflight, rclone once their code exists); the deploy's smoke test covers `/ping` and admin login. Host problems (SSH from GitHub, PHP version, docroot, cron, quotas) then show up in week 1, not at go-live. After that, tag a deploy after every finished step. Gates B–C in full (preflight all green, manual checks, APK to staff) once Steps 1–15 are built and `php artisan test` passes. Step 16 (website) is on hold, so the root domain shows the placeholder welcome page for now.

### How a deploy works

```
PC: git tag v1.0.4 && git push origin v1.0.4
        │
GitHub Actions (deploy.yml)
  1. test   destructive-migration check, composer install, php artisan test (MariaDB), npm run build
  2. pack   composer install --no-dev -o   (server needs no Composer, Node or Git)
  3. upload rsync backend/ → ~/tracker/releases/v1.0.4/
  4. .env   rendered from repo Variables + Secrets → ~/tracker/shared/.env
  5. go     activate.sh: DB backup (only if migrations are pending) → down → migrate → optimize → switch `current` symlink → up
  6. check  scripts/smoke.sh against the live domains
            └─ fails? → automatic switch back to the previous release
```

Server layout:

```
~/tracker/
├── current -> releases/v1.0.4      ← all three docroots point to ~/tracker/current/public
├── releases/
│   ├── v1.0.2/  v1.0.3/  v1.0.4/   ← last 3 kept; rollback = switch the symlink back
└── shared/
    ├── .env  .my.cnf               ← written by Actions, chmod 600
    └── storage/                    ← photos, selfies, logs, sessions (shared by all releases)
~/backups/db-*.sql.gz loc-*.sql.gz  ← last 7 on the server; encrypted off-site copy via rclone (17.10)
```

---

## 17.1 What runs where

| Piece | Where | Notes |
|---|---|---|
| Laravel app (`backend/`) | Hosting: `~/tracker/releases/<tag>`, live one = `~/tracker/current` (outside `public_html`) | One code base for all three domains |
| Document root of `example.com`, `admin.`, `api.` | `~/tracker/current/public` | Step 2.9 |
| `.env`, DB login for backups | `~/tracker/shared/.env`, `~/tracker/shared/.my.cnf` | Source of truth: GitHub Variables + Secrets (17.5) |
| Database | Hosting MySQL / MariaDB | |
| Photos (visits) | `shared/storage/app/public` → `public/storage` link | Step 8 |
| Selfies | `shared/storage/app/private`, never web-reachable | Step 11 |
| `vendor/` + built CSS / JS (`public/build`) | Built **by GitHub Actions**, uploaded | Shared hosting has no Node; Composer not needed on the server |
| Scheduler (summaries, geocode, alerts, auto check-out, prune) | One cron line every minute (+ nightly `backup.sh`, 17.10) | Steps 6, 11, 12 |
| Android app | Signed release APK with `https://api.example.com/`, sideloaded from `APK_URL` (17.8) | Play Store later (needs a card) |

No queue worker is needed: nothing is queued (Step 12's email runs after the response). If a queued job is added later, add a `queue:work --stop-when-empty` cron.


## 17.2 Credentials and accounts — what and how to get them

Keep every value in a **password manager** (Bitwarden, 1Password…), never in Git, chat or email. The production `.env` is generated from GitHub repository Variables + Secrets on every deploy (17.5).

### Needed now

| # | Item | Used for | How to get it |
|---|---|---|---|
| 1 | **Domain** + registrar login | `example.com`, `admin.`, `api.` | Buy from a registrar (GoDaddy, Hostinger, Namecheap…) or use the company's existing domain. You need access to its DNS settings |
| 2 | **Hosting cPanel login** | Everything below | From the hosting provider's welcome email / client area |
| 3 | **SSH access** (host, port, username, key) | Install, updates, artisan commands | cPanel → *SSH Access* → *Manage SSH Keys* → *Import Key* (paste your PC's `~/.ssh/id_ed25519.pub`, create with `ssh-keygen -t ed25519` if missing) → *Authorize*. Some hosts enable SSH only on request: open a ticket. Port is often 22 or 65002 |
| 4 | **Database**: name, user, password, host | `DB_*` in `.env` | cPanel → *MySQL Database Wizard* → create DB, create user (generate a strong password), give **All privileges**. cPanel prefixes names (`cpuser_tracker`). Host is usually `localhost` |
| 5 | **SSL certificates** for all three domains | HTTPS (required by Android, PWA, Maps) | cPanel → *SSL/TLS Status* → *Run AutoSSL* (free) after DNS points to the host. Or Cloudflare (#15) |
| 6 | **Email account for sending** (SMTP host, port, user, password, from address) | Critical alert emails (Step 12), Nominatim contact address (Step 6), staff password reset | cPanel → *Email Accounts* → create `noreply@example.com` → *Connect Devices* shows SMTP host / port (465 SSL or 587 TLS). Or a mail service (Zoho, Brevo) if the host's mail lands in spam |
| 7 | **Google Maps JavaScript API key** *(optional — card needed)* | Admin live map (Step 14) | [console.cloud.google.com](https://console.cloud.google.com) → create project → *Billing* → link a billing account (card needed; usage stays in the free cap) → *APIs & Services* → *Library* → enable **Maps JavaScript API** → *Credentials* → *Create API key* → *Restrict*: HTTP referrers `https://admin.example.com/*`, API restriction = Maps JavaScript API |
| 8 | **Google Map ID** (vector) *(optional)* | Admin live map styling | Google Cloud → *Google Maps Platform* → *Map Management* → *Create Map ID* → type *JavaScript*, *Vector*. Optional: *Map Styles* → create light + dark style → attach to the Map ID |
| 9 | **Google quota cap** *(only with #7)* | Protects against a leaked key | Google Cloud → *APIs & Services* → Maps JavaScript API → *Quotas* → set *Map loads per day* (e.g. 500). Also *Billing* → *Budgets & alerts* → ₹500 budget alert |
| 10 | **GitHub Actions SSH key** + server fingerprint | Actions logs in to the server to deploy and back up | On your PC: `ssh-keygen -t ed25519 -C github-actions-tracker -f ~/.ssh/tracker_actions -N ""` → cPanel → *SSH Access* → *Import Key* (paste `tracker_actions.pub`) → *Authorize*. Fingerprint: `ssh-keyscan -p PORT host > known_hosts` and compare `ssh-keygen -lf known_hosts` with what your own first `ssh` login showed. Save both as secrets (17.5), then delete the local private key (make a new one if ever needed) |
| 11 | **Office location** (lat, lng, radius) | Attendance distance from office (Step 11) | Google Maps → right-click the office → click the coordinates to copy. Radius: 200 m default |
| 12 | **First Super Admin** (name, email, strong password) | First login to the admin panel (Step 7) | Decide who. Created on the server with `php artisan tracker:create-admin`; 2FA set up at first login with Google Authenticator / Microsoft Authenticator |
| 13 | **Android release keystore** (file, store password, key alias, key password) | Signing the release app; **every future update must use the same key** | Android Studio → *Build* → *Generate Signed App Bundle / APK* → *Create new…* Store the `.jks` file + passwords in the password manager **and** an offline backup. Losing it = can't update the installed app |
| 14 | **Company cloud drive** for off-site backups (Google Drive / OneDrive of a company account, ~15 GB free) | Encrypted nightly copy of DB + photos + selfies (17.10) | Use a company-owned account, not a personal one. Authorize rclone once (17.10 *Off-site copy*). Alternative: host's JetBackup **only if** the host confirms in writing how many days it keeps and that restores are self-service |

Without #7–#9 the app works fully; only the admin live map shows "Map not set up yet" (Step 14). Add the key any time later: set the secret/variable (17.5) and re-run the deploy.

App settings to decide (no account needed, values go to 17.5 Variables): `MIN_APP_VERSION` (0 = off, 1 at first release), `APK_URL` (where staff download the APK, 17.8), `PRIVACY_VERSION` (version of the `/privacy` notice, Step 4 §4.2).

### Optional now

| # | Item | When | How |
|---|---|---|---|
| 15 | Cloudflare account | If you want DNS + SSL + CDN in front of the host | [dash.cloudflare.com](https://dash.cloudflare.com) → *Add site* → change nameservers at the registrar → SSL mode **Full (strict)** → *Origin Certificates* → install on the host. Then also do 17.6 step 8 (trusted proxies) |
| 16 | GitHub account access for the person deploying | Seeing releases / tags | Repo → *Settings* → *Collaborators* |
| 17 | **healthchecks.io** (free, no card) — recommended | Alarm when the scheduler or the nightly backup stops | [healthchecks.io](https://healthchecks.io) → create 2 checks: `summarize` (period 10 min, grace 10 min) and `backup` (period 1 day, grace 2 h) → copy their ping URLs into `HC_SUMMARIZE_URL` / `HC_BACKUP_URL` (17.5). Email integration on |
| 18 | **UptimeRobot** (free, no card) — recommended | Alarm when the site is down | [uptimerobot.com](https://uptimerobot.com) → HTTP(s) monitor `https://api.example.com/ping`, keyword `"ok":true`, every 5 min, alert by email |
| 19 | Firebase **Crashlytics** — optional | App crash reports | Only if wanted: Firebase project → Android app → `google-services.json` + Crashlytics Gradle plugin. Not required for v1 |

### Not needed yet (later steps)

| Item | Step |
|---|---|
| Cloudflare **Turnstile** keys | Step 16 (website forms + QR store review, deferred) — not in v1 |
| Firebase project / `google-services.json` | Only with Crashlytics (#19). No FCM push in v1 |
| Google Play Console ($25, card) | Later. Then also the Play **Foreground Service (location)** declaration (17.8) |
| Maps SDK for **Android** key | Only if the employee app gets a map |

---

## 17.3 Server requirements (ask the host / check in cPanel)

| Requirement | Value | Where to check |
|---|---|---|
| PHP | **8.2+** (8.3 preferred), per domain | cPanel → *MultiPHP Manager* or *Select PHP Version* |
| PHP extensions | ctype, curl, dom, fileinfo, filter, gd, hash, mbstring, openssl, pcre, pdo, pdo_mysql, session, tokenizer, xml, zip, **bcmath, intl** | *Select PHP Version* → *Extensions* |
| PHP limits | See *Upload limits* below | *MultiPHP INI Editor* (per domain: set for all three) |
| `proc_open` / `exec` | Not disabled (Composer and some artisan commands need them) | *Select PHP Version* → *Options* → `disable_functions` |
| Database | MySQL 8 or MariaDB 10.6+ | cPanel home → *Server information* |
| Composer, Node, Git | **Not needed** on the server: GitHub Actions builds `vendor/` and `public/build` | — |
| SSH from GitHub Actions | Key login allowed from outside (some hosts firewall unknown IPs) | 17.6 step 5 tests it |
| Subdomains with custom document root | `admin.` and `api.` → `tracker/current/public` | cPanel → *Domains* → *Create a New Domain* (uncheck "share document root", set root) |
| Cron | Every minute allowed | cPanel → *Cron Jobs*. Some hosts allow every 5 min only: tell the host or accept 5-min delay on alerts |
| Disk | ≥ 10 GB free (photos, selfies, location rows, 7 local dumps) | cPanel home → *Disk usage* |
| **Database size quota** | `locations` at 90 days / 10 s ≈ **0.65 / 1.6 / 3.2 GB** for 20 / 50 / 100 employees; ask for ≥ 2× that (e.g. 3 GB for 20–50). Some hosts cap a DB at 1 GB or count it in disk | Ask the host; cPanel → *MySQL Databases* shows current size |
| **Inode quota** (file count) | ≥ 250k. Every photo/selfie is a file; each release (`vendor/`) is ~15k files × `KEEP_RELEASES` 3 | cPanel home → *File usage* / ask the host |
| Outbound HTTPS | To `nominatim.openstreetmap.org` (Step 6), `hc-ping.com`, the backup cloud drive | `curl -I https://nominatim.openstreetmap.org` over SSH |

### Upload limits

The one place for these numbers; other steps say "17 §17.3 limits table". Set them for all three domains.

| Setting | Value | Why |
|---|---|---|
| `upload_max_filesize` | `2M` | One photo/selfie; the app resizes to ≤ 1024 KB |
| `post_max_size` | `16M` | One visit: up to **10 photos × ≤ 1024 KB** + form fields |
| `max_file_uploads` | `20` | 10 photos with headroom |
| `memory_limit` | `256M` | Image checks, Excel export |
| `max_execution_time` | `60` | Exports, uploads on slow mobile networks |

Server validation uses `max:1024` (KB) per photo, at most 10 per visit.

---

## 17.4 Gate A — collection checklist

Fill in (values go to the password manager, ticks go here):

- [ ] 1 Domain + DNS access
- [ ] 2 cPanel login
- [ ] 3 SSH works: `ssh -p PORT user@host` from your PC
- [ ] 4 Database name / user / password / host
- [ ] 5 AutoSSL (or Cloudflare) — issued after DNS points to the host
- [ ] 6 SMTP account + test mail received
- [ ] 7–9 Google Maps key, Map ID, quota cap — **optional**, skip if no card yet
- [ ] 10 Actions SSH key authorized on the server, fingerprint saved
- [ ] 11 Office location lat / lng / radius
- [ ] 12 Super Admin person + email decided
- [ ] 13 Android keystore created and backed up twice
- [ ] 14 Company cloud drive for backups (or JetBackup retention confirmed in writing)
- [ ] 17–18 healthchecks.io + UptimeRobot checks created (recommended)
- [ ] `APP_KEY` generated (17.5), `BACKUP_PASSPHRASE` generated (17.10)
- [ ] All GitHub Variables + Secrets set (17.5)
- [ ] Server requirements 17.3 all OK

---

## 17.5 Gate B — verify before going live

### CI

Every deploy runs `php artisan test` (against a MariaDB service container, same version as the host) and `npm run build` on GitHub before anything reaches the server, plus the destructive-migration check (17.9); a red step stops the deploy. Run them on your PC before tagging too:

```bash
cd backend
php artisan test              # all green
npm run build                 # creates public/build
```

### GitHub repository Variables and Secrets

Production config lives in GitHub, **not** in a hand-edited server file. Every deploy renders `~/tracker/shared/.env` from these, so the server can be rebuilt any time and a config change is "edit variable → re-run deploy".

Where: repo → *Settings* → *Secrets and variables* → *Actions* → tabs **Variables** and **Secrets**. Use **repository** level (environment-level secrets need a paid plan for private repos). Or from your PC with the GitHub CLI:

```bash
gh variable set SSH_HOST --body "server123.host.com"
gh secret set DB_PASSWORD                          # prompts, nothing lands in shell history
gh secret set SSH_PRIVATE_KEY < ~/.ssh/tracker_actions
```

**Variables** (visible to collaborators, not secret):

| Name | Example | Goes to |
|---|---|---|
| `SSH_HOST` | `server123.host.com` | SSH |
| `SSH_PORT` | `22` / `65002` | SSH |
| `SSH_USER` | `cpuser` | SSH |
| `DEPLOY_PATH` | `/home/cpuser/tracker` | Server layout (absolute path) |
| `PHP_BIN` | `/opt/cpanel/ea-php83/root/usr/bin/php` | All artisan calls (`which php` is often the wrong version) |
| `PHP_VERSION` | `8.3` | CI build — **must match the server**, also set `config.platform.php` in `composer.json` |
| `KEEP_RELEASES` | `3` | Releases kept for rollback (~150 MB, ~15k inodes each) |
| `WEB_DOMAIN` / `ADMIN_DOMAIN` / `API_DOMAIN` | `example.com` / `admin.example.com` / `api.example.com` | `.env`, smoke test |
| `DB_CONNECTION` / `DB_HOST` / `DB_PORT` / `DB_DATABASE` | `mysql` / `localhost` / `3306` / `cpuser_tracker` | `.env` |
| `MAIL_HOST` / `MAIL_PORT` / `MAIL_SCHEME` / `MAIL_FROM_ADDRESS` | `mail.example.com` / `465` / `smtps` / `noreply@example.com` | `.env` |
| `OFFICE_LAT` / `OFFICE_LNG` / `OFFICE_RADIUS_M` / `OFFICE_REQUIRED` | `22.5726` / `88.3639` / `200` / `false` | `.env` (lat/lng optional) |
| `ALERT_EMAIL_CRITICAL` | `false` | `.env` |
| `GOOGLE_MAPS_MAP_ID` | *(empty until Google billing exists)* | `.env` — **optional** |
| `MIN_APP_VERSION` | `0` until the first release, then `1` | `.env` — lowest app `versionCode` the API accepts (default `0` = off); below it every API call returns **426** with `APK_URL` (Step 4). Raise it to force an update (17.8) |
| `APK_URL` | `https://example.com/storage/app/tracker.apk` | `.env` — where the app sends users for the update (17.8) |
| `PRIVACY_VERSION` | `2026-12-05` | `.env` — `tracker.privacy_version` (Step 4), the `/privacy` notice version; bump when the notice changes → app asks for consent again. Empty = Step 4's default |
| `HC_SUMMARIZE_URL` / `HC_BACKUP_URL` | `https://hc-ping.com/…` | `.env` — healthchecks.io pings (17.2 #17). Empty = no ping |
| `LOG_MAIL_TO` | `you@example.com` | `.env` — `critical` log entries are emailed here (17.10 *Monitoring*). Empty = off |

**Secrets** (write-only, masked in logs):

| Name | How to get | Notes |
|---|---|---|
| `SSH_PRIVATE_KEY` | 17.2 #10 | Private half of the Actions key |
| `SSH_KNOWN_HOSTS` | 17.2 #10 | Pins the server fingerprint (stops man-in-the-middle) |
| `APP_KEY` | On your PC: `cd backend && php artisan key:generate --show` | **Never change it** after go-live: 2FA secrets and encrypted columns become unreadable. Also in the password manager |
| `DB_USERNAME` / `DB_PASSWORD` | 17.2 #4 | |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | 17.2 #6 | |
| `GOOGLE_MAPS_JS_KEY` | 17.2 #7 | **Optional.** Empty = live map shows "Map not set up yet", nothing else affected |

Rules:
- Secret values must **not contain `'` or a line break** (the deploy refuses them). Generate passwords without `'`.
- Variables/secrets changed? Re-run the last deploy (17.9: *Run workflow* with the current tag) — that only rewrites `.env` and re-caches, no new upload.
- The password manager stays the backup of every value; GitHub can't show a secret again.


### Preflight command

`app/Console/Commands/Preflight.php`:

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Mail;

class Preflight extends Command
{
    protected $signature = 'tracker:preflight {--mail= : Also send a test email to this address}';

    protected $description = 'Check the server is ready for production (run before and after deploy)';

    private int $failed = 0;

    public function handle(): int
    {
        $this->check('PHP ≥ 8.2', version_compare(PHP_VERSION, '8.2.0', '>='), PHP_VERSION);

        foreach (['bcmath', 'ctype', 'curl', 'dom', 'fileinfo', 'gd', 'intl', 'mbstring', 'openssl', 'pdo_mysql', 'tokenizer', 'xml', 'zip'] as $ext) {
            $this->check("ext-$ext", extension_loaded($ext));
        }

        // Values: 17 §17.3 limits table
        $this->check('upload_max_filesize ≥ 2M', $this->bytes(ini_get('upload_max_filesize')) >= 2 << 20, ini_get('upload_max_filesize'));
        $this->check('post_max_size ≥ 16M', $this->bytes(ini_get('post_max_size')) >= 16 << 20, ini_get('post_max_size'));
        $this->check('max_file_uploads ≥ 20', (int) ini_get('max_file_uploads') >= 20, ini_get('max_file_uploads'));
        $this->check('memory_limit ≥ 256M', ini_get('memory_limit') === '-1' || $this->bytes(ini_get('memory_limit')) >= 256 << 20, ini_get('memory_limit'));

        $this->check('APP_ENV=production', app()->isProduction(), config('app.env'));
        $this->check('APP_DEBUG=false', ! config('app.debug'));
        $this->check('APP_KEY set', filled(config('app.key')));
        $this->check('APP_URL is https', str_starts_with(config('app.url'), 'https://'), config('app.url'));
        $this->check('Secure session cookie', (bool) config('session.secure'));

        foreach (['web_domain', 'admin_domain', 'api_domain'] as $key) {
            $this->check("app.$key set", filled(config("app.$key")), (string) config("app.$key"));
        }
        $this->check('mail.from.address set', filled(config('mail.from.address')));
        // Optional: without it only the live map drawing is off (Step 14 shows "Map not set up yet")
        $maps = filled(config('services.google_maps.js_key')) && filled(config('services.google_maps.map_id'));
        $this->line($maps ? '<info>✓</info> Google Maps key + Map ID set'
            : '<comment>! Google Maps key / Map ID empty (optional): live map shows "Map not set up yet", everything else works</comment>');
        // Warning only: attendance works without it, just no distance-from-office
        $this->line(config('attendance.office') !== null ? '<info>✓</info> Office location set'
            : '<comment>! Office location not set (optional): no distance-from-office on check-in</comment>');

        try {
            DB::select('select 1');
            $this->check('Database connection', true, DB::connection()->getDatabaseName());
            $this->check('Migrations up to date', ! $this->pendingMigrations());
        } catch (\Throwable $e) {
            $this->check('Database connection', false, $e->getMessage());
        }

        foreach ([storage_path(), storage_path('app/private'), storage_path('logs'), base_path('bootstrap/cache')] as $dir) {
            $this->check('Writable '.str_replace(base_path().'/', '', $dir), is_dir($dir) && is_writable($dir));
        }
        $this->check('public/storage link', is_link(public_path('storage')));
        $this->check('Built assets (public/build)', is_file(public_path('build/manifest.json')));

        $lastRun = cache('tracker:summarized_until');
        $this->check('Scheduler ran in the last 10 min', $lastRun && now()->timestamp - $lastRun < 600,
            $lastRun ? 'last summarize '.now()->createFromTimestamp($lastRun)->diffForHumans() : 'never (cron missing?)');

        try {
            $ok = Http::timeout(10)->withHeaders(['User-Agent' => config('app.name').' ('.config('mail.from.address').')'])
                ->get('https://nominatim.openstreetmap.org/status')->successful();
            $this->check('Outbound HTTPS (Nominatim)', $ok);
        } catch (\Throwable $e) {
            $this->check('Outbound HTTPS (Nominatim)', false, $e->getMessage());
        }

        if ($to = $this->option('mail')) {
            try {
                Mail::raw('Tracker preflight test mail.', fn ($m) => $m->to($to)->subject('Tracker preflight'));
                $this->check("Mail sent to $to (check inbox + spam)", true);
            } catch (\Throwable $e) {
                $this->check('Mail', false, $e->getMessage());
            }
        }

        $this->newLine();
        $this->failed ? $this->error("{$this->failed} check(s) failed") : $this->info('All checks passed');

        return $this->failed ? self::FAILURE : self::SUCCESS;
    }

    private function check(string $label, bool $ok, string $detail = ''): void
    {
        $this->line(($ok ? '<info>✓</info> ' : '<error>✗</error> ').$label.($detail !== '' ? " <comment>($detail)</comment>" : ''));
        $this->failed += $ok ? 0 : 1;
    }

    private function bytes(string $value): int
    {
        $n = (int) $value;

        return match (strtoupper(substr(trim($value), -1))) {
            'G' => $n << 30, 'M' => $n << 20, 'K' => $n << 10, default => $n,
        };
    }

    private function pendingMigrations(): bool
    {
        $migrator = app('migrator');
        if (! $migrator->repositoryExists()) {
            return true;
        }
        $files = $migrator->getMigrationFiles(array_merge([database_path('migrations')], $migrator->paths()));

        return array_diff(array_keys($files), $migrator->getRepository()->getRan()) !== [];
    }
}
```

Run it on the server after the first deploy and after any server change: `cd ~/tracker/current && $PHP artisan tracker:preflight` (everything must pass, except "Scheduler" until cron has run for 5 minutes; `!` lines are warnings, not failures).

> `ponytail:` checks config presence, not that the Google key works. The key (if set) is checked by opening the Live map (17.7).

---

## 17.6 Phase C — first deployment

Replace `example.com`, `cpuser`, `PORT`, `host` with real values. Find the PHP 8.2+ binary once (`ls /opt/cpanel/ea-php8*/root/usr/bin/php; /opt/cpanel/ea-php83/root/usr/bin/php -v`) and put it in the `PHP_BIN` variable and the cron line.

1. **DNS** (registrar or Cloudflare): `A` records for `example.com`, `admin`, `api` → hosting IP (cPanel home → *Shared IP*). Wait until `dig +short admin.example.com` shows it.
2. **Server skeleton** (once, over SSH). A placeholder release exists so cPanel can point docroots at `current/public` before the first deploy:
   ```bash
   ssh -p PORT cpuser@host
   mkdir -p ~/tracker/releases/_init/public \
            ~/tracker/shared/storage/{app/public,app/private,framework/{cache/data,sessions,views},logs} \
            ~/backups
   chmod 700 ~/backups ~/tracker/shared
   echo 'Coming soon' > ~/tracker/releases/_init/public/index.html
   ln -sfn ~/tracker/releases/_init ~/tracker/current
   ```
3. **Domains in cPanel**: root domain docroot and the two subdomains → `tracker/current/public`. If the root domain is locked to `public_html`, **ask the host first** whether `public_html` may be a symlink (some hosts' security tools, AutoSSL or backups break on it). If yes, on a fresh, empty account: `rm -rf ~/public_html && ln -s ~/tracker/current/public ~/public_html`. If no (or unsure), keep a real `public_html` with two small files:
   ```php
   <?php // ~/public_html/index.php
   require __DIR__.'/../tracker/current/public/index.php';
   ```
   plus a copy of `backend/public/.htaccess` in `~/public_html/`. Static files (`/build`, `/storage`, PWA icons) then need `ln -s ~/tracker/current/public/{build,storage,favicon.ico} ~/public_html/` (re-check after Step 13 adds PWA files). Opening any domain now shows "Coming soon" (the fallback shows it only after the first release).
4. **SSL**: cPanel → *SSL/TLS Status* → *Run AutoSSL*. All three domains must show a valid certificate.
5. **GitHub**: Variables + Secrets from 17.5 filled. `deploy.yml` (17.9) and the scripts in `backend/deploy/` committed on `main`.
6. **First release**: `git tag v1.0.0 && git push origin v1.0.0` → *Actions* → *Deploy* turns green (tests, upload, migrate, smoke). Every domain now serves the real app. If the "SSH config" step times out, the host's firewall blocks GitHub's IPs: open a ticket ("allow SSH key login from GitHub Actions").
7. **Roles + first admin** (once):
   ```bash
   cd ~/tracker/current
   PHP=/opt/cpanel/ea-php83/root/usr/bin/php
   $PHP artisan shield:generate --all
   $PHP artisan db:seed --class=RoleSeeder --force
   $PHP artisan tracker:create-admin                    # Step 7
   ```
   Don't run the demo seeders (Step 3 sample employees) in production. Shield args and Filament MFA route names in Step 7 are unverified: check them against the installed Filament/Shield version (`php artisan list shield`, `php artisan route:list --path=admin`).
8. **Cloudflare only**: trust its proxy so HTTPS and client IPs are correct — `bootstrap/app.php` → `->withMiddleware(fn (Middleware $m) => $m->trustProxies(at: '*'))`. Commit, tag `v1.0.1`, push.
9. **Cron** (cPanel → *Cron Jobs*):
   ```
   * * * * * cd ~/tracker/current && /opt/cpanel/ea-php83/root/usr/bin/php artisan schedule:run >> /dev/null 2>&1
   30 2 * * * bash ~/tracker/current/deploy/backup.sh ~/tracker --daily >> ~/backups/backup.log 2>&1
   ```
   `cd ~/tracker/current` follows the symlink at every run, so the cron never needs editing after a deploy.
10. **Preflight**: `cd ~/tracker/current && $PHP artisan tracker:preflight --mail=you@example.com` (wait 5 min after the cron for "Scheduler").
11. **Backups**: set up rclone (17.10 *Off-site copy*), run `bash ~/tracker/current/deploy/backup.sh ~/tracker --daily` once, check the files arrived on the cloud drive and **test a restore** (17.10) before real data arrives.
12. **Monitoring**: UptimeRobot monitor on `https://api.example.com/ping`; healthchecks.io checks turn green within 10 min (summarize) / after the next 02:30 run (backup).

### No SSH?

GitHub Actions needs SSH. If the host has no SSH even on request, change host: zip uploads through File Manager work but have no safe migrations, rollback or backups.


## 17.7 Gate C — smoke tests

### Server

```bash
php artisan tracker:preflight --mail=you@example.com    # all green (wait 5 min after cron for "Scheduler")
```

### From your PC

`scripts/smoke.sh` (committed):

```bash
#!/usr/bin/env bash
# Usage: scripts/smoke.sh example.com
set -u
D=${1:?domain}
fail=0
check() { # label, expected, actual
  if [[ "$3" == $2 ]]; then echo "✓ $1"; else echo "✗ $1 (got: $3)"; fail=1; fi
}
code() { curl -s -o /dev/null -w '%{http_code}' "$@"; }

check "API ping"                   '*"ok":true*'  "$(curl -s https://api.$D/ping)"   # curl also fails on a bad certificate
check "Admin redirects to login"   '302'          "$(code https://admin.$D/)"
check "Admin login page"           '200'          "$(code https://admin.$D/login)"
check "Website home"               '200'          "$(code https://$D/)"
check "Privacy notice (Step 4)"    '200'          "$(code https://$D/privacy)"
check "Ping not on admin domain"   '404'          "$(code https://admin.$D/ping)"
check "HTTP → HTTPS (admin)"       '30[178]'      "$(code http://admin.$D/)"
check ".env not reachable"         '40[34]'       "$(code https://$D/.env)"   # proves docroot = current/public
[[ -f backend/public/admin.webmanifest ]] &&      # skipped in skeleton deploys before Step 13
check "PWA manifest (Step 13)"     '200'          "$(code https://admin.$D/admin.webmanifest)"

exit $fail
```

If "HTTP → HTTPS" fails: cPanel → *Domains* → toggle **Force HTTPS Redirect** for all three (or Cloudflare *Always Use HTTPS*).

### By hand

| Check | Expected |
|---|---|
| Log in as Super Admin | 2FA setup, then dashboard (MFA routes: verify against the installed Filament version) |
| Create a Manager staff account and a test field employee | Both work; manager sees only allowed menus |
| Live map | With key: map loads, no "Map unavailable". Without key: "Map not set up yet" panel, list still updates |
| Install the release app on a real phone (17.8), log in as the test employee, check in, walk 5 min | Point appears on the live map within ~3 min; Step 12 heartbeat shows phone status |
| Submit a test visit with photos | Photos visible in the admin (QR store review is deferred to Step 16) |
| 10 min later | Distance & time shows the test day (scheduler works); stop addresses filled (Nominatim works) |
| Delete / deactivate the test employee and test data | Clean start for real users |

---

## 17.8 Android release (sideloaded APK)

v1 is **not on the Play Store**: staff install a signed APK from `APK_URL`. No background-location permission, so no Play declaration is needed now.

1. `android/app/build.gradle.kts` → `release` `API_URL` = `https://api.<real-domain>/` (Step 9 already has the field).
2. Signing, kept out of Git — `android/keystore.properties` (gitignored):
   ```properties
   storeFile=/home/you/keys/tracker-release.jks
   storePassword=...
   keyAlias=tracker
   keyPassword=...
   ```
   ```kotlin
   val keystore = Properties().apply { rootProject.file("keystore.properties").takeIf { it.exists() }?.inputStream()?.use { load(it) } }
   android {
       signingConfigs {
           create("release") {
               storeFile = file(keystore.getProperty("storeFile"))
               storePassword = keystore.getProperty("storePassword")
               keyAlias = keystore.getProperty("keyAlias")
               keyPassword = keystore.getProperty("keyPassword")
           }
       }
       buildTypes { release { signingConfig = signingConfigs.getByName("release") /* + existing lines */ } }
   }
   ```

### Every app release

1. **Bump** `versionCode` (+1, always) and `versionName` (e.g. `1.0.4`) in `android/app/build.gradle.kts`. Commit, tag `android-v1.0.4` (not `v*`, so no server deploy).
2. **Build** the signed APK: `cd android && ./gradlew assembleRelease` → `app/build/outputs/apk/release/app-release.apk`. Check the signature: `apksigner verify --print-certs app-release.apk` (same SHA-256 as every earlier release).
3. **Upload** to `APK_URL`: `scp -P PORT app-release.apk cpuser@host:tracker/shared/storage/app/public/app/tracker.apk` (served as `https://example.com/storage/app/tracker.apk`; create the `app/` folder once). Keep the previous APK as `tracker-<old versionName>.apk` for a quick downgrade.
4. **Test** on 1–2 phones: install over the old version (data and login stay), log in, check in, one visit.
5. **Roll out**: tell staff to open the link and install. **First release:** set `MIN_APP_VERSION` to `1` (default `0` = check off). **Forced update** (old app must stop): raise the `MIN_APP_VERSION` variable to the new `versionCode` → re-run the deploy (17.5 *Rules*). Older apps then get **426** and show "Update required" with `APK_URL` (Step 4). Raise it only after step 4 passed.

**Before the first release, and once a quarter:** check Google's **Android developer verification** for sideloaded apps (rollout 2026–27). Once it applies in India, certified phones only install APKs from a verified developer: register the company and the package `com.tracker.field` with the release key's certificate in time, or installs fail.

**Play Store later** (needs a card, $25): build `./gradlew bundleRelease` (AAB) with the same key (Play App Signing), fill the Play Console **Foreground Service (location)** declaration + demo video, the Data safety form and the privacy policy URL (`https://example.com/privacy`).

---

## 17.9 Phase D — updates and rollback (GitHub Actions)

### Every update

```bash
git checkout main && git pull
git tag v1.0.4 && git push origin v1.0.4      # Actions deploys it; watch with: gh run watch
```

Tags are the only way to production: pushing to `main` deploys nothing. Use `vMAJOR.MINOR.PATCH`; never move or reuse a tag.

### Rollback

| Situation | Do |
|---|---|
| Bad release, **smoke test caught it** | Nothing: Actions already switched back to the previous release and the run is red. Fix, tag a new version |
| Bad release found later, **no destructive migration** | *Actions* → *Deploy* → *Run workflow* → tag `v1.0.3` (or `gh workflow run deploy.yml -f tag=v1.0.3`). Release still on the server → no build, just the symlink switch (~30 s) |
| Older than the last `KEEP_RELEASES` | Same command: Actions rebuilds that tag from Git and deploys it (~4 min) |
| Bad release **broke data** | Roll back the code as above, then restore the DB backup taken just before that deploy (made only when the release had migrations; otherwise last night's) (17.10 *Restore*) |

Downtime per deploy is only `migrate` + `optimize` (seconds, maintenance page with `Retry-After`). Phones queue points offline, so nothing is lost.

**Migration rule** (makes rollback safe without restoring): a release may only **add** tables/columns/indexes. Renaming or dropping happens one release **later**, after no live code uses the old name. Old code ignores new columns, so switching back is always safe. CI enforces it: a new migration whose `up()` contains `dropColumn`, `renameColumn`, `dropIfExists` or `->change()` fails the deploy, unless a commit since the previous tag has `[destructive-migration]` in its message (then take a manual backup first and accept that rollback needs a restore).

### `.github/workflows/deploy.yml`

```yaml
name: Deploy

on:
  push:
    tags: ['v*']
  workflow_dispatch:
    inputs:
      tag:
        description: Tag to deploy or roll back to (e.g. v1.0.3)
        required: true

concurrency:
  group: production
  cancel-in-progress: false          # never kill a deploy halfway

permissions:
  contents: read

env:
  TAG: ${{ inputs.tag || github.ref_name }}
  BASE: ${{ vars.DEPLOY_PATH }}
  PHP_BIN: ${{ vars.PHP_BIN }}

jobs:
  deploy:
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    services:
      db:                                # tests run on the same engine as production
        image: mariadb:10.11             # = host version (17.3); mysql:8.0 if the host runs MySQL
        env: { MARIADB_ROOT_PASSWORD: root, MARIADB_DATABASE: testing }
        ports: ['3306:3306']
        options: --health-cmd="healthcheck.sh --connect" --health-interval=5s --health-retries=10
    steps:
      - name: Check tag
        run: '[[ "$TAG" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || { echo "::error::Tag must look like v1.2.3"; exit 1; }'

      - uses: actions/checkout@v4
        with:
          ref: ${{ env.TAG }}
          fetch-depth: 0                 # tags + history for the migration check

      - name: SSH config
        env:
          KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          KNOWN: ${{ secrets.SSH_KNOWN_HOSTS }}
        run: |
          install -d -m 700 ~/.ssh
          printf '%s\n' "$KEY" > ~/.ssh/deploy && chmod 600 ~/.ssh/deploy
          printf '%s\n' "$KNOWN" > ~/.ssh/known_hosts
          printf 'Host prod\n  HostName %s\n  Port %s\n  User %s\n  IdentityFile ~/.ssh/deploy\n  IdentitiesOnly yes\n  ServerAliveInterval 30\n' \
            "${{ vars.SSH_HOST }}" "${{ vars.SSH_PORT }}" "${{ vars.SSH_USER }}" > ~/.ssh/config
          ssh prod true

      - name: Release already on the server?
        id: there
        run: echo "exists=$(ssh prod "test -f '$BASE/releases/$TAG/artisan' && echo yes || echo no")" >> "$GITHUB_OUTPUT"

      - uses: shivammathur/setup-php@v2
        if: steps.there.outputs.exists == 'no'
        with:
          php-version: ${{ vars.PHP_VERSION }}
          extensions: bcmath, intl, gd, zip, pdo_mysql
          coverage: none

      - uses: actions/setup-node@v4
        if: steps.there.outputs.exists == 'no'
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: backend/package-lock.json

      - name: No destructive migrations (unless marked)
        if: steps.there.outputs.exists == 'no'
        run: |
          PREV=$(git describe --tags --abbrev=0 --match 'v*' "$TAG^" 2>/dev/null) || exit 0   # first release
          bad=0
          for f in $(git diff --name-only --diff-filter=A "$PREV" "$TAG" -- backend/database/migrations); do
            awk '/function down/{exit} 1' "$f" | grep -nE 'dropColumn|renameColumn|dropIfExists|->change\(\)' && { echo "::warning::$f"; bad=1; }
          done
          [[ $bad == 0 ]] || git log --format=%B "$PREV..$TAG" | grep -F '[destructive-migration]' >/dev/null \
            || { echo "::error::Destructive migration since $PREV (17.9 Migration rule). Add [destructive-migration] to a commit message if intended."; exit 1; }

      - name: Test and build
        if: steps.there.outputs.exists == 'no'
        working-directory: backend
        env:                             # MariaDB service above; real env wins over .env
          DB_CONNECTION: mariadb
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: testing
          DB_USERNAME: root
          DB_PASSWORD: root
        run: |
          composer install --no-interaction --no-progress
          cp .env.example .env && php artisan key:generate
          php artisan test
          npm ci && npm run build
          rm .env
          composer install --no-dev --optimize-autoloader --no-interaction --no-progress

      - name: Upload release
        if: steps.there.outputs.exists == 'no'
        run: |
          IN="$BASE/releases/.incoming-$TAG"
          ssh prod "rm -rf '$IN' && mkdir -p '$IN'"
          rsync -az --delete \
            --exclude=/.env --exclude=/storage/ --exclude=/public/storage --exclude=/node_modules/ \
            --exclude=/tests/ --exclude='/bootstrap/cache/*.php' \
            backend/ "prod:$IN/"
          ssh prod "mv '$IN' '$BASE/releases/$TAG'"      # appears only when complete

      - name: Write .env and .my.cnf
        env:
          APP_KEY: ${{ secrets.APP_KEY }}
          DB_USERNAME: ${{ secrets.DB_USERNAME }}
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
          MAIL_USERNAME: ${{ secrets.MAIL_USERNAME }}
          MAIL_PASSWORD: ${{ secrets.MAIL_PASSWORD }}
          GOOGLE_MAPS_JS_KEY: ${{ secrets.GOOGLE_MAPS_JS_KEY }}
          WEB_DOMAIN: ${{ vars.WEB_DOMAIN }}
          ADMIN_DOMAIN: ${{ vars.ADMIN_DOMAIN }}
          API_DOMAIN: ${{ vars.API_DOMAIN }}
          DB_CONNECTION: ${{ vars.DB_CONNECTION }}
          DB_HOST: ${{ vars.DB_HOST }}
          DB_PORT: ${{ vars.DB_PORT }}
          DB_DATABASE: ${{ vars.DB_DATABASE }}
          MAIL_HOST: ${{ vars.MAIL_HOST }}
          MAIL_PORT: ${{ vars.MAIL_PORT }}
          MAIL_SCHEME: ${{ vars.MAIL_SCHEME }}
          MAIL_FROM_ADDRESS: ${{ vars.MAIL_FROM_ADDRESS }}
          GOOGLE_MAPS_MAP_ID: ${{ vars.GOOGLE_MAPS_MAP_ID }}
          OFFICE_LAT: ${{ vars.OFFICE_LAT }}
          OFFICE_LNG: ${{ vars.OFFICE_LNG }}
          OFFICE_RADIUS_M: ${{ vars.OFFICE_RADIUS_M }}
          OFFICE_REQUIRED: ${{ vars.OFFICE_REQUIRED }}
          ALERT_EMAIL_CRITICAL: ${{ vars.ALERT_EMAIL_CRITICAL }}
          MIN_APP_VERSION: ${{ vars.MIN_APP_VERSION }}
          APK_URL: ${{ vars.APK_URL }}
          PRIVACY_VERSION: ${{ vars.PRIVACY_VERSION }}
          HC_SUMMARIZE_URL: ${{ vars.HC_SUMMARIZE_URL }}
          HC_BACKUP_URL: ${{ vars.HC_BACKUP_URL }}
          LOG_MAIL_TO: ${{ vars.LOG_MAIL_TO }}
        run: |
          for v in "$APP_KEY" "$DB_USERNAME" "$DB_PASSWORD" "$MAIL_USERNAME" "$MAIL_PASSWORD" "$GOOGLE_MAPS_JS_KEY"; do
            [[ $v != *"'"* && $v != *$'\n'* ]] || { echo "::error::A secret contains ' or a line break"; exit 1; }
          done
          for v in APP_KEY DB_DATABASE DB_USERNAME DB_PASSWORD ADMIN_DOMAIN API_DOMAIN WEB_DOMAIN; do
            [[ -n ${!v} ]] || { echo "::error::$v is empty"; exit 1; }
          done
          umask 077
          cat > prod.env <<EOF
          APP_NAME=Tracker
          APP_ENV=production
          APP_KEY='$APP_KEY'
          APP_DEBUG=false
          APP_URL=https://$ADMIN_DOMAIN
          APP_TIMEZONE=UTC
          DISPLAY_TIMEZONE=Asia/Kolkata
          WEB_DOMAIN=$WEB_DOMAIN
          ADMIN_DOMAIN=$ADMIN_DOMAIN
          API_DOMAIN=$API_DOMAIN
          LOG_CHANNEL=stack
          LOG_STACK=daily${LOG_MAIL_TO:+,critical_mail}
          LOG_MAIL_TO=$LOG_MAIL_TO
          LOG_LEVEL=warning
          DB_CONNECTION=${DB_CONNECTION:-mysql}
          DB_HOST=${DB_HOST:-localhost}
          DB_PORT=${DB_PORT:-3306}
          DB_DATABASE=$DB_DATABASE
          DB_USERNAME='$DB_USERNAME'
          DB_PASSWORD='$DB_PASSWORD'
          SESSION_DRIVER=database
          SESSION_SECURE_COOKIE=true
          CACHE_STORE=database
          QUEUE_CONNECTION=sync
          MAIL_MAILER=smtp
          MAIL_HOST=$MAIL_HOST
          MAIL_PORT=${MAIL_PORT:-465}
          MAIL_SCHEME=${MAIL_SCHEME:-smtps}
          MAIL_USERNAME='$MAIL_USERNAME'
          MAIL_PASSWORD='$MAIL_PASSWORD'
          MAIL_FROM_ADDRESS=$MAIL_FROM_ADDRESS
          MAIL_FROM_NAME=Tracker
          GOOGLE_MAPS_JS_KEY='$GOOGLE_MAPS_JS_KEY'
          GOOGLE_MAPS_MAP_ID=$GOOGLE_MAPS_MAP_ID
          OFFICE_LAT=$OFFICE_LAT
          OFFICE_LNG=$OFFICE_LNG
          OFFICE_RADIUS_M=${OFFICE_RADIUS_M:-200}
          OFFICE_REQUIRED=${OFFICE_REQUIRED:-false}
          ALERT_EMAIL_CRITICAL=${ALERT_EMAIL_CRITICAL:-false}
          MIN_APP_VERSION=${MIN_APP_VERSION:-0}
          APK_URL=$APK_URL
          ${PRIVACY_VERSION:+PRIVACY_VERSION=$PRIVACY_VERSION}
          HC_SUMMARIZE_URL=$HC_SUMMARIZE_URL
          HC_BACKUP_URL=$HC_BACKUP_URL
          EOF
          printf "[client]\nuser='%s'\npassword='%s'\nhost=%s\nport=%s\n" \
            "$DB_USERNAME" "$DB_PASSWORD" "${DB_HOST:-localhost}" "${DB_PORT:-3306}" > my.cnf
          ssh prod "umask 077; mkdir -p '$BASE/shared' && cat > '$BASE/shared/.env'" < prod.env
          ssh prod "umask 077; cat > '$BASE/shared/.my.cnf'" < my.cnf
          rm -f prod.env my.cnf

      - name: Activate
        id: activate
        run: |
          echo "previous=$(ssh prod "basename \"\$(readlink '$BASE/current')\"")" >> "$GITHUB_OUTPUT"
          ssh prod "PHP='$PHP_BIN' KEEP='${{ vars.KEEP_RELEASES }}' bash '$BASE/releases/$TAG/deploy/activate.sh' '$BASE' '$TAG'"

      - name: Smoke test
        run: sleep 5 && bash scripts/smoke.sh "${{ vars.WEB_DOMAIN }}"

      - name: Switch back to the previous release
        if: failure() && steps.activate.outcome == 'success' && startsWith(steps.activate.outputs.previous, 'v') && steps.activate.outputs.previous != env.TAG
        env:
          PREV: ${{ steps.activate.outputs.previous }}
        run: |
          ssh prod "PHP='$PHP_BIN' SKIP_BACKUP=1 bash '$BASE/releases/$PREV/deploy/activate.sh' '$BASE' '$PREV'"
          echo "::error::Smoke test failed for $TAG, live site switched back to $PREV. $TAG's migrations stay applied (additive only)."
```

GitHub emails the person who pushed the tag when a run fails. Free plan: 2,000 Action minutes/month for private repos, no card; a deploy takes ~4 min.

### `backend/deploy/activate.sh` (committed, runs on the server)

```bash
#!/usr/bin/env bash
# Usage: activate.sh <base> <tag>     env: PHP (php binary), KEEP (releases kept, default 3), SKIP_BACKUP=1
# Makes releases/<tag> the live site. Run by GitHub Actions; safe to run by hand.
set -euo pipefail
BASE=${1:?base dir}; TAG=${2:?tag}
PHP=${PHP:-php}; KEEP=${KEEP:-3}
REL="$BASE/releases/$TAG"
[[ -f "$REL/artisan" ]] || { echo "No release at $REL"; exit 1; }

# Shared by every release: one .env, one storage (photos, selfies, logs, sessions, maintenance flag)
ln -sfn "$BASE/shared/.env" "$REL/.env"
rm -rf "$REL/storage" && ln -sfn "$BASE/shared/storage" "$REL/storage"
ln -sfn "$BASE/shared/storage/app/public" "$REL/public/storage"

cd "$REL"
# Dump only when this release changes the schema (no `locations` rows: append-only, see backup.sh)
if [[ ${SKIP_BACKUP:-} != 1 ]] && $PHP artisan migrate:status --pending 2>/dev/null | grep -q Pending; then
  echo "Backup: $(bash "$REL/deploy/backup.sh" "$BASE")"
fi
$PHP artisan down --retry=30 || true
trap '$PHP "$REL/artisan" up' EXIT               # site comes back even if a step fails
$PHP artisan migrate --force
$PHP artisan optimize                             # config/routes/views cached with this release's paths
$PHP artisan filament:optimize

# Atomic switch: docroots and cron use $BASE/current
ln -sfn "$REL" "$BASE/current.new" && mv -Tf "$BASE/current.new" "$BASE/current"
echo "Live: $TAG"

# Keep the newest $KEEP releases, never the live one
live=$(readlink "$BASE/current")
ls -1dt "$BASE"/releases/*/ | sed 's#/$##' | tail -n +$((KEEP + 1)) | while read -r d; do
  [[ $d == "$live" ]] || rm -rf "$d"
done
```

> `ponytail:` PHP's realpath cache may serve the old release for up to ~2 min after the switch (`realpath_cache_ttl`). Harmless here (both releases work with the new schema); if it ever matters, ask the host to reload PHP-FPM after deploy.

### Check the scripts once (on your PC)

```bash
B=$(mktemp -d); mkdir -p $B/shared/storage/app/public $B/releases/v1/public $B/releases/v2/public
touch $B/shared/.env $B/releases/v1/artisan $B/releases/v2/artisan
printf '#!/bin/sh\ntrue\n' > $B/php && chmod +x $B/php
for t in v1 v2; do mkdir -p $B/releases/$t/deploy && cp backend/deploy/*.sh $B/releases/$t/deploy/; done
PHP=$B/php SKIP_BACKUP=1 bash backend/deploy/activate.sh $B v1 && sleep 1
PHP=$B/php SKIP_BACKUP=1 KEEP=1 bash backend/deploy/activate.sh $B v2
test "$(readlink $B/current)" = "$B/releases/v2" && test ! -d $B/releases/v1 && echo OK
```

---

## 17.10 Backups, restore and monitoring

**One backup path: a server cron** (17.6 step 9) runs `backup.sh --daily`, which dumps the DB and pushes an **encrypted** copy of DB + photos + selfies to the company cloud drive with `rclone` (17.2 #14). Not a GitHub workflow: Actions artifacts are capped at 500 MB for the whole repo, `locations` alone grows past that, and photos can't go there at all. One script on the server covers everything; healthchecks.io is its alarm.

| What | How | Where | Kept |
|---|---|---|---|
| Database, before a deploy **with pending migrations** | `activate.sh` → `backup.sh` (no `locations` rows) | Server `~/backups/db-*` | Newest 7 dumps |
| Database, daily | Cron 02:30 → `backup.sh --daily`: whole DB without `locations` rows | Server `~/backups/db-*` | Newest 7 dumps |
| `locations`, daily | Same run: rows **received** yesterday (UTC) → `loc-YYYY-MM-DD.sql.gz`. Append-only, so the day files add up to the table | Server `~/backups/loc-*` | 7 days |
| **Off-site** | Same run: `rclone` to `tracker-crypt:` (encrypted with `BACKUP_PASSPHRASE`). 90 days of `loc-*` ≈ the table size (0.65–3.2 GB, 17.3) before gzip; fits a 15 GB free tier with photos for small teams, check drive usage monthly | Company cloud drive | `db-*` 7 days, `loc-*` 90 days (= `tracker.retention_days`), photos + selfies mirrored, changed/deleted files 30 days |
| `.env` values, keystore, passwords, rclone crypt passwords | Password manager (`.env` is rebuilt from GitHub on every deploy) | — | — |
| Host's own backups (JetBackup etc.) | Turn on if offered | Host | Extra safety. Can replace rclone **only** if the host confirms retention (≥ 7 days, DB + files) in writing |

### `backend/deploy/backup.sh`

```bash
#!/usr/bin/env bash
# Usage: backup.sh [base] [--daily]   Prints the dump path. Credentials from shared/.my.cnf, never the command line.
#   always:  ~/backups/db-<time>.sql.gz = whole DB except `locations` rows (its table structure is included)
#   --daily: + loc-<yesterday UTC>.sql.gz, + encrypted off-site copy (rclone), + healthchecks.io ping
set -euo pipefail
BASE=${1:-$HOME/tracker}; DAILY=${2:-}
OUT=$HOME/backups; mkdir -p "$OUT"; chmod 700 "$OUT"
R=${RCLONE:-$HOME/bin/rclone}
env_get() { grep "^$1=" "$BASE/shared/.env" | cut -d= -f2- | tr -d "'\""; }
DB=$(env_get DB_DATABASE); HC=$(env_get HC_BACKUP_URL || true)
dump() { mysqldump --defaults-file="$BASE/shared/.my.cnf" --single-transaction --quick --no-tablespaces "$@"; }
fail() { [[ -n $DAILY && -n $HC ]] && curl -fsS -m 10 "$HC/fail" >/dev/null; echo "Backup FAILED: $1" >&2; exit 1; }

F="$OUT/db-$(date +%F-%H%M%S).sql.gz"
{ dump --ignore-table="$DB.locations" "$DB" &&
  dump --no-data --skip-add-drop-table "$DB" locations | sed 's/^CREATE TABLE /CREATE TABLE IF NOT EXISTS /'
} | gzip > "$F" || { rm -f "$F"; fail dump; }

if [[ $DAILY == --daily ]]; then
  D=$(date -u -d yesterday +%F); L="$OUT/loc-$D.sql.gz"
  dump --no-create-info --insert-ignore --where="received_at >= '$D' AND received_at < '$D' + INTERVAL 1 DAY" "$DB" locations \
    | gzip > "$L" || { rm -f "$L"; fail locations; }
  if [[ -x $R ]]; then
    $R copy "$OUT" tracker-crypt:db --include 'db-*' --include 'loc-*' || fail rclone
    $R delete tracker-crypt:db --min-age 8d --include 'db-*' || fail rclone
    $R delete tracker-crypt:db --min-age 91d --include 'loc-*' || fail rclone
    $R sync "$BASE/shared/storage/app" tracker-crypt:storage --backup-dir "tracker-crypt:storage-old/$(date +%F)" || fail rclone
    $R delete tracker-crypt:storage-old --min-age 30d --rmdirs || fail rclone
  else
    echo "WARNING: no rclone at $R, no off-site copy" >&2
  fi
fi

ls -1t "$OUT"/db-*.sql.gz | tail -n +8 | xargs -r rm -f       # newest 7 dumps
find "$OUT" -name 'loc-*.sql.gz' -mtime +7 -delete
[[ -n $DAILY && -n $HC ]] && curl -fsS -m 10 --retry 3 "$HC" >/dev/null || true
echo "$F"
```

> `ponytail:` dumps are by received day, not by id; a point that arrives during the 00:00 UTC boundary second could land in both files (`--insert-ignore` makes that harmless). Rows deleted by retention stay in older `loc-*` files until those age out (90 days).

### Off-site copy (once)

1. rclone without root, over SSH: `cd ~ && curl -O https://downloads.rclone.org/rclone-current-linux-amd64.zip && unzip -j rclone-current-linux-amd64.zip '*/rclone' -d ~/bin && rm rclone-current-linux-amd64.zip && ~/bin/rclone version`
2. On your PC (has a browser): install rclone, run `rclone authorize "drive"`, log in with the **company** account, copy the token it prints.
3. On the server: `~/bin/rclone config` → new remote `gdrive` (type `drive`, scope `drive.file`, *auto config* = **n**, paste the token) → new remote `tracker-crypt` (type `crypt`, remote `gdrive:tracker-backup`, filename encryption `standard`, password = `BACKUP_PASSPHRASE` (generate 32+ chars), password2 = a second generated value). Both passwords → password manager: without them the off-site copy is unreadable.
4. `chmod 600 ~/.config/rclone/rclone.conf`, then `bash ~/tracker/current/deploy/backup.sh ~/tracker --daily` and `~/bin/rclone ls tracker-crypt:` shows the files.

OneDrive works the same (`rclone authorize "onedrive"`, type `onedrive`).

### Restore

`backend/deploy/restore.sh` (committed; run by hand over SSH):

```bash
#!/usr/bin/env bash
# Usage: restore.sh <db-dump.sql.gz> [loc-*.sql.gz ...]   REPLACES every table except `locations`. Takes a safety backup first.
# `locations` is append-only and kept as is; on an empty server pass the loc-* day files to refill it.
set -euo pipefail
BASE=${BASE:-$HOME/tracker}; PHP=${PHP:-php}
FILE=${1:?dump file}; shift
for f in "$FILE" "$@"; do gzip -t "$f" || { echo "$f is missing or damaged"; exit 1; }; done
read -rp "Replace the LIVE database with $(basename "$FILE")? Type RESTORE: " ok
[[ $ok == RESTORE ]] || { echo "Cancelled"; exit 1; }
DB=$(grep '^DB_DATABASE=' "$BASE/shared/.env" | cut -d= -f2 | tr -d "'\"")
my() { mysql --defaults-file="$BASE/shared/.my.cnf" "$@"; }
echo "Safety copy: $(bash "$BASE/current/deploy/backup.sh" "$BASE")"
$PHP "$BASE/current/artisan" down --retry=60
trap '$PHP "$BASE/current/artisan" up' EXIT
drop=$(my -N -e "SET SESSION group_concat_max_len=65535; SELECT GROUP_CONCAT(CONCAT(CHAR(96),table_name,CHAR(96)))
  FROM information_schema.tables WHERE table_schema='$DB' AND table_name<>'locations'")
[[ $drop == NULL ]] || my "$DB" -e "SET FOREIGN_KEY_CHECKS=0; DROP TABLE $drop"     # also tables a newer release added
gunzip -c "$FILE" "$@" | my "$DB"
echo "Restored $(basename "$FILE") $*"
```

| Restore from | Steps |
|---|---|
| Server copy (deploy went bad) | 1. Roll back the code (17.9). 2. `ls -t ~/backups` → the dump from just **before** the bad deploy (the deploy log prints its name; no migrations = no pre-deploy dump, use last night's). 3. `PHP=/opt/cpanel/ea-php83/root/usr/bin/php bash ~/tracker/current/deploy/restore.sh ~/backups/db-….sql.gz` (`locations` stays untouched) |
| Off-site copy (server lost / hacked) | 1. New server: 17.6 steps 2–6, rclone as in *Off-site copy* with the **same two passwords**. 2. `~/bin/rclone copy tracker-crypt:db ~/restore/` (decrypted on the fly). 3. `restore.sh ~/restore/db-<newest>.sql.gz ~/restore/loc-*.sql.gz`. 4. Photos + selfies: `~/bin/rclone copy tracker-crypt:storage ~/tracker/shared/storage/app/` |

**Test a restore once** before go-live, and after any big change, into a local database (same rclone remote on your PC): `rclone copy tracker-crypt:db ./r && gunzip -c r/db-<newest>.sql.gz r/loc-*.sql.gz | mysql tracker_restore_test`, then open a few tables. A backup that was never restored is a guess.

### Monitoring (free, no card)

| Watches | Tool | Setup |
|---|---|---|
| Scheduler stopped (cron gone, PHP error) | healthchecks.io `summarize` check (17.2 #17) | `config/services.php`: `'healthchecks' => ['summarize' => env('HC_SUMMARIZE_URL')]`. On the Step 6 schedule line: `Schedule::command('tracker:summarize')->everyFiveMinutes()->withoutOverlapping(10)->thenPingIf(filled(config('services.healthchecks.summarize')), (string) config('services.healthchecks.summarize'));` |
| Nightly backup missing / failed | healthchecks.io `backup` check | Done by `backup.sh --daily` (`HC_BACKUP_URL`, `/fail` on error) |
| Site / API down, certificate broken | UptimeRobot (17.2 #18) | Monitor `https://api.<domain>/ping`, keyword `"ok":true` |
| Server errors | Laravel log → email | `config/logging.php` channel below; `LOG_STACK=daily,critical_mail` is set by the deploy when `LOG_MAIL_TO` is filled |
| App crashes | Firebase Crashlytics (17.2 #19) | **Optional**, not required for v1 |

```php
// config/logging.php → 'channels'
'critical_mail' => [
    'driver' => 'monolog',
    'level' => 'critical',
    'handler' => Monolog\Handler\NativeMailerHandler::class,
    'with' => ['to' => env('LOG_MAIL_TO', ''), 'subject' => 'Tracker: critical error', 'from' => env('MAIL_FROM_ADDRESS', 'noreply@localhost')],
],
```

Laravel logs uncaught exceptions as `error`; to get mails for database outages add `$exceptions->level(PDOException::class, Psr\Log\LogLevel::CRITICAL);` in `bootstrap/app.php` → `withExceptions`.

> `ponytail:` `NativeMailerHandler` uses PHP `mail()` (the host's sendmail), not SMTP. If those mails land in spam or errors need grouping, switch to Sentry's free plan (`sentry/sentry-laravel`, no card).

---

## 17.11 Security checklist

- [ ] `APP_DEBUG=false`; `shared/.env` and `shared/.my.cnf` are `chmod 600`; no `.env` in Git
- [ ] Document roots point to `current/public` only (smoke test `.env` → 404)
- [ ] Actions SSH key used only for deploy, server fingerprint pinned in `SSH_KNOWN_HOSTS`; your own SSH uses a separate key
- [ ] All credentials in GitHub **Secrets** (not Variables); every value also in the password manager
- [ ] `APP_KEY`, `BACKUP_PASSPHRASE` and rclone password2 stored in the password manager (losing them = lost 2FA / unreadable backups); `rclone.conf` is `chmod 600`
- [ ] Workflows only run on `v*` tags or by hand; repo collaborators with write access reviewed (they can deploy)
- [ ] If the Google key is used: restricted by referrer + API, quota cap, budget alert
- [ ] Super Admin and all staff use 2FA (Step 7)
- [ ] HTTPS forced on all three domains
- [ ] healthchecks.io `backup` check green and one restore tested
- [ ] Keystore backed up in two places

---

## 17.12 Done when

- [ ] Skeleton deploy done right after Step 4 (see *When* at the top)
- [ ] Gate A: 17.4 checklist ticked; GitHub Variables + Secrets filled (17.5)
- [ ] Gate B: CI tests green on MariaDB; `tracker:preflight` passes on the server
- [ ] Gate C: *Deploy* run green (smoke script passes) + manual checks pass; test data removed
- [ ] Signed APK at `APK_URL`, installed on staff phones and talking to `https://api.<domain>/`; developer verification checked (17.8)
- [ ] Rollback tried once: deploy the previous tag by hand, then the current one again
- [ ] `deploy.yml`, `backend/deploy/*.sh`, `scripts/smoke.sh` committed; healthchecks.io `summarize` + `backup` and UptimeRobot green; restore tested
