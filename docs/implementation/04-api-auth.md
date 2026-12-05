# Step 4 — Employee API Authentication (Sanctum Tokens)

Employee logs into the Android app with phone + password, receives a Sanctum token, and sends it on every API request.

**Prerequisite:** Step 3 done (`employees` table, `Employee` model with `HasApiTokens`).

---

## 4.1 How it works

```
Android app                         api.example.com
───────────                         ───────────────
POST /login {phone, password,  ──►  check password + is_active
             device_name}           delete old tokens (one device per employee)
                               ◄──  {token: "1|abc...", employee: {...}, tracking settings}

save token (app-private storage)

GET /me                        ──►  auth:sanctum checks hashed token in
Authorization: Bearer 1|abc...      personal_access_tokens table
                               ◄──  profile + tracking settings
```

| Decision | Choice | Reason |
|---|---|---|
| Login identifier | Phone + password | Field staff remember phone numbers; admin creates accounts |
| Token lifetime | **No expiry** | Background tracking must not stop mid-day because a token expired |
| Revocation | Tokens deleted on logout, new login, password change, deactivation | Covers lost phones, ex-employees, shared accounts |
| One device per employee | New login deletes previous tokens | Stops one person logging in on two phones (proxy tracking) |
| Brute force | 5 login attempts / minute per phone + IP, and 20 / minute per IP | Laravel rate limiter (second limit stops phone-number spraying from one IP) |
| Phone format | Stored and matched as digits only, last 10 (`Employee::normalizePhone()`, Step 3) | `+91 98300 12345` and `9830012345` are the same login |
| Old app versions | `X-App-Version` header < `tracker.min_app_version` → `426` | Force sideloaded APK updates (no Play Store auto-update) |
| Privacy consent | App blocks tracking until `consent_version` = `privacy_version` | Employee accepts the notice in the app; notice also public at `/privacy` |
| Tracking settings | Sent from server in `/login` and `/me` | Tune GPS interval/filters without releasing a new app version |
| Error format | Always JSON on `api.` domain | App parses one format |

---

## 4.2 Tracking settings (server-controlled)

`config/tracker.php`:

```php
<?php

// Sent to the app on login and /me. Change here → app picks it up on next /me call.
return [
    'interval_moving_sec' => 10,
    'interval_still_sec' => 60,
    'min_distance_m' => 10,
    'max_accuracy_m' => 30,      // drop points less accurate than this
    'max_heartbeat_accuracy_m' => 100, // is_heartbeat points (still, often Wi-Fi/cell fix) keep the map "alive"
    'max_speed_kmh' => 150,      // drop GPS jumps faster than this
    'upload_every_min' => 3,
    'max_backlog_days' => 7,     // server drops points older than this (raise to 30 for remote areas)
    'stop_radius_m' => 75,
    'stop_min_minutes' => 5,

    // Not tracking tuning, but kept here (one config file). Nothing secret: whole file is sent to the app.
    'min_app_version' => (int) env('MIN_APP_VERSION', 0), // versionCode; 0 = off. Set to 1 at first release
    'apk_url' => env('APK_URL'),                          // where the app downloads the update
    'privacy_version' => env('PRIVACY_VERSION', '2026-12-05'),              // bump when /privacy text changes → app asks again
    'retention_days' => 90,                               // raw locations (Step 3 prune)
    'purge_after_months' => 12,                           // deactivated employee PII purge (Step 7)
];
```

---

## 4.3 JSON errors + rate limit

`bootstrap/app.php` — always render JSON on the API domain (validation 422, auth 401, 404, 500):

```php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->shouldRenderJsonWhen(
        fn ($request) => $request->getHost() === config('app.api_domain')
    );
})
```

