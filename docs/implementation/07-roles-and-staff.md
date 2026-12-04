# Step 7 — Staff, Roles and Field Employee Management

Web panel access control: one default Super Admin, who creates staff and roles (including custom roles). Staff with permission create field employees.

**Prerequisite:** Steps 2–6 (Filament panel, `users` and `employees` tables, Sanctum API).

---

## 7.1 Two kinds of accounts

| | **Staff** | **Field Employee** |
|---|---|---|
| Who | Super Admin, managers, HR, sales coordinator, website editor | Field / sales people |
| Where they log in | Web panel `admin.` (Filament) | Android app |
| Login | Email + password + 2FA | Phone + password |
| Tracked | No | Yes (duty hours) |
| Table / auth | `users` / web session | `employees` / Sanctum token |
| Roles & permissions | Yes (spatie/laravel-permission) | No |
| Created by | Super Admin (or staff with `create user` permission) | Anyone with `create employee` permission (Super Admin, Manager, HR by default) |

Kept separate on purpose: a field phone's token can never open the admin panel, and admin passwords never live on field phones.

---

## 7.2 Decisions

| Decision | Choice |
|---|---|
| Roles | **spatie/laravel-permission** + **Filament Shield** (role editor UI with permission checkboxes, generates policies) |
| Custom roles | Yes — Super Admin creates any role in the Roles page |
| Default roles | Seeded: `super_admin`, `manager`, `hr`, `sales_coordinator`, `website_editor` (editable afterwards) |
| Team scoping | **None** — anyone with a permission sees all employees. Add teams later only if needed. |
| First account | `php artisan tracker:create-admin` (interactive; no default password in code) |
| Lock-out protection | Nobody can change their own role, deactivate or delete themselves; only Super Admins can edit/delete Super Admins or assign the `super_admin` role → at least one Super Admin always remains |
| Temporary passwords | Staff and employees created/reset by someone else must change their password at first login |
| 2FA | Required for all staff (Filament built-in app authentication / TOTP) |
| Delete vs deactivate | Deactivate (`is_active = false`); history stays intact |
| Panel pages | **Staff**, **Roles**, **Field Employees** (no others in this step) |
| Skipped for now | Activity/audit log, teams, linking a staff account to an employee account |

---

## 7.3 Packages

```bash
composer require spatie/laravel-permission bezhansalleh/filament-shield
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
php artisan shield:setup
php artisan shield:install admin
```

> Filament Shield's command names and generated permission format differ slightly between major versions. Use the commands from the README of the version Composer installs. The seeder in 7.8 matches permission names in a version-independent way.

Shield config (`config/filament-shield.php`): keep `super_admin.enabled = true`, `super_admin.name = 'super_admin'`, `super_admin.define_via_gate = true` → Super Admin passes every permission check.

---

## 7.4 Migration

```bash
php artisan make:migration add_access_fields_to_users_and_employees
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $t) {
            $t->string('phone', 15)->nullable()->after('email');
            $t->boolean('is_active')->default(true)->after('password');
            $t->boolean('must_change_password')->default(true)->after('is_active');
            $t->dateTime('last_login_at')->nullable();
        });

        Schema::table('employees', function (Blueprint $t) {
            $t->string('employee_code', 30)->nullable()->unique()->after('id');
            $t->boolean('must_change_password')->default(true)->after('password');
        });
    }

    public function down(): void
    {
        Schema::table('users', fn (Blueprint $t) => $t->dropColumn(['phone', 'is_active', 'must_change_password', 'last_login_at']));
        Schema::table('employees', fn (Blueprint $t) => $t->dropColumn(['employee_code', 'must_change_password']));
    }
};
```

2FA columns: add the columns required by Filament's multi-factor authentication docs for the installed version (TOTP secret + recovery codes).

---

## 7.5 Staff model rules

`app/Models/User.php` (additions):

