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
| **Google Cloud** | Project, billing enabled, **Maps SDK for Android** key (restricted to app package + SHA-1), **Maps JavaScript API** key (restricted to `admin.` domain), vector **Map ID** | Free within caps | Tracking map / admin map |
| **Firebase** | Project linked to the same Google Cloud project, Android app → `google-services.json`, service account JSON for server push | Free | Push notifications |
| **Cloudflare** | Add domain (DNS + free SSL/CDN), **Turnstile** site + secret keys | Free | Website forms |
| Google Play Console | Developer account | $25 one-time | Only at release (skip if APK is private) |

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
| Disk space ≥ 10 GB | Location rows, photos, selfies | ☐ |
| `upload_max_filesize` ≥ 10 MB | Photo / selfie uploads | ☐ |
| Outbound email (SMTP) | Enquiry notifications | ☐ |

If SSH is not available: build locally (`composer install --no-dev`, `npm run build`) and upload via FTP/Git deploy in cPanel.

---

## 1.5 Done when

- [ ] `bcmath` and `intl` installed, verify commands pass
- [ ] Android Studio opens, SDK platform installed, real phone connects (`adb devices`)
- [ ] Google Cloud project, Firebase project, Cloudflare account created
- [ ] Hosting checklist all ticked