`app/Providers/AppServiceProvider.php` — add to `boot()`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('login', fn (Request $request) => [
    Limit::perMinute(5)->by(\App\Models\Employee::normalizePhone($request->input('phone')).'|'.$request->ip()),
    Limit::perMinute(20)->by($request->ip()),
]);
```

### Middleware

`app/Http/Middleware/EnsureAppVersion.php` (alias `api.app-version`, on every API route):

```php
public function handle(Request $request, Closure $next)
{
    $min = (int) config('tracker.min_app_version');

    if ((int) $request->header('X-App-Version', 0) < $min) {
        return response()->json([
            'message' => 'Update required',
            'min_version' => $min,
            'apk_url' => config('tracker.apk_url'),
        ], 426);
    }

    return $next($request);
}
```

`app/Http/Middleware/EnsurePasswordChanged.php` (alias `api.password-changed`; column added in Step 7, `null` → passes until then):

```php
public function handle(Request $request, Closure $next)
{
    if ($request->user()?->must_change_password) {
        return response()->json([
            'message' => 'Password change required',
            'code' => 'password_change_required',
        ], 403);
    }

    return $next($request);
}
```

`bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'api.app-version' => \App\Http\Middleware\EnsureAppVersion::class,
        'api.password-changed' => \App\Http\Middleware\EnsurePasswordChanged::class,
    ]);
})
```

---

## 4.4 Revoke tokens automatically

Add to `app/Models/Employee.php`:

```php
protected static function booted(): void
{
    // Password changed or account disabled by admin → phone is logged out on next request.
    static::updated(function (Employee $employee) {
        if ($employee->wasChanged('password')
            || ($employee->wasChanged('is_active') && ! $employee->is_active)) {
            $employee->tokens()->delete();
        }
    });
}
```

---

## 4.5 Controller

`app/Http/Controllers/Api/AuthController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Employee;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Storage;
use Illuminate\Validation\Rule;
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    public function login(Request $request)
    {
        $data = $request->validate([
            'phone' => ['required', 'string', 'max:20'],   // raw input, normalized below
            'password' => ['required', 'string'],
            'device_name' => ['required', 'string', 'max:100'],
            'fcm_token' => ['nullable', 'string', 'max:255'],
        ]);

        $employee = Employee::where('phone', Employee::normalizePhone($data['phone']))->first();

        if (! $employee || ! Hash::check($data['password'], $employee->password)) {
            throw ValidationException::withMessages(['phone' => 'Invalid phone or password.']);
        }

        if (! $employee->is_active) {
            throw ValidationException::withMessages(['phone' => 'Account disabled. Contact admin.']);
        }

        $employee->tokens()->delete(); // one device per employee

        if (! empty($data['fcm_token'])) {
            $employee->update(['fcm_token' => $data['fcm_token']]);
        }

        return [
            'token' => $employee->createToken($data['device_name'])->plainTextToken,
            'employee' => $this->profile($employee),
        ];
    }

    public function me(Request $request)
    {
        return ['employee' => $this->profile($request->user())];
    }

    public function logout(Request $request)
    {
        $request->user()->currentAccessToken()->delete();

        return response()->noContent();
    }

    public function consent(Request $request)
    {
        $data = $request->validate([
            'version' => ['required', 'string', Rule::in([config('tracker.privacy_version')])],
        ]);
        $request->user()->update(['consent_version' => $data['version'], 'consented_at' => now()]);

        return response()->noContent();
    }

    public function fcmToken(Request $request)
    {
        $data = $request->validate(['fcm_token' => ['required', 'string', 'max:255']]);
        $request->user()->update($data);

        return response()->noContent();
    }

    private function profile(Employee $employee): array
    {
        return $employee->only(['id', 'name', 'phone', 'color', 'duty_start', 'duty_end']) + [
            'photo_url' => $employee->photo_path ? Storage::disk('public')->url($employee->photo_path) : null,
            'tracking' => config('tracker'),
            'consent_version' => $employee->consent_version,
            'privacy_version' => config('tracker.privacy_version'),
            'min_app_version' => (int) config('tracker.min_app_version'),
            'apk_url' => config('tracker.apk_url'),
        ];
    }
}
```

---

## 4.6 Routes

`routes/api.php`:

```php
<?php

use App\Http\Controllers\Api\AuthController;
use Illuminate\Support\Facades\Route;

