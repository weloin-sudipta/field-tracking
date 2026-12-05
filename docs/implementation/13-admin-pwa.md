# Step 13 — Admin Panel as an Installable App (PWA)

Make the Filament admin panel at `admin.example.com` installable on managers' phones and desktops: home-screen icon, opens full screen without the browser bar, purple status bar, and a friendly "You're offline" page instead of the browser's error. This closes design question U1: **admin = web PWA only, no native manager app.**

**Prerequisites:** Step 2 (Filament panel on the admin subdomain), Step 7 (staff login + 2FA). HTTPS in production (Step 1.4).

---

## 13.1 Decisions

| Topic | Choice | Why |
|---|---|---|
| Manager app | **PWA only**, no native manager app | One codebase (Filament); features ship without app updates; no second Play Store listing |
| How | Plain static files in `public/` + one Filament render hook | No PWA package needed: a manifest, a small service worker and a few `<head>` tags |
| File names | `admin.webmanifest`, `admin-sw.js`, `pwa/*` | `public/` is shared by all three domains; the `admin` prefix leaves room for a website PWA later |
| Offline | Show `offline.html` when a page can't load. **No caching of admin pages or data** | Admin pages hold employee locations and personal data; a cached copy would survive logout and could show stale positions as if live |
| Livewire / map / API requests | Not touched by the service worker | Always live from the network |
| Theme colour | `#7C3AED` (design `primary`) | Matches the brand (design 02-foundations) |
| Web push (phone pop-ups) | **Not in this step** (13.8) | Bell + optional email from Step 12 first; add push if managers ask |

---

## 13.2 Icons

Put the company logo as a square SVG at `resources/pwa/icon.svg`, then generate the PNGs (ImageMagick: `sudo apt install imagemagick`):

```bash
cd backend
mkdir -p public/pwa
SRC=resources/pwa/icon.svg

# Normal icons (transparent background)
convert -background none -density 512 $SRC -resize 192x192 public/pwa/icon-192.png
convert -background none -density 512 $SRC -resize 512x512 public/pwa/icon-512.png

# Maskable (Android crops it to a circle/squircle) + Apple (iOS shows transparency as black):
# logo in the middle ~70 %, solid background. Use white instead of purple if the logo is purple.
convert -background '#7C3AED' -density 512 $SRC -resize 360x360 -gravity center -extent 512x512 public/pwa/icon-maskable-512.png
convert -background '#7C3AED' -density 512 $SRC -resize 126x126 -gravity center -extent 180x180 public/pwa/apple-touch-icon.png
```

Check the maskable icon at <https://maskable.app> (logo must stay inside the circle).

---

## 13.3 Manifest

`public/admin.webmanifest`:

```json
{
  "id": "/",
  "name": "Tracker Admin",
  "short_name": "Tracker",
  "description": "Field employee tracking — live map, attendance, visits, alerts",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "theme_color": "#7C3AED",
  "background_color": "#FFFFFF",
  "icons": [
    { "src": "/pwa/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "/pwa/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "/pwa/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

`start_url` and `scope` are `/` because the panel lives at the root of the admin subdomain (Step 2.6, `->path('')`). Not logged in → Filament redirects to `/login`, still inside the app window.

No `orientation`: tables and the map are easier to use in landscape too.

---

## 13.4 Service worker + offline page

`public/admin-sw.js`:

```js
// Bump the version whenever offline.html changes, so phones fetch the new copy.
const CACHE = 'admin-v1';

self.addEventListener('install', (e) => {
  e.waitUntil(caches.open(CACHE).then((c) => c.add('/offline.html')));
  self.skipWaiting();
});

self.addEventListener('activate', (e) => {
  e.waitUntil(
    caches.keys()
      .then((keys) => Promise.all(keys.filter((k) => k !== CACHE).map((k) => caches.delete(k))))
      .then(() => self.clients.claim())
  );
});

// Page loads only. Everything else (Livewire, assets, map tiles) goes to the network as normal.
// Nothing from the admin panel is ever cached.
self.addEventListener('fetch', (e) => {
  if (e.request.mode !== 'navigate') return;
  e.respondWith(fetch(e.request).catch(() => caches.match('/offline.html')));
});
```

`public/offline.html` (self-contained, no external files — it must work with no network):

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#7C3AED">
  <title>Offline · Tracker Admin</title>
  <style>
    :root { color-scheme: light dark; }
    body { margin: 0; min-height: 100vh; display: grid; place-items: center; padding: 16px; box-sizing: border-box;
           font: 16px/1.5 system-ui, sans-serif; background: #FFFFFF; color: #1F2937; text-align: center; }
    @media (prefers-color-scheme: dark) { body { background: #0F1115; color: #E5E7EB; } }
    h1 { font-size: 20px; margin: 0 0 8px; }
    p { margin: 0 0 24px; opacity: .8; }
    button { font: inherit; padding: 10px 24px; border: 0; border-radius: 999px; background: #7C3AED; color: #FFFFFF; cursor: pointer; }
  </style>
</head>
<body>
  <main>
    <h1>You're offline</h1>
    <p>Tracker needs the internet to show live data.<br>Check your connection and try again.</p>
    <button onclick="location.reload()">Try again</button>
  </main>
  <script>addEventListener('online', () => location.reload());</script>
</body>
</html>
```

---

## 13.5 Head tags (Filament render hook)

`resources/views/filament/pwa-head.blade.php`:

```blade
<link rel="manifest" href="/admin.webmanifest">
<meta name="theme-color" content="#7C3AED">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Tracker">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<link rel="apple-touch-icon" href="/pwa/apple-touch-icon.png">
<script>
    if ('serviceWorker' in navigator) navigator.serviceWorker.register('/admin-sw.js');
</script>
```

`app/Providers/Filament/AdminPanelProvider.php` — add to the panel chain:

```php
use Filament\View\PanelsRenderHook;

return $panel
    // ...existing (Step 2.6, Step 7)
    ->renderHook(PanelsRenderHook::HEAD_END, fn () => view('filament.pwa-head'));
```

`HEAD_END` is on every panel page, including login and 2FA, so the app is installable from the login screen. Same name in Filament v3 and v4.

---

## 13.6 HTTPS and local testing

Service workers and installing only work on **HTTPS** (or `localhost`). `http://admin.tracker.test:8000` is neither, so locally:

| Where | How |
|---|---|
| Desktop Chrome | `chrome://flags/#unsafely-treat-insecure-origin-as-secure` → add `http://admin.tracker.test:8000` → Relaunch |
| Phone Chrome (same Wi-Fi) | Serve with `php artisan serve --host=0.0.0.0` (Step 2.7), set `ADMIN_DOMAIN` to the PC's LAN IP, then add `http://192.168.1.10:8000` to the same flag on the phone |
| Production | Real HTTPS (AutoSSL / Cloudflare, Step 1.4). Nothing else needed |

Check in Chrome DevTools → **Application**:
- **Manifest**: name, icons and "Installability" show no errors.
- **Service workers**: `admin-sw.js` activated, scope `/`.
- **Cache storage**: only `admin-v1` with `/offline.html` in it — nothing else.

---

## 13.7 Install guide for managers

Send this to staff once the panel is live:

| Phone | Steps |
|---|---|
| Android (Chrome) | Open `admin.example.com` → log in → ⋮ menu → **Install app** (or the "Install" banner) |
| iPhone (Safari, iOS 16.4+) | Open `admin.example.com` → Share button → **Add to Home Screen** |
| Desktop (Chrome / Edge) | Install icon at the right of the address bar |

Tips for staff:
- Tick **Remember me** at login so the app opens straight to the dashboard. Keep a screen lock on the phone, since the app shows employee locations.
- Logging out works as normal; nothing from the panel stays on the phone.

---

## 13.8 Not covered (later)

| Item | When |
|---|---|
| Web push (phone pop-ups for critical alerts) | If managers miss bell/email alerts. Needs VAPID keys, a push subscription table and `laravel-notification-channels/webpush`; iPhone only gets push when the app is installed (iOS 16.4+) |
| Offline viewing of data | Not planned: privacy and stale-location risk (13.1) |
| App shortcuts (long-press icon → Live map, Alerts) | Add `shortcuts` to the manifest if managers ask |
| Play Store listing for the admin (TWA) | Not needed; install from the browser |

---

## 13.9 Tests

`tests/Feature/AdminPwaTest.php`:

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;

class AdminPwaTest extends TestCase
{
    public function test_admin_login_page_links_manifest_and_service_worker(): void
    {
        $this->get('http://'.config('app.admin_domain').'/login')
            ->assertOk()
            ->assertSee('<link rel="manifest" href="/admin.webmanifest">', false)
            ->assertSee("register('/admin-sw.js')", false);
    }

    public function test_manifest_is_valid_and_icons_exist(): void
    {
        $m = json_decode(file_get_contents(public_path('admin.webmanifest')), true, flags: JSON_THROW_ON_ERROR);

        $this->assertSame('standalone', $m['display']);
        $this->assertSame('/', $m['start_url']);
        $this->assertContains('512x512', array_column($m['icons'], 'sizes'));
        $this->assertContains('maskable', array_column($m['icons'], 'purpose'));

        foreach ($m['icons'] as $icon) {
            $this->assertFileExists(public_path(ltrim($icon['src'], '/')));
        }
        $this->assertFileExists(public_path('pwa/apple-touch-icon.png'));
        $this->assertFileExists(public_path('offline.html'));
    }
}
```

### Real phone

| Test | Expected |
|---|---|
| Android Chrome → Install app | Purple-icon "Tracker" on home screen; opens without address bar, purple status bar |
| Open the installed app, not logged in | Filament login (with 2FA), inside the app window |
| Logged in, airplane mode, open another page | "You're offline" page; turning network back on reloads by itself |
| Log out, airplane mode, reopen the app | Offline page only, no admin data shown |
| DevTools → Cache storage | Only `/offline.html` cached |
| iPhone Safari → Add to Home Screen | Icon with solid background (not black); opens full screen |
| Change `offline.html`, bump `CACHE` to `admin-v2`, deploy | After next open, new offline page; old cache deleted |

---

## 13.10 Done when

- [ ] Icons generated in `public/pwa/` (192, 512, maskable 512, apple-touch 180)
- [ ] `public/admin.webmanifest`, `public/admin-sw.js`, `public/offline.html`
- [ ] Render hook adds the head tags on every admin page, including login
- [ ] DevTools shows the manifest installable, service worker active, only `offline.html` cached
- [ ] Installed and tested on an Android phone and (if staff use them) an iPhone
- [ ] `AdminPwaTest` and earlier tests pass
- [ ] Install guide (13.7) sent to staff
