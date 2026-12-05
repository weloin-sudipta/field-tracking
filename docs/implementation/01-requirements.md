# Step 1 — Requirements (Tools, Accounts, Hosting)

Everything needed before writing code. Status column reflects the dev machine checked on 2026-12-04 (Ubuntu 24.04).

---

## 1.1 Dev machine software

| Tool | Required version | Used for | Status |
|---|---|---|---|
| Git | 2.x | Version control | ✅ 2.43.0 |
| PHP (CLI) | 8.2+ (8.3 recommended) | Laravel backend | ✅ 8.3.6 |
| Composer | 2.x | PHP packages | ✅ 2.9.3 |
| Node.js + npm | 20.19+ / 22 LTS | Build Tailwind/Vite assets locally (shared hosting has no Node) | ✅ 22.21.1 / 10.9.4 |
| MySQL / MariaDB | MySQL 8 or MariaDB 10.6+ (match hosting) | Local database | ✅ MariaDB 10.11.14 |
| JDK | 17 or 21 | Android build (Android Studio bundles its own) | ✅ OpenJDK 21 |
| Android Studio | Latest stable | Android app | ✅ installed (snap) |
| Android SDK | Platform for current Play target API; min SDK 26 (Android 8.0) | Android app | ✅ `~/Android` (verify platform version in SDK Manager) |
| Code editor | VS Code / PhpStorm | — | — |

### PHP extensions

Laravel needs: `ctype curl dom fileinfo filter hash mbstring openssl pcre pdo pdo_mysql session tokenizer xml`. Also needed: `gd` (image resize), `zip` (Excel export), `bcmath`, `intl`.

| Status | Extensions |
|---|---|
| ✅ Present | ctype, curl, dom, fileinfo, filter, gd, hash, mbstring, openssl, pcre, PDO, pdo_mysql, session, tokenizer, xml, zip |
| ❌ Missing | **bcmath, intl** |

Install missing:

```bash
sudo apt install php8.3-bcmath php8.3-intl
```

### Verify

```bash
git --version && php -v && composer -V && node -v && npm -v && mysql --version && java -version
php -m | grep -Ei 'bcmath|intl|gd|zip|pdo_mysql|mbstring'
```

---

## 1.2 Testing devices

| Device | Why |
|---|---|
| **Real Android phone** (required) | Emulator GPS is fake; real-world accuracy, battery, and background behavior only show on a real device. |
| Xiaomi / Oppo / Vivo / Realme phone (recommended) | These kill background apps aggressively; test the battery-optimization guidance on one. |
| USB cable + Developer Options + USB debugging | Install and debug from Android Studio. |

---

## 1.3 Accounts and API keys

| Account | What to create | Cost | Needed in step |
|---|---|---|---|
| **Google Cloud** *(optional until a card exists)* | Project, billing enabled, **Maps JavaScript API** key (restricted to `admin.` domain), vector **Map ID**. No Android Maps key: the app has no map in v1 | Free within caps (card needed for billing) | Admin live map (Step 14); without it the map shows "Map not set up yet" |
| Firebase *(optional)* | Only if Crashlytics is adopted: Android app → `google-services.json`. No FCM push in v1 | Free | — |
| Cloudflare *(optional)* | Add domain (DNS + free SSL/CDN). Turnstile is not needed in v1 (Step 16) | Free | Deployment |
| healthchecks.io, UptimeRobot | Free monitoring accounts (17 §17.2 #17–18) | Free, no card | Deployment |
| Google Play Console | Not in v1: the APK is sideloaded (17 §17.8) | $25 one-time, card | Later |

Full credentials list with how-to: 17 §17.2.

Keep all keys out of Git (`.env` on server, `local.properties` / `secrets.properties` on Android).

---

## 1.4 Hosting checklist (ask provider / check cPanel)

| Requirement | Why | ✅ |
|---|---|---|
| PHP **8.2+** selectable per domain | Laravel requirement | ☐ |
| PHP extensions above enabled | Laravel + exports | ☐ |
| **SSH access** | `git pull`, `composer`, `php artisan` on server | ☐ |
| Create **subdomains** (`admin.`, `api.`) with custom document root | All point to `backend/public` | ☐ |
| **Cron jobs** (every 1–5 min) | Stop detection, daily summary, Laravel scheduler | ☐ |
| MySQL 8 / MariaDB 10.6+, create DB + user | Database | ☐ |
| Free SSL (AutoSSL / Let's Encrypt) or Cloudflare | HTTPS required by Android + Maps | ☐ |
| Disk space ≥ 10 GB, DB size quota ≥ 3 GB, inode quota ≥ 250k | Location rows, photos, selfies (17 §17.3) | ☐ |
| PHP upload limits as in **17 §17.3 limits table** (`upload_max_filesize` 2M, `post_max_size` 16M, `max_file_uploads` 20) | Photo / selfie uploads | ☐ |
| Outbound email (SMTP) | Critical alerts, password reset | ☐ |

SSH is required: GitHub Actions deploys over SSH (17 §17.6 *No SSH?*).

---

## 1.5 Done when

- [ ] `bcmath` and `intl` installed, verify commands pass
- [ ] Android Studio opens, SDK platform installed, real phone connects (`adb devices`)
- [ ] Optional accounts decided (Google Maps key needs a card; Firebase only for Crashlytics; Cloudflare optional)
- [ ] Hosting checklist all ticked