Route::domain(config('app.api_domain'))->middleware('api.app-version')->group(function () {
    Route::get('/ping', fn () => ['ok' => true, 'time' => now()->toIso8601String()]);

    Route::post('/login', [AuthController::class, 'login'])->middleware('throttle:login');

    Route::middleware('auth:sanctum')->group(function () {
        // Allowed before the first password change (Step 7 adds PUT /password here)
        Route::get('/me', [AuthController::class, 'me']);
        Route::post('/logout', [AuthController::class, 'logout']);
        Route::post('/consent', [AuthController::class, 'consent']);

        // Everything else — later steps add their routes inside this group
        Route::middleware('api.password-changed')->group(function () {
            Route::put('/fcm-token', [AuthController::class, 'fcmToken']);
        });
    });
});
```

### Privacy notice page (website)

`routes/web.php` — inside the `web_domain` group (Step 2):

```php
Route::view('/privacy', 'privacy')->name('privacy');
```

`resources/views/privacy.blade.php`: plain HTML, no layout needed — what is collected (GPS location + battery during duty hours, check-in selfies, visit photos), why (attendance, distance, visit proof), who sees it (company staff with permission), retention (raw locations {{ config('tracker.retention_days') }} days; deactivated accounts purged after {{ config('tracker.purge_after_months') }} months), contact email, and `Version {{ config('tracker.privacy_version') }}`. Bump `privacy_version` whenever the text changes.

### Endpoint summary

| Method | Path | Auth | Body | Response |
|---|---|---|---|---|
| POST | `/login` | — | `phone`, `password`, `device_name`, `fcm_token?` | `200 {token, employee}` / `422` / `429` |
| GET | `/me` | Bearer | — | `200 {employee}` / `401` |
| POST | `/logout` | Bearer | — | `204` |
| POST | `/consent` | Bearer | `version` (= current `privacy_version`) | `204` / `422` |
| PUT | `/fcm-token` | Bearer | `fcm_token` | `204` / `403 password_change_required` |

`employee` (login and `/me`) includes `consent_version`, `privacy_version`, `min_app_version`, `apk_url` besides profile + `tracking`.

App must send headers `Accept: application/json` (also forced by 4.3) and `X-App-Version: <versionCode>` on every request. Any endpoint can return `426 {message, min_version, apk_url}` → app shows the blocking "Update required" screen with a download button.

### App behavior on `401`

Any `401` from any endpoint = token revoked (logged in elsewhere, password changed, disabled). App stops tracking service, clears stored token, shows login screen with message.

---

## 4.7 Test

`tests/Feature/ApiAuthTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Employee;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ApiAuthTest extends TestCase
{
    use RefreshDatabase;

    private function api(string $path): string
    {
        return 'http://'.config('app.api_domain').$path;
    }

    private function login(string $password = 'secret123')
    {
        return $this->postJson($this->api('/login'), [
            'phone' => '9000000001', 'password' => $password, 'device_name' => 'test',
        ]);
    }

    protected function setUp(): void
    {
        parent::setUp();
        Employee::create(['name' => 'A', 'phone' => '9000000001', 'password' => 'secret123']);
    }

    public function test_login_me_logout(): void
    {
        $token = $this->login()
            ->assertOk()
            ->assertJsonStructure(['token', 'employee' => ['id', 'name', 'color', 'tracking']])
            ->json('token');

        $this->withToken($token)->getJson($this->api('/me'))->assertOk();
        $this->withToken($token)->postJson($this->api('/logout'))->assertNoContent();

        $this->app['auth']->forgetGuards(); // tests reuse the resolved user between requests
        $this->withToken($token)->getJson($this->api('/me'))->assertUnauthorized();
    }

    public function test_wrong_password_rejected(): void
    {
        $this->login('wrong')->assertUnprocessable()->assertJsonValidationErrors('phone');
    }

    public function test_new_login_revokes_old_device(): void
    {
        $old = $this->login()->json('token');
        $this->login();

        $this->withToken($old)->getJson($this->api('/me'))->assertUnauthorized();
    }

    public function test_deactivation_revokes_token_and_blocks_login(): void
    {
        $token = $this->login()->json('token');
        Employee::first()->update(['is_active' => false]);

        $this->withToken($token)->getJson($this->api('/me'))->assertUnauthorized();
        $this->login()->assertUnprocessable();
    }

    public function test_login_normalizes_phone(): void
    {
        $this->postJson($this->api('/login'), [
            'phone' => '+91 90000-00001', 'password' => 'secret123', 'device_name' => 'test',
        ])->assertOk();

        $this->assertSame('9000000001', Employee::create(['name' => 'B', 'phone' => '+91 90000 00002', 'password' => 'x'])->phone);
    }

    public function test_login_ip_limit_across_phones(): void
    {
        for ($i = 0; $i < 20; $i++) {
            $this->postJson($this->api('/login'), ['phone' => '91000000'.sprintf('%02d', $i), 'password' => 'x', 'device_name' => 't']);
        }
        $this->postJson($this->api('/login'), ['phone' => '9200000000', 'password' => 'x', 'device_name' => 't'])->assertStatus(429);
    }

    public function test_old_app_version_gets_426(): void
    {
        config(['tracker.min_app_version' => 5, 'tracker.apk_url' => 'https://example.test/app.apk']);

        $this->getJson($this->api('/ping'), ['X-App-Version' => '4'])
            ->assertStatus(426)
            ->assertJson(['message' => 'Update required', 'min_version' => 5, 'apk_url' => 'https://example.test/app.apk']);
        $this->getJson($this->api('/ping'), ['X-App-Version' => '5'])->assertOk();
    }

    public function test_me_returns_versions_and_consent_is_stored(): void
    {
        $token = $this->login()->assertJsonPath('employee.consent_version', null)->json('token');

        $this->withToken($token)->postJson($this->api('/consent'), ['version' => 'old'])->assertUnprocessable();
        $this->withToken($token)->postJson($this->api('/consent'), ['version' => config('tracker.privacy_version')])->assertNoContent();

        $this->withToken($token)->getJson($this->api('/me'))
            ->assertJsonPath('employee.consent_version', config('tracker.privacy_version'))
            ->assertJsonPath('employee.privacy_version', config('tracker.privacy_version'))
            ->assertJsonStructure(['employee' => ['min_app_version', 'apk_url']]);
        $this->assertNotNull(Employee::first()->consented_at);
    }

    public function test_privacy_page(): void
    {
        $this->get('http://'.config('app.web_domain').'/privacy')->assertOk()->assertSee(config('tracker.privacy_version'));
    }

    public function test_api_routes_only_on_api_domain(): void
    {
        $this->postJson('http://'.config('app.web_domain').'/login')->assertNotFound();
    }
}
```

```bash
php artisan test --filter=ApiAuthTest
```

> Tests use in-memory SQLite (Laravel default `phpunit.xml`); `pdo_sqlite` is already installed.

---

## 4.8 Manual check with curl

```bash
API=http://api.tracker.test:8000

