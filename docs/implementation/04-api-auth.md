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
| Brute force | 5 login attempts / minute per phone + IP | Laravel rate limiter |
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
    'max_speed_kmh' => 150,      // drop GPS jumps faster than this
    'upload_every_min' => 3,
    'max_backlog_days' => 7,     // server drops points older than this (raise to 30 for remote areas)
    'stop_radius_m' => 75,
    'stop_min_minutes' => 5,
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

RateLimiter::for('login', fn (Request $request) =>
    Limit::perMinute(5)->by($request->input('phone').'|'.$request->ip())
);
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
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    public function login(Request $request)
    {
        $data = $request->validate([
            'phone' => ['required', 'string', 'max:15'],
            'password' => ['required', 'string'],
            'device_name' => ['required', 'string', 'max:100'],
            'fcm_token' => ['nullable', 'string', 'max:255'],
        ]);

        $employee = Employee::where('phone', $data['phone'])->first();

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

Route::domain(config('app.api_domain'))->group(function () {
    Route::get('/ping', fn () => ['ok' => true, 'time' => now()->toIso8601String()]);

    Route::post('/login', [AuthController::class, 'login'])->middleware('throttle:login');

    Route::middleware('auth:sanctum')->group(function () {
        Route::get('/me', [AuthController::class, 'me']);
        Route::post('/logout', [AuthController::class, 'logout']);
        Route::put('/fcm-token', [AuthController::class, 'fcmToken']);
    });
});
```

### Endpoint summary

| Method | Path | Auth | Body | Response |
|---|---|---|---|---|
| POST | `/login` | — | `phone`, `password`, `device_name`, `fcm_token?` | `200 {token, employee}` / `422` / `429` |
| GET | `/me` | Bearer | — | `200 {employee}` / `401` |
| POST | `/logout` | Bearer | — | `204` |
| PUT | `/fcm-token` | Bearer | `fcm_token` | `204` |

App must send header `Accept: application/json` on every request (also forced by 4.3).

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

curl -s $API/me -H "Authorization: Bearer $TOKEN" -H 'Accept: application/json'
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
- [ ] Login rate limit active (6th attempt in a minute → `429`)
- [ ] Tokens revoked on logout / new login / password change / deactivation
- [ ] `php artisan test --filter=ApiAuthTest` passes
- [ ] curl flow works