```php
use Filament\Models\Contracts\FilamentUser;
use Filament\Panel;
use Illuminate\Validation\ValidationException;
use Spatie\Permission\Traits\HasRoles;

class User extends Authenticatable implements FilamentUser
{
    use HasRoles;

    protected function casts(): array
    {
        return [
            'password' => 'hashed',
            'is_active' => 'boolean',
            'must_change_password' => 'boolean',
            'last_login_at' => 'datetime',
        ];
    }

    public function canAccessPanel(Panel $panel): bool
    {
        return $this->is_active;
    }

    protected static function booted(): void
    {
        static::updating(function (User $user) {
            // Password changed by the user themselves → clear the flag.
            // Admin reset sets must_change_password = true in the same save, so it stays true.
            if ($user->isDirty('password') && ! $user->isDirty('must_change_password')) {
                $user->must_change_password = false;
            }

            if ($user->isDirty('is_active') && ! $user->is_active && $user->is(auth()->user())) {
                throw ValidationException::withMessages(['is_active' => 'You cannot deactivate your own account.']);
            }
        });

        static::deleting(function (User $user) {
            if ($user->is(auth()->user())) {
                throw ValidationException::withMessages(['user' => 'You cannot delete your own account.']);
            }
        });
    }
}
```

Record last login — `app/Providers/AppServiceProvider.php` `boot()`:

```php
use Illuminate\Auth\Events\Login;
use Illuminate\Support\Facades\Event;

Event::listen(Login::class, function (Login $event) {
    if ($event->user instanceof \App\Models\User) {
        $event->user->forceFill(['last_login_at' => now()])->saveQuietly();
    }
});
```

### Protecting Super Admins — `app/Policies/UserPolicy.php`

Shield generates this policy. Add the guard at the top of `update`, `delete`, `deleteAny`-style methods that receive a target `$model`:

```php
public function update(User $user, User $model): bool
{
    if ($model->hasRole('super_admin') && ! $user->hasRole('super_admin')) {
        return false; // only Super Admins manage Super Admins
    }

    return /* generated permission check */;
}

public function delete(User $user, User $model): bool
{
    if ($model->hasRole('super_admin') && ! $user->hasRole('super_admin')) {
        return false;
    }

    return /* generated permission check */;
}
```

Super Admins bypass policies via the Shield gate; self-protection for them comes from the model hooks above and the disabled form fields below.

---

## 7.6 Force password change (staff)

`app/Http/Middleware/ForcePasswordChange.php`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class ForcePasswordChange
{
    public function handle(Request $request, Closure $next)
    {
        if ($request->user()?->must_change_password
            && ! $request->routeIs('filament.admin.auth.profile', 'filament.admin.auth.logout', 'livewire.*')) {
            return redirect()->route('filament.admin.auth.profile');
        }

        return $next($request);
    }
}
```

`AdminPanelProvider`:

```php
return $panel
    // ...
    ->profile()                                          // built-in profile page with password change
    ->authMiddleware([
        \Filament\Http\Middleware\Authenticate::class,
        \App\Http\Middleware\ForcePasswordChange::class,
    ])
    ->multiFactorAuthentication([
        \Filament\Auth\MultiFactor\App\AppAuthentication::make()->recoverable(),
    ], isRequired: true)                                 // API per Filament MFA docs for installed version
    ->plugins([
        \BezhanSalleh\FilamentShield\FilamentShieldPlugin::make(), // Roles page
    ]);
```

---

## 7.7 First Super Admin

`app/Console/Commands/CreateAdmin.php`:

```php
<?php

namespace App\Console\Commands;

use App\Models\User;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Validator;
use Spatie\Permission\Models\Role;

class CreateAdmin extends Command
{
    protected $signature = 'tracker:create-admin';

    protected $description = 'Create a Super Admin account';

    public function handle(): int
    {
        $data = [
            'name' => $this->ask('Name'),
            'email' => $this->ask('Email'),
            'password' => $this->secret('Password (min 12 characters)'),
        ];

        $validator = Validator::make($data, [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'unique:users,email'],
            'password' => ['required', 'string', 'min:12'],
        ]);