TOKEN=$(curl -s -X POST $API/login -H 'Accept: application/json' \
  -d phone=9000000000 -d password=password -d device_name=curl | php -r 'echo json_decode(stream_get_contents(STDIN))->token;')

curl -s $API/me -H "Authorization: Bearer $TOKEN" -H 'Accept: application/json' -H 'X-App-Version: 1'
curl -s -X POST $API/logout -H "Authorization: Bearer $TOKEN" -H 'Accept: application/json' -i | head -1   # 204
```

---

## 4.9 Notes for later steps

- **Android token storage:** app-private DataStore (Step: Android setup). Not in plain SharedPreferences exported to backups — set `android:allowBackup="false"`.
- **HTTPS only in production.** Android blocks plain HTTP by default; debug build allows HTTP to the LAN IP via `network_security_config` (Android setup step).
- **Admin "Force logout" button** in Filament Employees page = `$employee->tokens()->delete()` (Admin step).

---

## 4.10 Done when

- [ ] `config/tracker.php` created
- [ ] JSON errors on `api.` domain
- [ ] Login rate limit active (6th attempt in a minute → `429`; 21st from one IP → `429`)
- [ ] `api.app-version` (426) and `api.password-changed` (403) middleware registered; `/consent` + `/privacy` work
- [ ] Tokens revoked on logout / new login / password change / deactivation
- [ ] `php artisan test --filter=ApiAuthTest` passes
- [ ] curl flow works
