# Step 17 — Deployment (Shared Hosting + GitHub Actions)

Put the Laravel backend (website + admin + API) live on shared hosting (cPanel) and point the Android app at it. **GitHub Actions** builds, tests and deploys every release tag over SSH; rollback is one click. Done in four phases, **in order, never skipping a gate**:

```
A. Collect      every account, credential and server requirement (17.2–17.4)
      │  gate: checklist 17.4 fully ticked, GitHub variables + secrets filled (17.5)
B. Verify       CI green + automatic checks on the server (17.5)
      │  gate: `php artisan tracker:preflight` all green
C. Deploy       first install (17.6), then smoke tests (17.7)
      │  gate: smoke tests green → release Android app (17.8)
D. Operate      updates, rollback (17.9), backups + restore (17.10)
```

**Prerequisites:** Steps 1–15 built and `php artisan test` passing locally. Step 16 (website) is on hold, so the root domain shows the placeholder welcome page for now.

### How a deploy works

```
PC: git tag v1.0.4 && git push origin v1.0.4
        │
GitHub Actions (deploy.yml)
  1. test   composer install, php artisan test, npm run build
  2. pack   composer install --no-dev -o   (server needs no Composer, Node or Git)
  3. upload rsync backend/ → ~/tracker/releases/v1.0.4/
  4. .env   rendered from repo Variables + Secrets → ~/tracker/shared/.env
  5. go     activate.sh: DB backup → down → migrate → optimize → switch `current` symlink → up
  6. check  scripts/smoke.sh against the live domains
            └─ fails? → automatic switch back to the previous release
```

Server layout:

```
~/tracker/
├── current -> releases/v1.0.4      ← all three docroots point to ~/tracker/current/public
├── releases/
│   ├── v1.0.2/  v1.0.3/  v1.0.4/   ← last 5 kept; rollback = switch the symlink back
└── shared/
    ├── .env  .my.cnf               ← written by Actions, chmod 600
    └── storage/                    ← photos, selfies, logs, sessions (shared by all releases)
~/backups/db-*.sql.gz               ← 14 days on the server; encrypted copy in GitHub (17.10)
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
| Scheduler (summaries, geocode, alerts, auto check-out, prune) | One cron line every minute | Steps 6, 11, 12 |
| Android app | Release APK/AAB with `https://api.example.com/` | Play Store: Step 18 |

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
| 5 | **SSL certificates** for all three domains | HTTPS (required by Android, PWA, Maps) | cPanel → *SSL/TLS Status* → *Run AutoSSL* (free) after DNS points to the host. Or Cloudflare (#12) |
| 6 | **Email account for sending** (SMTP host, port, user, password, from address) | Critical alert emails (Step 12), Nominatim contact address (Step 6), staff password reset | cPanel → *Email Accounts* → create `noreply@example.com` → *Connect Devices* shows SMTP host / port (465 SSL or 587 TLS). Or a mail service (Zoho, Brevo) if the host's mail lands in spam |
| 7 | **Google Maps JavaScript API key** *(optional — card needed)* | Admin live map (Step 14) | [console.cloud.google.com](https://console.cloud.google.com) → create project → *Billing* → link a billing account (card needed; usage stays in the free cap) → *APIs & Services* → *Library* → enable **Maps JavaScript API** → *Credentials* → *Create API key* → *Restrict*: HTTP referrers `https://admin.example.com/*`, API restriction = Maps JavaScript API |
| 8 | **Google Map ID** (vector) *(optional)* | Admin live map styling | Google Cloud → *Google Maps Platform* → *Map Management* → *Create Map ID* → type *JavaScript*, *Vector*. Optional: *Map Styles* → create light + dark style → attach to the Map ID |
| 9 | **Google quota cap** *(only with #7)* | Protects against a leaked key | Google Cloud → *APIs & Services* → Maps JavaScript API → *Quotas* → set *Map loads per day* (e.g. 500). Also *Billing* → *Budgets & alerts* → ₹500 budget alert |
| 10 | **GitHub Actions SSH key** + server fingerprint | Actions logs in to the server to deploy and back up | On your PC: `ssh-keygen -t ed25519 -C github-actions-tracker -f ~/.ssh/tracker_actions -N ""` → cPanel → *SSH Access* → *Import Key* (paste `tracker_actions.pub`) → *Authorize*. Fingerprint: `ssh-keyscan -p PORT host > known_hosts` and compare `ssh-keygen -lf known_hosts` with what your own first `ssh` login showed. Save both as secrets (17.5), then delete the local private key (make a new one if ever needed) |
| 11 | **Office location** (lat, lng, radius) | Attendance distance from office (Step 11) | Google Maps → right-click the office → click the coordinates to copy. Radius: 200 m default |
| 12 | **First Super Admin** (name, email, strong password) | First login to the admin panel (Step 7) | Decide who. Created on the server with `php artisan tracker:create-admin`; 2FA set up at first login with Google Authenticator / Microsoft Authenticator |
| 13 | **Android release keystore** (file, store password, key alias, key password) | Signing the release app; **every future update must use the same key** | Android Studio → *Build* → *Generate Signed App Bundle / APK* → *Create new…* Store the `.jks` file + passwords in the password manager **and** an offline backup. Losing it = can't update the installed app |

Without #7–#9 the app works fully; only the admin live map shows "Map not set up yet" (Step 14). Add the key any time later: set the secret/variable (17.5) and re-run the deploy.

### Optional now

| # | Item | When | How |
|---|---|---|---|
| 14 | Cloudflare account | If you want DNS + SSL + CDN in front of the host | [dash.cloudflare.com](https://dash.cloudflare.com) → *Add site* → change nameservers at the registrar → SSL mode **Full (strict)** → *Origin Certificates* → install on the host. Then also do 17.6 step 9 (trusted proxies) |
| 15 | GitHub account access for the person deploying | Seeing releases / tags | Repo → *Settings* → *Collaborators* |

### Not needed yet (later steps)

| Item | Step |
|---|---|
| Cloudflare **Turnstile** keys | Step 16 website forms (on hold) |
| Firebase project / `google-services.json` | Push notifications (not planned yet) |
| Google Play Console ($25) | Step 18 |
| Maps SDK for **Android** key | Only if the employee app gets a map |

---

## 17.3 Server requirements (ask the host / check in cPanel)

| Requirement | Value | Where to check |
|---|---|---|
| PHP | **8.2+** (8.3 preferred), per domain | cPanel → *MultiPHP Manager* or *Select PHP Version* |
| PHP extensions | ctype, curl, dom, fileinfo, filter, gd, hash, mbstring, openssl, pcre, pdo, pdo_mysql, session, tokenizer, xml, zip, **bcmath, intl** | *Select PHP Version* → *Extensions* |
| PHP limits | `upload_max_filesize` ≥ 10M, `post_max_size` ≥ 40M, `max_file_uploads` ≥ 12, `memory_limit` ≥ 256M, `max_execution_time` ≥ 60 | *MultiPHP INI Editor* (per domain: set for all three) |
| `proc_open` / `exec` | Not disabled (Composer and some artisan commands need them) | *Select PHP Version* → *Options* → `disable_functions` |
| Database | MySQL 8 or MariaDB 10.6+ | cPanel home → *Server information* |
| Composer, Node, Git | **Not needed** on the server: GitHub Actions builds `vendor/` and `public/build` | — |
| SSH from GitHub Actions | Key login allowed from outside (some hosts firewall unknown IPs) | 17.6 step 5 tests it |
| Subdomains with custom document root | `admin.` and `api.` → `tracker/current/public` | cPanel → *Domains* → *Create a New Domain* (uncheck "share document root", set root) |
| Cron | Every minute allowed | cPanel → *Cron Jobs*. Some hosts allow every 5 min only: tell the host or accept 5-min delay on alerts |
| Disk | ≥ 10 GB free (photos, selfies, location rows) | cPanel home → *Disk usage* |
| Outbound HTTPS | To `nominatim.openstreetmap.org` (Step 6) | `curl -I https://nominatim.openstreetmap.org` over SSH |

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
- [ ] `APP_KEY` generated, `BACKUP_PASSPHRASE` generated (17.5)
- [ ] All GitHub Variables + Secrets set (17.5)
- [ ] Server requirements 17.3 all OK

---

## 17.5 Gate B — verify before going live

### CI

Every deploy runs `php artisan test` and `npm run build` on GitHub before anything reaches the server; a red test stops the deploy. Run them on your PC before tagging too:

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
| `KEEP_RELEASES` | `5` | Releases kept for rollback (~150 MB each) |
| `WEB_DOMAIN` / `ADMIN_DOMAIN` / `API_DOMAIN` | `example.com` / `admin.example.com` / `api.example.com` | `.env`, smoke test |
| `DB_CONNECTION` / `DB_HOST` / `DB_PORT` / `DB_DATABASE` | `mysql` / `localhost` / `3306` / `cpuser_tracker` | `.env` |
| `MAIL_HOST` / `MAIL_PORT` / `MAIL_SCHEME` / `MAIL_FROM_ADDRESS` | `mail.example.com` / `465` / `smtps` / `noreply@example.com` | `.env` |
| `OFFICE_LAT` / `OFFICE_LNG` / `OFFICE_RADIUS_M` / `OFFICE_REQUIRED` | `22.5726` / `88.3639` / `200` / `false` | `.env` (lat/lng optional) |
| `ALERT_EMAIL_CRITICAL` | `false` | `.env` |
| `GOOGLE_MAPS_MAP_ID` | *(empty until Google billing exists)* | `.env` — **optional** |

**Secrets** (write-only, masked in logs):

| Name | How to get | Notes |
|---|---|---|
| `SSH_PRIVATE_KEY` | 17.2 #10 | Private half of the Actions key |
| `SSH_KNOWN_HOSTS` | 17.2 #10 | Pins the server fingerprint (stops man-in-the-middle) |
| `APP_KEY` | On your PC: `cd backend && php artisan key:generate --show` | **Never change it** after go-live: 2FA secrets and encrypted columns become unreadable. Also in the password manager |
| `DB_USERNAME` / `DB_PASSWORD` | 17.2 #4 | |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | 17.2 #6 | |
| `GOOGLE_MAPS_JS_KEY` | 17.2 #7 | **Optional.** Empty = live map shows "Map not set up yet", nothing else affected |
| `BACKUP_PASSPHRASE` | Password manager → generate 32+ chars | Encrypts off-site DB backups (17.10). Lose it = those backups are unreadable |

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

        $this->check('upload_max_filesize ≥ 10M', $this->bytes(ini_get('upload_max_filesize')) >= 10 << 20, ini_get('upload_max_filesize'));
        $this->check('post_max_size ≥ 40M', $this->bytes(ini_get('post_max_size')) >= 40 << 20, ini_get('post_max_size'));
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
        $this->check('Office location set', config('attendance.office') !== null, 'optional, but distance-from-office needs it');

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

Run it on the server after the first deploy and after any server change: `cd ~/tracker/current && $PHP artisan tracker:preflight` (everything must pass, except "Scheduler" until cron has run for 5 minutes).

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
3. **Domains in cPanel**: root domain docroot and the two subdomains → `tracker/current/public`. If the root domain is locked to `public_html`: `rm -rf ~/public_html && ln -s ~/tracker/current/public ~/public_html` (only on a fresh account; check it's empty first). Opening any domain now shows "Coming soon".
4. **SSL**: cPanel → *SSL/TLS Status* → *Run AutoSSL*. All three domains must show a valid certificate.
5. **GitHub**: Variables + Secrets from 17.5 filled. Workflows from 17.9 and 17.10 and the scripts in `backend/deploy/` committed on `main`. Test SSH from Actions: repo → *Actions* → *Backup* → *Run workflow* fails at the backup step (no release yet) but must **pass the "SSH config" step**. If SSH times out, the host's firewall blocks GitHub's IPs: open a ticket ("allow SSH key login from GitHub Actions").
6. **First release**: `git tag v1.0.0 && git push origin v1.0.0` → *Actions* → *Deploy* turns green (tests, upload, migrate, smoke). Every domain now serves the real app.
7. **Roles + first admin** (once):
   ```bash
   cd ~/tracker/current
   PHP=/opt/cpanel/ea-php83/root/usr/bin/php
   $PHP artisan shield:generate --all
   $PHP artisan db:seed --class=RoleSeeder --force
   $PHP artisan tracker:create-admin                    # Step 7
   ```
   Don't run the demo seeders (Step 3 sample employees) in production.
8. **Cloudflare only**: trust its proxy so HTTPS and client IPs are correct — `bootstrap/app.php` → `->withMiddleware(fn (Middleware $m) => $m->trustProxies(at: '*'))`. Commit, tag `v1.0.1`, push.
9. **Cron** (cPanel → *Cron Jobs*):
   ```
   * * * * * cd ~/tracker/current && /opt/cpanel/ea-php83/root/usr/bin/php artisan schedule:run >> /dev/null 2>&1
   30 2 * * * bash ~/tracker/current/deploy/backup.sh ~/tracker >> /dev/null 2>&1
   ```
   `cd ~/tracker/current` follows the symlink at every run, so the cron never needs editing after a deploy.
10. **Preflight**: `cd ~/tracker/current && $PHP artisan tracker:preflight --mail=you@example.com` (wait 5 min after the cron for "Scheduler").
11. **Backups**: run *Actions* → *Backup* → *Run workflow* once, download the artifact and **test a restore** (17.10) before real data arrives.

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
check "Ping not on admin domain"   '404'          "$(code https://admin.$D/ping)"
check "HTTP → HTTPS (admin)"       '30[178]'      "$(code http://admin.$D/)"
check ".env not reachable"         '40[34]'       "$(code https://$D/.env)"   # proves docroot = current/public
check "PWA manifest (Step 13)"     '200'          "$(code https://admin.$D/admin.webmanifest)"

exit $fail
```

If "HTTP → HTTPS" fails: cPanel → *Domains* → toggle **Force HTTPS Redirect** for all three (or Cloudflare *Always Use HTTPS*).

### By hand

| Check | Expected |
|---|---|
| Log in as Super Admin | 2FA setup, then dashboard |
| Create a Manager staff account and a test field employee | Both work; manager sees only allowed menus |
| Live map | With key: map loads, no "Map unavailable". Without key: "Map not set up yet" panel, list still updates |
| Install the release app on a real phone (17.8), log in as the test employee, check in, walk 5 min | Point appears on the live map within ~3 min; Step 12 heartbeat shows phone status |
| Submit a test visit with photos | Photos visible in the admin; QR review link opens on the website domain |
| 10 min later | Distance & time shows the test day (scheduler works); stop addresses filled (Nominatim works) |
| Delete / deactivate the test employee and test data | Clean start for real users |

---

## 17.8 Android release (pointing to production)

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
3. Build: `./gradlew assembleRelease` (APK for direct install on staff phones now) — `bundleRelease` (AAB) is for the Play Store in Step 18.
4. Install on 1–2 test phones first (17.7), then on all staff phones. Bump `versionCode` for every new build.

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
| Bad release **broke data** | Roll back the code as above, then restore the DB backup taken just before that deploy (17.10 *Restore*) |

Downtime per deploy is only `migrate` + `optimize` (seconds, maintenance page with `Retry-After`). Phones queue points offline, so nothing is lost.

**Migration rule** (makes rollback safe without restoring): a release may only **add** tables/columns/indexes. Renaming or dropping happens one release **later**, after no live code uses the old name. Old code ignores new columns, so switching back is always safe.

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
    steps:
      - name: Check tag
        run: '[[ "$TAG" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || { echo "::error::Tag must look like v1.2.3"; exit 1; }'

      - uses: actions/checkout@v4
        with:
          ref: ${{ env.TAG }}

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
          extensions: bcmath, intl, gd, zip, pdo_sqlite
          coverage: none

      - uses: actions/setup-node@v4
        if: steps.there.outputs.exists == 'no'
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: backend/package-lock.json

      - name: Test and build
        if: steps.there.outputs.exists == 'no'
        working-directory: backend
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
          LOG_CHANNEL=daily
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
# Usage: activate.sh <base> <tag>     env: PHP (php binary), KEEP (releases kept, default 5), SKIP_BACKUP=1
# Makes releases/<tag> the live site. Run by GitHub Actions; safe to run by hand.
set -euo pipefail
BASE=${1:?base dir}; TAG=${2:?tag}
PHP=${PHP:-php}; KEEP=${KEEP:-5}
REL="$BASE/releases/$TAG"
[[ -f "$REL/artisan" ]] || { echo "No release at $REL"; exit 1; }

# Shared by every release: one .env, one storage (photos, selfies, logs, sessions, maintenance flag)
ln -sfn "$BASE/shared/.env" "$REL/.env"
rm -rf "$REL/storage" && ln -sfn "$BASE/shared/storage" "$REL/storage"
ln -sfn "$BASE/shared/storage/app/public" "$REL/public/storage"

cd "$REL"
[[ ${SKIP_BACKUP:-} == 1 ]] || echo "Backup: $(bash "$REL/deploy/backup.sh" "$BASE")"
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

## 17.10 Backups and restore

| What | How | Where | Kept |
|---|---|---|---|
| Database, before every deploy | `activate.sh` → `backup.sh` | Server `~/backups` | 14 days |
| Database, daily | Cron 02:30 (17.6 step 9) | Server `~/backups` | 14 days |
| Database, **off-site**, daily | `backup.yml` workflow: fresh dump, **encrypted**, stored as a GitHub artifact | GitHub *Actions* → *Backup* run → *Artifacts* | 7 days |
| Photos + selfies (`shared/storage/app`) | Weekly from your PC: `rsync -az -e "ssh -p PORT" cpuser@host:tracker/shared/storage/app/ ~/tracker-backup/storage/` | Your PC / company drive | Your choice |
| `.env` values, keystore, passwords | Password manager (`.env` is rebuilt from GitHub on every deploy) | — | — |
| Host's own backups (JetBackup etc.) | Turn on if offered | Host | Extra safety, never the only copy |

### `backend/deploy/backup.sh`

```bash
#!/usr/bin/env bash
# Usage: backup.sh [base]   Dumps the DB to ~/backups, prints the file path. Keeps 14 days.
# Credentials come from shared/.my.cnf (written by the deploy), never the command line.
set -euo pipefail
BASE=${1:-$HOME/tracker}
OUT=$HOME/backups; mkdir -p "$OUT"; chmod 700 "$OUT"
DB=$(grep '^DB_DATABASE=' "$BASE/shared/.env" | cut -d= -f2 | tr -d "'\"")
F="$OUT/db-$(date +%F-%H%M%S).sql.gz"
mysqldump --defaults-file="$BASE/shared/.my.cnf" --single-transaction --quick --no-tablespaces "$DB" | gzip > "$F" \
  || { rm -f "$F"; echo "Backup FAILED" >&2; exit 1; }
find "$OUT" -name 'db-*.sql.gz' -mtime +14 -delete
echo "$F"
```

### `.github/workflows/backup.yml`

```yaml
name: Backup

on:
  schedule:
    - cron: '0 22 * * *'             # 03:30 IST
  workflow_dispatch:

permissions:
  contents: read

env:
  BASE: ${{ vars.DEPLOY_PATH }}

jobs:
  backup:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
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

      - name: Dump, download, encrypt
        env:
          PASS: ${{ secrets.BACKUP_PASSPHRASE }}
        run: |
          [[ ${#PASS} -ge 20 ]] || { echo "::error::BACKUP_PASSPHRASE missing or short"; exit 1; }
          F=$(ssh prod "bash '$BASE/current/deploy/backup.sh' '$BASE'" | tail -n1)
          N="$(basename "$F").gpg"
          ssh prod "cat '$F'" | gpg --batch --yes --pinentry-mode loopback --passphrase-fd 3 \
            --symmetric --cipher-algo AES256 -o "$N" 3<<<"$PASS"
          test -s "$N"
          echo "NAME=$N" >> "$GITHUB_ENV"

      - uses: actions/upload-artifact@v4
        with:
          name: ${{ env.NAME }}
          path: ${{ env.NAME }}
          retention-days: 7
          compression-level: 0        # already gzipped + encrypted
```

A failed scheduled run emails whoever last changed `backup.yml`: that's the backup alarm. Keep GitHub notification emails on.

> `ponytail:` GitHub Free gives 500 MB artifact storage for private repos. 7 copies fit while a dump is < ~60 MB gzipped (check the size in the run). Above that: `retention-days: 3`, or push the encrypted file to Google Drive with `rclone` instead.

### Restore

`backend/deploy/restore.sh` (committed; run by hand over SSH):

```bash
#!/usr/bin/env bash
# Usage: restore.sh <dump.sql.gz>   REPLACES the whole live database. Takes a safety backup first.
set -euo pipefail
BASE=${BASE:-$HOME/tracker}; PHP=${PHP:-php}
FILE=${1:?dump file}
[[ -s $FILE ]] || { echo "No file $FILE"; exit 1; }
gzip -t "$FILE" || { echo "$FILE is damaged"; exit 1; }
read -rp "Replace the LIVE database with $(basename "$FILE")? Type RESTORE: " ok
[[ $ok == RESTORE ]] || { echo "Cancelled"; exit 1; }
DB=$(grep '^DB_DATABASE=' "$BASE/shared/.env" | cut -d= -f2 | tr -d "'\"")
echo "Safety copy: $(bash "$BASE/current/deploy/backup.sh" "$BASE")"
$PHP "$BASE/current/artisan" down --retry=60
trap '$PHP "$BASE/current/artisan" up' EXIT
$PHP "$BASE/current/artisan" db:wipe --force      # drops tables a newer release added
gunzip < "$FILE" | mysql --defaults-file="$BASE/shared/.my.cnf" "$DB"
echo "Restored $(basename "$FILE")"
```

| Restore from | Steps |
|---|---|
| Server copy (deploy went bad) | 1. Roll back the code (17.9). 2. `ls -t ~/backups` → the dump from just **before** the bad deploy (the deploy log prints its name). 3. `PHP=/opt/cpanel/ea-php83/root/usr/bin/php bash ~/tracker/current/deploy/restore.sh ~/backups/db-….sql.gz` |
| Off-site copy (server lost / hacked) | 1. *Actions* → *Backup* → newest run → download the artifact, unzip. 2. `gpg -d db-….sql.gz.gpg > db.sql.gz` (asks for `BACKUP_PASSPHRASE`). 3. New server: 17.6 steps 2–6, then `scp -P PORT db.sql.gz cpuser@host:backups/` and run `restore.sh` as above. 4. Copy photos back: `rsync -az ~/tracker-backup/storage/ cpuser@host:tracker/shared/storage/app/` |

**Test a restore once** before go-live, and after any big change, into a local database: `gpg -d db-….sql.gz.gpg | gunzip | mysql tracker_restore_test`, then open a few tables. A backup that was never restored is a guess.

---

## 17.11 Security checklist

- [ ] `APP_DEBUG=false`; `shared/.env` and `shared/.my.cnf` are `chmod 600`; no `.env` in Git
- [ ] Document roots point to `current/public` only (smoke test `.env` → 404)
- [ ] Actions SSH key used only for deploy, server fingerprint pinned in `SSH_KNOWN_HOSTS`; your own SSH uses a separate key
- [ ] All credentials in GitHub **Secrets** (not Variables); every value also in the password manager
- [ ] `APP_KEY` and `BACKUP_PASSPHRASE` stored in the password manager (losing them = lost 2FA / unreadable backups)
- [ ] Workflows only run on `v*` tags or by hand; repo collaborators with write access reviewed (they can deploy)
- [ ] If the Google key is used: restricted by referrer + API, quota cap, budget alert
- [ ] Super Admin and all staff use 2FA (Step 7)
- [ ] HTTPS forced on all three domains
- [ ] Nightly *Backup* runs green and one restore tested
- [ ] Keystore backed up in two places

---

## 17.12 Done when

- [ ] Gate A: 17.4 checklist ticked; GitHub Variables + Secrets filled (17.5)
- [ ] Gate B: CI tests green; `tracker:preflight` passes on the server
- [ ] Gate C: *Deploy* run green (smoke script passes) + manual checks pass; test data removed
- [ ] Release APK installed on staff phones and talking to `https://api.<domain>/`
- [ ] Rollback tried once: deploy the previous tag by hand, then the current one again
- [ ] `deploy.yml`, `backup.yml`, `backend/deploy/*.sh`, `scripts/smoke.sh` committed; nightly *Backup* green; restore tested