        if ($validator->fails()) {
            foreach ($validator->errors()->all() as $error) {
                $this->error($error);
            }

            return self::FAILURE;
        }

        $user = User::create($data + ['must_change_password' => false]);
        $user->assignRole(Role::findOrCreate('super_admin', 'web'));

        $this->info("Super Admin {$user->email} created. Set up 2FA at first login.");

        return self::SUCCESS;
    }
}
```

Run once after first deploy (and locally):

```bash
php artisan tracker:create-admin
```

Remove the `User::create(['name' => 'Admin', ...])` line from the Step 3 seeder — the admin comes from this command.

---

## 7.8 Default roles (seeder)

Generate permissions for all Filament resources first:

```bash
php artisan shield:generate --all
```

`database/seeders/RoleSeeder.php`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

class RoleSeeder extends Seeder
{
    /**
     * role => [resource => [actions]]
     * Matching ignores case and separators, so it works with any Shield naming format
     * ("view_any_sales::report", "ViewAny:SalesReport", ...).
     */
    private const MATRIX = [
        'manager' => [
            'employee' => ['view', 'create', 'update'],
            'customer' => ['view'],
            'enquiry' => ['view', 'update'],
            'attendance' => ['view'],
            'holiday' => ['view'],
            'visit' => ['view'],
            'alert' => ['view', 'update'],
            'dailysummary' => ['view'],
        ],
        'hr' => [
            'employee' => ['view', 'create', 'update'],
            'attendance' => ['view', 'create', 'update'],
            'holiday' => ['view', 'create', 'update', 'delete'],
            'dailysummary' => ['view'],
        ],
        'sales_coordinator' => [
            'employee' => ['view'],
            'customer' => ['view', 'create', 'update', 'delete'],
            'enquiry' => ['view', 'create', 'update', 'delete'],
            'visit' => ['view'],
            'product' => ['view'],
        ],
        'website_editor' => [
            'product' => ['view', 'create', 'update', 'delete'],
            'productcategory' => ['view', 'create', 'update', 'delete'],
            'enquiry' => ['view'],
        ],
    ];

    public function run(): void
    {
        Role::findOrCreate('super_admin', 'web');

        $permissions = Permission::where('guard_name', 'web')->get();

        foreach (self::MATRIX as $roleName => $resources) {
            $granted = $permissions->filter(function ($permission) use ($resources) {
                $name = strtolower(preg_replace('/[^a-z]/i', '', $permission->name));

                foreach ($resources as $resource => $actions) {
                    foreach ($actions as $action) {
                        if (str_starts_with($name, $action) && str_ends_with($name, $resource)) {
                            return true;
                        }
                    }
                }

                return false;
            });

            Role::findOrCreate($roleName, 'web')->syncPermissions($granted);
        }
    }
}
```

`view` also matches `view_any`; `delete` also matches `delete_any`. Permissions for pages added later (Live map, Reports, Settings) are generated by Shield when those pages exist; tick them per role in the Roles page or extend this matrix.

```bash
php artisan db:seed --class=RoleSeeder
```

### Default permission matrix

| Resource | Super Admin | Manager | HR | Sales Coord. | Website Editor |
|---|---|---|---|---|---|
| Staff (users) | all | — | — | — | — |
| Roles | all | — | — | — | — |
| Field employees | all | view, create, edit | view, create, edit | view | — |
| Customers | all | view | — | all | — |
| Enquiries | all | view, edit (assign) | — | all | view |
| Attendance | all | view | view, create, edit | — | — |
| Holidays (Step 11) | all | view | all | — | — |
| Visits (reports, deals, photos, store reviews) | all | view | — | view | — |
| Alerts | all | view, mark read | — | — | — |
| Daily summaries | all | view | view | — | — |
| Products / categories | all | — | — | view | all |

Super Admin can change any of these, or create new roles, in the **Roles** page.

---

## 7.9 Staff page (Filament `UserResource`)

```bash
php artisan make:filament-resource User --generate
```

Form:

```php
TextInput::make('name')->required()->maxLength(255),
TextInput::make('email')->email()->required()->unique(ignoreRecord: true),
TextInput::make('phone')->tel()->maxLength(15),
TextInput::make('password')
    ->password()->revealable()
    ->minLength(12)
    ->required(fn (string $operation) => $operation === 'create')
    ->dehydrated(fn (?string $state) => filled($state))
    ->helperText('Temporary password. The user must change it at first login.'),
Select::make('roles')
    ->relationship('roles', 'name', fn ($query) => auth()->user()->hasRole('super_admin')
        ? $query
        : $query->where('name', '!=', 'super_admin'))
    ->multiple()->preload()->required()
    ->disabled(fn (?User $record) => $record?->is(auth()->user())),   // can't change own role
Toggle::make('is_active')->default(true)
    ->disabled(fn (?User $record) => $record?->is(auth()->user())),   // can't deactivate self
```

Edit page — admin-set password forces a change (`EditUser`):

```php
protected function mutateFormDataBeforeSave(array $data): array
{
    if (filled($data['password'] ?? null)) {
        $data['must_change_password'] = true;
    }

    return $data;
}
```

Table columns: name, email, roles (badges), is_active (icon), last_login_at (since). Delete action hidden for own row (`->hidden(fn (User $record) => $record->is(auth()->user()))`). Prefer deactivating over deleting.

---

## 7.10 Field Employees page (Filament `EmployeeResource`)

```bash
php artisan make:filament-resource Employee --generate
```

Identity colours on the model (design/02-foundations §4.2):

```php
// app/Models/Employee.php
public const COLORS = ['#2563EB', '#DB2777', '#0E7490', '#4338CA', '#A21CAF', '#78350F'];
```

Form fields:

| Field | Rule |
|---|---|
| Name | required |
| Phone | required, unique, 10–15 digits — app login |
| Employee code | optional, unique |
| Email | optional |
| Password | required on create (min 8), hidden on edit (use **Reset password** action) |
| Duty start / end | time pickers, default 09:00 / 19:00 |
| Photo | image upload, resized to 256 px, stored on `public` disk |
| Colour | select from `Employee::COLORS` (swatches); default assigned on create |
| Active | toggle |

`CreateEmployee` page:

```php
protected function mutateFormDataBeforeCreate(array $data): array
{
    $data['color'] ??= Employee::COLORS[Employee::count() % count(Employee::COLORS)];
    $data['must_change_password'] = true;

    return $data;
}
```

Table actions:

```php
Action::make('resetPassword')
    ->icon('heroicon-o-key')
    ->schema([TextInput::make('password')->password()->revealable()->required()->minLength(8)])
    ->action(fn (Employee $record, array $data) => $record->update([
        'password' => $data['password'],
        'must_change_password' => true,       // employee changes it in the app
    ]))                                       // password change → tokens revoked (Step 4 hook) → app logs out
    ->visible(fn () => auth()->user()->can('update', Employee::class)),

Action::make('forceLogout')
    ->requiresConfirmation()
    ->action(fn (Employee $record) => $record->tokens()->delete()),
```

No delete action for employees — deactivate instead (keeps tracking history).

---

## 7.11 Employee first-login password change (API)

Login response (Step 4 `AuthController::profile()`) adds the flag:

```php
'must_change_password' => $employee->must_change_password,
```

New endpoint in `AuthController`:

```php
public function changePassword(Request $request)
{
    $data = $request->validate([
        'current_password' => ['required', 'current_password:sanctum'],
        'password' => ['required', 'string', 'min:8', 'confirmed'],
    ]);

    $employee = $request->user();
    $deviceName = $employee->currentAccessToken()->name;

    // Password change revokes all tokens (Step 4 hook) → issue a fresh one for this device.
    $employee->update(['password' => $data['password'], 'must_change_password' => false]);

    return ['token' => $employee->createToken($deviceName)->plainTextToken];
}
```

Route (inside `auth:sanctum` group):

```php
Route::put('/password', [AuthController::class, 'changePassword']);
```

App behaviour: if `must_change_password` is true after login → show Change Password screen before anything else (tracking does not start); on success replace the stored token.

---

## 7.12 Tests

`tests/Feature/StaffAccessTest.php`:

```php
<?php

namespace Tests\Feature;

use App\Models\Employee;
use App\Models\User;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;
use Spatie\Permission\Models\Role;
use Tests\TestCase;

class StaffAccessTest extends TestCase
{
    use RefreshDatabase;

    private function staff(string $role, array $attrs = []): User
    {
        $user = User::create($attrs + [
            'name' => $role, 'email' => $role.'@test.local', 'password' => 'password-123456',
        ]);
        $user->assignRole(Role::findOrCreate($role, 'web'));

        return $user;
    }

    public function test_inactive_staff_cannot_access_panel(): void
    {
        $user = $this->staff('manager', ['is_active' => false]);

        $this->assertFalse($user->canAccessPanel(Filament::getPanel('admin')));
    }

    public function test_non_super_admin_cannot_edit_or_delete_super_admin(): void
    {
        $admin = $this->staff('super_admin');
        $manager = $this->staff('manager');

        $this->assertFalse($manager->can('update', $admin));
        $this->assertFalse($manager->can('delete', $admin));
    }

    public function test_admin_reset_keeps_flag_and_self_change_clears_it(): void
    {
        $user = $this->staff('hr', ['must_change_password' => false]);

        $user->update(['password' => 'temporary-pass-1', 'must_change_password' => true]);
        $this->assertTrue($user->fresh()->must_change_password);

        $user->update(['password' => 'my-own-password-1']);
        $this->assertFalse($user->fresh()->must_change_password);
    }

    public function test_employee_changes_password_and_gets_new_token(): void
    {
        $employee = Employee::create([
            'name' => 'A', 'phone' => '9000000001', 'password' => 'temp1234', 'must_change_password' => true,
        ]);
        $token = $employee->createToken('phone')->plainTextToken;

        $newToken = $this->withToken($token)
            ->putJson('http://'.config('app.api_domain').'/password', [
                'current_password' => 'temp1234',
                'password' => 'newpass99',
                'password_confirmation' => 'newpass99',
            ])
            ->assertOk()
            ->json('token');

        $this->assertNotSame($token, $newToken);
        $this->assertFalse($employee->fresh()->must_change_password);

        $this->app['auth']->forgetGuards();
        $this->withToken($token)->getJson('http://'.config('app.api_domain').'/me')->assertUnauthorized();
    }
}
```

```bash
php artisan test --filter=StaffAccessTest
```

---

## 7.13 Manual check

1. `php artisan tracker:create-admin` → log in at `admin.tracker.test:8000` → 2FA setup prompt.
2. **Roles** page: 5 roles listed; create a test role with one permission.
3. **Staff** page: create a Manager with a temporary password → log in as them in a private window → forced to Profile to change password → after change, panel opens; Staff and Roles pages not visible.
4. As Manager: **Field Employees** → create employee → app/curl login returns `must_change_password: true`.
5. As Manager, open a Super Admin's URL directly (`/users/1/edit`) → 403.
6. As Super Admin: own row has no delete button; role and active fields disabled.

---

## 7.14 Done when

- [ ] Packages installed, Shield panel plugin active (Roles page)
- [ ] Migration run; User model rules + policy guards added
- [ ] `tracker:create-admin` works; seeder admin removed
- [ ] `RoleSeeder` creates 5 roles with matrix permissions
- [ ] Staff and Field Employees pages with reset-password / force-logout actions
- [ ] Forced password change works for staff (web) and employees (API)
- [ ] 2FA required for staff
- [ ] `StaffAccessTest` passes
