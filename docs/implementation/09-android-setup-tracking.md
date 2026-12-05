# Step 9 — Android App Setup + Tracking Service

Create the Kotlin / Jetpack Compose employee app: login, forced password change, permission onboarding, duty start/end, background GPS tracking with on-phone filtering, offline queue, and batch upload to Step 5.

**Prerequisites:** Steps 4–5 running locally (`/login`, `/me`, `/password`, `/locations/batch`). A real Android phone (Step 1).

**Out of scope here:** attendance selfie (check-in will later replace the plain "Start duty" button), visit report screens (Step 10), maps.

---

## 9.1 Architecture

```
┌──────────────────────── Android app ────────────────────────┐
│ MainActivity (Compose)                                       │
│   Login → Change password → Permissions → Home (duty, sync)  │
│                                                              │
│ AppContainer (manual DI, one instance in App)                │
│   Session (DataStore) · TimeKeeper · Room DB · Retrofit API  │
│   activity: StateFlow<String>                                │
│                                                              │
│ TrackingService (foreground, type=location)                  │
│   FusedLocationProvider ─► PointFilter ─► Room `points`      │
│   ActivityReceiver (still/walking/vehicle) ─► interval       │
│   every upload_every_min ─► UploadWorker.enqueue()           │
│   duty end ─► stop + notify                                  │
│                                                              │
│ UploadWorker (WorkManager, needs network)                    │
│   oldest 500 points ─► POST /locations/batch ─► delete       │
│   + periodic 15-min safety net                               │
│ BootReceiver ─► "Tap to resume tracking" notification        │
└──────────────────────────────────────────────────────────────┘
```

| Decision | Choice | Why |
|---|---|---|
| Language / UI | Kotlin, Jetpack Compose, Material 3 | Native, matches design system |
| DI | **Manual** `AppContainer` | 6 singletons; Hilt adds build time and concepts for nothing here |
| Navigation | State switch in `MainActivity` (4 screens) | Navigation library arrives with Step 10 screens if needed |
| Network | Retrofit + OkHttp + kotlinx.serialization | Standard, small |
| Local DB | Room | Offline queue (points now, visits in Step 10) |
| Settings / token | DataStore (Preferences) | App-private; `allowBackup=false` |
| Tracking start | **Employee taps "Start duty"** (app in foreground) | Android 12+ blocks starting location services from background; a user tap is always allowed |
| Background location | **Not requested** (`ACCESS_BACKGROUND_LOCATION` dropped) | A location foreground service started from a tap keeps location access when the app goes to background. After reboot / OS kill / app update the app posts "Tap to resume tracking" instead of auto-starting |
| Distribution | Sideloaded APK (no Play for v1); forced update via HTTP 426 | See 9.5 (`X-App-Version`) and 9.15 |
| Upload timing | Service enqueues a one-time upload every `upload_every_min` (3); periodic 15-min worker only re-enqueues that same unique work | WorkManager periodic minimum is 15 min — too slow for the live map; one unique work name = never two uploads at once |
| Upload trigger needs network | WorkManager `NetworkType.CONNECTED` + linear 60 s backoff | Offline queue handled by the OS |
| Duty end | Service stops itself at `duty_end`, notifies "Still working? Tap to continue" | Tracks only during duty hours (privacy, Play policy) |

---

## 9.2 Project

Android Studio → **New Project → Empty Activity (Compose)**:

| Field | Value |
|---|---|
| Name | Tracker |
| Package | `com.tracker.field` |
| Location | `~/Projects/tracker/android` |
| Language | Kotlin |
| Minimum SDK | **26** (Android 8.0) |
| Build config | Kotlin DSL + version catalog |

### `gradle/libs.versions.toml`

> Versions below are known-good minimums. After syncing, accept Android Studio's "newer version available" suggestions for each line and set `compileSdk`/`targetSdk` to the API level Google Play currently requires.

```toml
[versions]
agp = "8.7.3"
kotlin = "2.1.0"
ksp = "2.1.0-1.0.29"
coreKtx = "1.15.0"
activityCompose = "1.9.3"
lifecycle = "2.8.7"
composeBom = "2024.12.01"
playServicesLocation = "21.3.0"
room = "2.6.1"
work = "2.10.0"
datastore = "1.1.1"
retrofit = "2.11.0"
okhttp = "4.12.0"
serialization = "1.7.3"
junit = "4.13.2"
androidxTestExt = "1.2.1"
androidxTestRunner = "1.6.2"

[libraries]
androidx-core-ktx = { module = "androidx.core:core-ktx", version.ref = "coreKtx" }
androidx-activity-compose = { module = "androidx.activity:activity-compose", version.ref = "activityCompose" }
androidx-lifecycle-runtime-compose = { module = "androidx.lifecycle:lifecycle-runtime-compose", version.ref = "lifecycle" }
androidx-compose-bom = { module = "androidx.compose:compose-bom", version.ref = "composeBom" }
androidx-compose-material3 = { module = "androidx.compose.material3:material3" }
androidx-compose-ui-tooling-preview = { module = "androidx.compose.ui:ui-tooling-preview" }
androidx-compose-ui-tooling = { module = "androidx.compose.ui:ui-tooling" }
play-services-location = { module = "com.google.android.gms:play-services-location", version.ref = "playServicesLocation" }
room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }
work-runtime = { module = "androidx.work:work-runtime-ktx", version.ref = "work" }
datastore-preferences = { module = "androidx.datastore:datastore-preferences", version.ref = "datastore" }
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-serialization = { module = "com.squareup.retrofit2:converter-kotlinx-serialization", version.ref = "retrofit" }
okhttp = { module = "com.squareup.okhttp3:okhttp", version.ref = "okhttp" }
serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "serialization" }
junit = { module = "junit:junit", version.ref = "junit" }
mockwebserver = { module = "com.squareup.okhttp3:mockwebserver", version.ref = "okhttp" }
androidx-test-ext-junit = { module = "androidx.test.ext:junit", version.ref = "androidxTestExt" }
androidx-test-runner = { module = "androidx.test:runner", version.ref = "androidxTestRunner" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

### `app/build.gradle.kts`

```kotlin
import java.util.Properties

plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)
    alias(libs.plugins.ksp)
}

val localProps = Properties().apply {
    rootProject.file("local.properties").takeIf { it.exists() }?.inputStream()?.use { load(it) }
}

android {
    namespace = "com.tracker.field"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.tracker.field"
        minSdk = 26
        targetSdk = 36
        versionCode = 1          // sent as X-App-Version; bump on every APK you hand out (forced update, 9.5)
        versionName = "1.0.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        debug {
            // PC's LAN IP + port from Step 2.7, e.g. api.url=http://192.168.1.10:8000/
            buildConfigField("String", "API_URL", "\"${localProps.getProperty("api.url", "http://10.0.2.2:8000/")}\"")
            buildConfigField("String", "WEB_URL", "\"${localProps.getProperty("web.url", "http://10.0.2.2:8000/")}\"")
        }
        release {
            buildConfigField("String", "API_URL", "\"https://api.example.com/\"")
            buildConfigField("String", "WEB_URL", "\"https://example.com/\"") // privacy page link (9.14)
            isMinifyEnabled = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}

// Room writes the schema JSON here on every build; commit app/schemas/ (needed to write and test migrations)
ksp { arg("room.schemaLocation", "$projectDir/schemas") }

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.lifecycle.runtime.compose)
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.compose.material3)
    implementation(libs.androidx.compose.ui.tooling.preview)
    debugImplementation(libs.androidx.compose.ui.tooling)

    implementation(libs.play.services.location)
    implementation(libs.room.runtime)
    implementation(libs.room.ktx)
    ksp(libs.room.compiler)
    implementation(libs.work.runtime)
    implementation(libs.datastore.preferences)
    implementation(libs.retrofit)
    implementation(libs.retrofit.serialization)
    implementation(libs.okhttp)
    implementation(libs.serialization.json)

    testImplementation(libs.junit)
    testImplementation(libs.mockwebserver)
    androidTestImplementation(libs.androidx.test.ext.junit)
    androidTestImplementation(libs.androidx.test.runner)
}
```

`local.properties` (not committed):

```properties
api.url=http://192.168.1.10:8000/
web.url=http://192.168.1.10:8000/
```

Server side for phone testing (Step 2.7): `php artisan serve --host=0.0.0.0 --port=8000` and `API_DOMAIN=192.168.1.10` in `.env`.

### Package layout

```
com.tracker.field
├── App.kt                    Application + AppContainer
├── MainActivity.kt           screen switch
├── data/
│   ├── Api.kt                Retrofit interface + DTOs
│   ├── Session.kt            token, profile, duty, tracking config (DataStore)
│   ├── TimeKeeper.kt         trusted time from server Date header
│   └── Db.kt                 Room: points table
├── tracking/
│   ├── PointFilter.kt        pure filtering logic (unit-tested)
│   ├── TrackingService.kt    foreground location service
│   ├── ActivityReceiver.kt   activity recognition transitions
│   ├── UploadWorker.kt       batch upload
│   └── BootReceiver.kt       "tap to resume" after reboot / app update
└── ui/
    ├── theme/                Tokens.kt from design/07-rules-tokens §3.2 (+ TrackerTheme)
    ├── UpdateRequiredScreen.kt
    ├── LoginScreen.kt
    ├── ChangePasswordScreen.kt
    ├── ConsentScreen.kt
    ├── PermissionsScreen.kt
    └── HomeScreen.kt
```

Copy fonts (Manrope 600/700, Inter 400/500/600) into `res/font` and `Tokens.kt` from the design docs (change its package to `com.tracker.field.ui.theme`).

---

## 9.3 Manifest

`app/src/main/AndroidManifest.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <!-- No ACCESS_BACKGROUND_LOCATION: the foreground service is always started from a user tap (9.1) -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
    <!-- Activity recognition on Android 8–9 -->
    <uses-permission android:name="com.google.android.gms.permission.ACTIVITY_RECOGNITION" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <!-- One-tap "allow running in background" dialog (9.14). Fine for a sideloaded APK; Play restricts it -->
    <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />

    <application
        android:name=".App"
        android:allowBackup="false"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:networkSecurityConfig="@xml/network_security_config"
        android:enableOnBackInvokedCallback="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTask">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".tracking.TrackingService"
            android:exported="false"
            android:foregroundServiceType="location"
            android:stopWithTask="false" />

        <receiver android:name=".tracking.ActivityReceiver" android:exported="false" />

        <receiver android:name=".tracking.BootReceiver" android:exported="false">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <!-- Only delivered to directBootAware receivers; we are not (Session lives in
                     credential-encrypted storage), so BOOT_COMPLETED after unlock does the work -->
                <action android:name="android.intent.action.LOCKED_BOOT_COMPLETED" />
                <action android:name="android.intent.action.QUICKBOOT_POWERON" /> <!-- some OEMs -->
                <action android:name="android.intent.action.MY_PACKAGE_REPLACED" /> <!-- new APK installed -->
            </intent-filter>
        </receiver>
    </application>
</manifest>
```

### Network security

`app/src/main/res/xml/network_security_config.xml` — release: HTTPS only:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

`app/src/debug/res/xml/network_security_config.xml` — debug build only: allow HTTP to the dev PC:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true" />
</network-security-config>
```

`app/src/main/res/xml/data_extraction_rules.xml` — nothing leaves the phone via backup/transfer:

```xml
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
    <cloud-backup><exclude domain="root" /><exclude domain="database" /><exclude domain="sharedpref" /><exclude domain="file" /></cloud-backup>
    <device-transfer><exclude domain="root" /><exclude domain="database" /><exclude domain="sharedpref" /><exclude domain="file" /></device-transfer>
</data-extraction-rules>
```

---

## 9.4 App + container

`App.kt`:

```kotlin
package com.tracker.field

import android.app.Application
import android.app.NotificationChannel
import android.app.NotificationManager
import android.content.Context
import androidx.core.content.edit
import androidx.room.Room
import com.tracker.field.data.AppDb
import com.tracker.field.data.Profile
import com.tracker.field.data.Session
import com.tracker.field.data.TimeKeeper
import com.tracker.field.data.createApi
import com.tracker.field.tracking.UploadWorker
import kotlinx.coroutines.flow.MutableStateFlow

class AppContainer(context: Context) {
    val session = Session(context)
    val timeKeeper = TimeKeeper(context)
    val db = Room.databaseBuilder(context, AppDb::class.java, "tracker.db").build()

    // Set by the HTTP interceptor (9.5); MainActivity shows a blocking screen (9.15)
    val updateApkUrl = MutableStateFlow<String?>(null)   // non-null after 426 / min_app_version
    val mustChangePassword = MutableStateFlow(false)     // 403 password_change_required
    val api = createApi(session, timeKeeper, updateApkUrl, mustChangePassword)

    // Last activity survives process death (OS restart, app update) so the interval is right from the first fix
    private val activityPrefs = context.getSharedPreferences("activity", Context.MODE_PRIVATE)
    val activity = MutableStateFlow(activityPrefs.getString("last", null) ?: "unknown") // still | walking | vehicle | unknown
    fun setActivity(value: String) {
        activity.value = value
        activityPrefs.edit { putString("last", value) }
    }

    /** Every `employee` from `/login` and `/me`: profile + tracking config, consent versions, forced update. */
    suspend fun applyProfile(p: Profile) {
        session.saveProfile(p)
        session.saveConsent(agreed = p.consentVersion, current = p.privacyVersion)
        if (BuildConfig.VERSION_CODE < p.minAppVersion) updateApkUrl.value = p.apkUrl.orEmpty()
    }
}

class App : Application() {
    lateinit var container: AppContainer
        private set

    override fun onCreate() {
        super.onCreate()
        container = AppContainer(this)

        getSystemService(NotificationManager::class.java).createNotificationChannels(
            listOf(
                NotificationChannel(CHANNEL_TRACKING, "Location tracking", NotificationManager.IMPORTANCE_LOW)
                    .apply { description = "Shown while you are on duty" },
                NotificationChannel(CHANNEL_DUTY, "Duty reminders", NotificationManager.IMPORTANCE_DEFAULT),
            )
        )

        UploadWorker.schedulePeriodic(this)
    }

    companion object {
        const val CHANNEL_TRACKING = "tracking"
        const val CHANNEL_DUTY = "duty"
    }
}

val Context.container: AppContainer get() = (applicationContext as App).container
```

---

## 9.5 API + DTOs

`data/Api.kt`:

```kotlin
package com.tracker.field.data

import com.tracker.field.BuildConfig
import kotlinx.serialization.ExperimentalSerializationApi
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.Json
import kotlinx.serialization.json.JsonNamingStrategy
import kotlinx.serialization.json.JsonObject
import kotlinx.coroutines.flow.MutableStateFlow
import okhttp3.Interceptor
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import retrofit2.Response
import retrofit2.Retrofit
import retrofit2.converter.kotlinx.serialization.asConverterFactory
import retrofit2.http.Body
import retrofit2.http.GET
import retrofit2.http.POST
import retrofit2.http.PUT
import java.util.concurrent.TimeUnit

@OptIn(ExperimentalSerializationApi::class)
val AppJson = Json {
    ignoreUnknownKeys = true
    explicitNulls = false
    namingStrategy = JsonNamingStrategy.SnakeCase // intervalMovingSec <-> interval_moving_sec
}

@Serializable
data class TrackingConfig(
    val intervalMovingSec: Int = 10,
    val intervalStillSec: Int = 60,
    val minDistanceM: Int = 10,
    val maxAccuracyM: Int = 30,
    val maxSpeedKmh: Int = 150,
    val uploadEveryMin: Int = 3,
    val stopRadiusM: Int = 75,
    val stopMinMinutes: Int = 5,
    val maxBacklogDays: Int = 7,
)

@Serializable
data class Profile(
    val id: Long,
    val name: String,
    val phone: String,
    val color: String,
    val dutyStart: String,   // "09:00:00" local time
    val dutyEnd: String,
    val photoUrl: String? = null,
    val mustChangePassword: Boolean = false,
    val tracking: TrackingConfig = TrackingConfig(),
    val visitOptions: JsonObject? = null,   // Step 8, used in Step 10
    val minAppVersion: Int = 0,             // forced update (9.15)
    val apkUrl: String? = null,
    val consentVersion: String? = null,     // privacy version this employee agreed to (null = never)
    val privacyVersion: String? = null,     // current privacy notice version, e.g. "2026-12-05"
)

@Serializable data class LoginRequest(val phone: String, val password: String, val deviceName: String)
@Serializable data class LoginResponse(val token: String, val employee: Profile)
@Serializable data class MeResponse(val employee: Profile)
@Serializable data class ConsentRequest(val version: String)
@Serializable data class ChangePasswordRequest(val currentPassword: String, val password: String, val passwordConfirmation: String)
@Serializable data class TokenResponse(val token: String)
/** Error bodies the app acts on: 426 {message, min_version, apk_url}, 403 {message, code}. */
@Serializable data class ErrorBody(val message: String = "", val code: String? = null, val minVersion: Int? = null, val apkUrl: String? = null)

@Serializable
data class PointDto(
    val lat: Double, val lng: Double, val accuracy: Float,
    val speed: Float?, val bearing: Float?, val activity: String,
    val battery: Int?, val isMock: Boolean, val recordedAt: Long,
    val isHeartbeat: Boolean,          // stationary keep-alive (9.9): server excludes it from distance
)

@Serializable data class LocationBatch(val points: List<PointDto>)
@Serializable data class BatchResponse(val received: Int, val stored: Int, val serverTime: Long, val tracking: TrackingConfig)

interface Api {
    @POST("login") suspend fun login(@Body body: LoginRequest): Response<LoginResponse>
    @GET("me") suspend fun me(): Response<MeResponse>
    @POST("logout") suspend fun logout(): Response<Unit>
    @PUT("password") suspend fun changePassword(@Body body: ChangePasswordRequest): Response<TokenResponse>
    @POST("consent") suspend fun consent(@Body body: ConsentRequest): Response<Unit>
    @POST("locations/batch") suspend fun uploadLocations(@Body body: LocationBatch): Response<BatchResponse>
}

/** Auth + app version on every call. Reads server time, 426 (update required) and 403 password_change_required. */
fun apiInterceptor(
    token: () -> String?,
    onServerTime: (Long) -> Unit,
    updateApkUrl: MutableStateFlow<String?>,
    mustChangePassword: MutableStateFlow<Boolean>,
) = Interceptor { chain ->
    val request = chain.request().newBuilder()
        .header("Accept", "application/json")
        .header("X-App-Version", BuildConfig.VERSION_CODE.toString())
        .apply { token()?.let { header("Authorization", "Bearer $it") } }
        .build()
    chain.proceed(request).also { response ->
        response.headers.getDate("Date")?.let { onServerTime(it.time) }
        if (response.code == 426 || response.code == 403) {
            val err = runCatching { AppJson.decodeFromString(ErrorBody.serializer(), response.peekBody(65_536).string()) }.getOrNull()
            when {
                response.code == 426 -> updateApkUrl.value = err?.apkUrl.orEmpty()
                err?.code == "password_change_required" -> mustChangePassword.value = true
            }
        }
    }
}

fun createApi(
    session: Session,
    timeKeeper: TimeKeeper,
    updateApkUrl: MutableStateFlow<String?>,
    mustChangePassword: MutableStateFlow<Boolean>,
): Api {
    val client = OkHttpClient.Builder()
        .addInterceptor(apiInterceptor({ session.token }, timeKeeper::onServerTime, updateApkUrl, mustChangePassword))
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .build()

    return Retrofit.Builder()
        .baseUrl(BuildConfig.API_URL)
        .client(client)
        .addConverterFactory(AppJson.asConverterFactory("application/json".toMediaType()))
        .build()
        .create(Api::class.java)
}
```

All calls return `Response<T>` so HTTP errors (401, 422) are values, not exceptions. Network failures throw `IOException`.

| Response (any call) | App |
|---|---|
| 426 `{message, min_version, apk_url}` | `updateApkUrl` set → blocking "Update required" screen (9.15). Also when `employee.min_app_version` (login / `/me`) > `VERSION_CODE` |
| 403 `code: "password_change_required"` | `mustChangePassword` set → change-password screen. Other 403s: just an error |
| Workers on 426 / 403 | Stop without retry, keep queued data; it uploads once the employee updates / changes the password |

---

## 9.6 Session (DataStore)

`data/Session.kt`:

```kotlin
package com.tracker.field.data

import android.content.Context
import androidx.datastore.preferences.core.booleanPreferencesKey
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.longPreferencesKey
import androidx.datastore.preferences.core.stringPreferencesKey
import androidx.datastore.preferences.preferencesDataStore
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.runBlocking
import java.time.LocalTime

private val Context.store by preferencesDataStore("session")

/** Consent gate (pure, unit-tested): unknown current version (no `/me` yet) counts as "not agreed". */
fun hasConsent(agreed: String?, current: String?) = current != null && agreed == current

class Session(private val context: Context) {
    private object K {
        val TOKEN = stringPreferencesKey("token")
        val EMPLOYEE = longPreferencesKey("employee_id")
        val PROFILE = stringPreferencesKey("profile")
        val ON_DUTY = booleanPreferencesKey("on_duty")
        val CONSENT = stringPreferencesKey("consent_version")   // agreed version (from /me or POST /consent)
        val PRIVACY = stringPreferencesKey("privacy_version")   // current version (from /me)
    }

    // Cached for synchronous readers (OkHttp interceptor, receivers, location callback)
    @Volatile var token: String? = null
        private set
    @Volatile var employeeId: Long? = null
        private set
    @Volatile var onDuty: Boolean = false
        private set
    @Volatile var consentOk: Boolean = false
        private set

    init {
        // ponytail: one small blocking read at app start; move to async init if startup profiling complains
        runBlocking {
            val p = context.store.data.first()
            token = p[K.TOKEN]; employeeId = p[K.EMPLOYEE]; onDuty = p[K.ON_DUTY] ?: false
            consentOk = hasConsent(p[K.CONSENT], p[K.PRIVACY])
        }
    }

    val profile: Flow<Profile?> = context.store.data.map { p ->
        p[K.PROFILE]?.let { AppJson.decodeFromString(Profile.serializer(), it) }
    }
    val tracking: Flow<TrackingConfig> = profile.map { it?.tracking ?: TrackingConfig() }
    val loggedIn: Flow<Boolean> = context.store.data.map { it[K.TOKEN] != null }
    val onDutyFlow: Flow<Boolean> = context.store.data.map { it[K.ON_DUTY] ?: false }
    val consentOkFlow: Flow<Boolean> = context.store.data.map { hasConsent(it[K.CONSENT], it[K.PRIVACY]) }

    suspend fun privacyVersion(): String? = context.store.data.first()[K.PRIVACY]

    suspend fun saveConsent(agreed: String?, current: String?) {
        consentOk = hasConsent(agreed, current)
        context.store.edit { p ->
            if (agreed != null) p[K.CONSENT] = agreed else p.remove(K.CONSENT)
            if (current != null) p[K.PRIVACY] = current else p.remove(K.PRIVACY)
        }
    }

    suspend fun signIn(token: String, profile: Profile) {
        this.token = token; employeeId = profile.id
        context.store.edit {
            it[K.TOKEN] = token
            it[K.EMPLOYEE] = profile.id
            it[K.PROFILE] = AppJson.encodeToString(Profile.serializer(), profile)
        }
    }

    suspend fun saveToken(token: String) {
        this.token = token
        context.store.edit { it[K.TOKEN] = token }
    }

    suspend fun saveProfile(profile: Profile) =
        context.store.edit { it[K.PROFILE] = AppJson.encodeToString(Profile.serializer(), profile) }

    suspend fun saveTracking(config: TrackingConfig) {
        val current = profile.first() ?: return
        if (current.tracking != config) saveProfile(current.copy(tracking = config))
    }

    suspend fun setOnDuty(value: Boolean) {
        onDuty = value
        context.store.edit { it[K.ON_DUTY] = value }
    }

    /** Token revoked (401) or logout: drop the token, keep employee id + pending data (Step 8.9a #11). */
    suspend fun clearToken() {
        token = null; onDuty = false
        context.store.edit { it.remove(K.TOKEN); it[K.ON_DUTY] = false }
    }

    suspend fun isAfterDutyEnd(now: LocalTime = LocalTime.now()): Boolean {
        val end = profile.first()?.dutyEnd ?: return false
        return now.isAfter(LocalTime.parse(end))
    }
}
```

`LocalTime.now()` uses the phone's timezone — correct for duty hours entered in local time.

---

## 9.7 Trusted time

`data/TimeKeeper.kt` — server time from every response's `Date` header + the uptime clock (which the user cannot change). Used by Step 10 for visit times and `clock_suspect` (Step 8.9a #7):

```kotlin
package com.tracker.field.data

import android.content.Context
import android.os.SystemClock
import android.provider.Settings
import androidx.core.content.edit
import kotlin.math.abs

class TimeKeeper(private val context: Context) {
    private val prefs = context.getSharedPreferences("time", Context.MODE_PRIVATE)

    private fun bootCount() = Settings.Global.getInt(context.contentResolver, Settings.Global.BOOT_COUNT, -1)

    fun onServerTime(serverMs: Long) = prefs.edit {
        putLong("server", serverMs)
        putLong("elapsed", SystemClock.elapsedRealtime())
        putInt("boot", bootCount())
    }

    /**
     * Server-anchored wall time of an `elapsedRealtime` timestamp (e.g. `Location.elapsedRealtimeNanos / 1e6`),
     * or null if no server contact since the last reboot.
     */
    fun trustedAt(elapsedMs: Long): Long? {
        if (prefs.getInt("boot", -2) != bootCount()) return null
        return anchored(prefs.getLong("server", 0), prefs.getLong("elapsed", 0), elapsedMs)
    }

    /** Server-anchored now, or null if no server contact since the last reboot. */
    fun trustedNow(): Long? = trustedAt(SystemClock.elapsedRealtime())

    /** Phone clock differs > 2 min from server-anchored time, or no anchor since reboot. */
    fun clockSuspect(): Boolean =
        trustedNow()?.let { abs(System.currentTimeMillis() - it) > 2 * 60_000 } ?: true

    /** Best available "now": server-anchored if possible, else the phone clock. */
    fun now(): Long = trustedNow() ?: System.currentTimeMillis()
}

/** Pure (unit-tested): both elapsed values are on the uptime clock, so phone clock changes don't matter. */
internal fun anchored(serverMs: Long, anchorElapsedMs: Long, elapsedMs: Long) = serverMs + (elapsedMs - anchorElapsedMs)
```

Location points need this too. Fused `Location.time` is the **phone's wall clock** at fix time, not GPS satellite time, so it moves when the user changes the clock. Points use `Location.elapsedRealtimeNanos` (uptime clock, same as the anchor) → `trustedAt()`; `Location.time` only when there is no anchor since boot (9.11).

`app/src/test/java/com/tracker/field/data/TimeKeeperTest.kt`:

```kotlin
package com.tracker.field.data

import org.junit.Assert.assertEquals
import org.junit.Test

class TimeKeeperTest {
    @Test fun fixTimeComesFromTheServerAnchorNotThePhoneClock() {
        val server = 1_765_000_000_000L          // server Date at anchor
        val anchorElapsed = 50_000L              // uptime when that response arrived
        assertEquals(server - 5_000, anchored(server, anchorElapsed, elapsedMs = 45_000))   // fix 5 s before
        assertEquals(server + 60_000, anchored(server, anchorElapsed, elapsedMs = 110_000)) // fix 1 min after
    }
}
```

---

## 9.8 Room (offline point queue)

`data/Db.kt`:

```kotlin
package com.tracker.field.data

import androidx.room.Dao
import androidx.room.Database
import androidx.room.Entity
import androidx.room.Index
import androidx.room.Insert
import androidx.room.PrimaryKey
import androidx.room.Query
import androidx.room.RoomDatabase
import kotlinx.coroutines.flow.Flow

@Entity(tableName = "points", indices = [Index("employeeId", "recordedAt")])
data class LocationPoint(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val employeeId: Long,          // only uploaded while this employee is logged in (8.9a #12)
    val lat: Double,
    val lng: Double,
    val accuracy: Float,
    val speed: Float?,
    val bearing: Float?,
    val activity: String,
    val battery: Int?,
    val isMock: Boolean,
    val recordedAt: Long,          // fix time, epoch ms: server-anchored from elapsedRealtimeNanos (9.7)
    val isHeartbeat: Boolean = false, // stationary keep-alive, not a move (9.9)
) {
    fun toDto() = PointDto(lat, lng, accuracy, speed, bearing, activity, battery, isMock, recordedAt, isHeartbeat)
}

@Dao
interface PointDao {
    @Insert suspend fun insertAll(points: List<LocationPoint>)

    @Query("SELECT * FROM points WHERE employeeId = :employeeId ORDER BY recordedAt LIMIT :limit")
    suspend fun oldest(employeeId: Long, limit: Int): List<LocationPoint>

    @Query("DELETE FROM points WHERE id IN (:ids)")
    suspend fun delete(ids: List<Long>)

    /** Server refuses points older than max_backlog_days (Step 5) → don't keep them forever. */
    @Query("DELETE FROM points WHERE recordedAt < :before")
    suspend fun deleteOlderThan(before: Long)

    /** Other employees' points wait for their login (8.9a #12); keep only the newest [keep]. */
    @Query("""DELETE FROM points WHERE employeeId != :employeeId AND id NOT IN
              (SELECT id FROM points WHERE employeeId != :employeeId ORDER BY recordedAt DESC LIMIT :keep)""")
    suspend fun capOthers(employeeId: Long, keep: Int)

    @Query("SELECT COUNT(*) FROM points WHERE employeeId = :employeeId")
    fun pendingCount(employeeId: Long): Flow<Int>

    @Query("SELECT COUNT(*) FROM points")
    suspend fun pendingTotal(): Int
}

@Database(entities = [LocationPoint::class], version = 1, exportSchema = true) // schema JSON → app/schemas (9.2)
abstract class AppDb : RoomDatabase() {
    abstract fun points(): PointDao
}
```

Points are deleted only after the server accepts them (or rejects them as malformed — Step 5 contract), or by the queue trim at the start of each upload (9.12).

**Stored-JSON rule** (Profile in DataStore here; drafts and caches in Step 10): every field added later to a class that is stored as JSON gets a default value, so rows written by an older app version still decode. Decoding a stored row is wrapped (`orNull` / `runCatching`); a row that still fails is marked for the employee (Step 10: `needs_fix`), never allowed to crash or stall the worker.

`app/src/androidTest/java/com/tracker/field/data/PointQueueTest.kt` (device/emulator: `./gradlew connectedDebugAndroidTest`):

```kotlin
package com.tracker.field.data

import androidx.room.Room
import androidx.test.core.app.ApplicationProvider
import androidx.test.ext.junit.runners.AndroidJUnit4
import kotlinx.coroutines.runBlocking
import org.junit.After
import org.junit.Assert.assertEquals
import org.junit.Test
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class PointQueueTest {
    private val db = Room.inMemoryDatabaseBuilder(ApplicationProvider.getApplicationContext(), AppDb::class.java).build()
    private fun p(employee: Long, at: Long) = LocationPoint(
        employeeId = employee, lat = 0.0, lng = 0.0, accuracy = 5f, speed = null, bearing = null,
        activity = "still", battery = null, isMock = false, recordedAt = at,
    )

    @After fun close() = db.close()

    @Test fun trimDropsOldPointsAndCapsOtherEmployees() = runBlocking {
        val dao = db.points()
        dao.insertAll(listOf(p(1, 100), p(1, 5_000)) + (1..5L).map { p(2, 1_000 + it) })

        dao.deleteOlderThan(1_000)
        dao.capOthers(employeeId = 1, keep = 3)

        assertEquals(listOf(5_000L), dao.oldest(1, 10).map { it.recordedAt })
        assertEquals(listOf(1_003L, 1_004L, 1_005L), dao.oldest(2, 10).map { it.recordedAt })
    }
}
```

---

## 9.9 Point filter (pure Kotlin)

Same rules as Step 2 of the plan, plus a **heartbeat** so a stationary employee still sends a point every 2 minutes (otherwise the admin map would show them as delayed/offline — design/03-map §3.2). Heartbeats are stored with `isHeartbeat = true` and don't move the anchor, so GPS jitter while standing still never adds distance.

A move counts only if `d > max(minDistanceM, prevAccuracy + accuracy)`: two fixes whose accuracy circles overlap may be the same spot. Time gaps use `Location.elapsedRealtimeNanos` (monotonic), not `Location.time` (phone clock, 9.7).

`tracking/PointFilter.kt`:

```kotlin
package com.tracker.field.tracking

import com.tracker.field.data.TrackingConfig
import kotlin.math.asin
import kotlin.math.cos
import kotlin.math.pow
import kotlin.math.sin
import kotlin.math.sqrt

/**
 * Decides which GPS fixes are stored. No Android dependencies → plain JUnit tests.
 * Server re-checks accuracy and does full jump filtering per day (Steps 5–6); this only keeps junk off the phone.
 */
enum class Verdict { DROP, MOVE, HEARTBEAT }

class PointFilter(@Volatile var config: TrackingConfig) {
    private var lastLat = 0.0       // anchor = last accepted move
    private var lastLng = 0.0
    private var lastAcc = 0f
    private var lastMoveMs = 0L
    private var lastSavedMs = 0L    // last stored point (move or heartbeat)
    private var hasLast = false
    private var rejectStreak = 0

    /** [elapsedMs] = `Location.elapsedRealtimeNanos / 1_000_000`: monotonic, immune to phone clock changes. */
    fun accept(lat: Double, lng: Double, accuracy: Float, elapsedMs: Long): Verdict {
        if (!hasLast) return if (accuracy > config.maxAccuracyM) Verdict.DROP else move(lat, lng, accuracy, elapsedMs)
        if (elapsedMs <= lastSavedMs) return Verdict.DROP

        if (accuracy <= config.maxAccuracyM) {
            val d = distanceM(lastLat, lastLng, lat, lng)
            val dtSec = (elapsedMs - lastMoveMs) / 1000.0
            if (d / dtSec * 3.6 > config.maxSpeedKmh) {
                // 3 jumps in a row: the anchor was the bad one → re-anchor here
                return if (++rejectStreak >= 3) move(lat, lng, accuracy, elapsedMs) else Verdict.DROP
            }
            if (d > maxOf(config.minDistanceM.toFloat(), lastAcc + accuracy)) return move(lat, lng, accuracy, elapsedMs)
        }

        // Barely moved: one keep-alive point every HEARTBEAT_SEC. Looser accuracy is fine (no distance from it),
        // and needed: when still, the service uses balanced power (Wi-Fi / cell fixes, 9.11).
        if (elapsedMs - lastSavedMs >= HEARTBEAT_SEC * 1000L && accuracy <= maxOf(config.maxAccuracyM, HEARTBEAT_MAX_ACCURACY_M)) {
            lastSavedMs = elapsedMs
            return Verdict.HEARTBEAT
        }
        return Verdict.DROP
    }

    /** For the no-activity-recognition fallback (9.11): time since the last real move. */
    fun msSinceMove(elapsedMs: Long): Long = if (hasLast) elapsedMs - lastMoveMs else 0L

    private fun move(lat: Double, lng: Double, accuracy: Float, elapsedMs: Long): Verdict {
        lastLat = lat; lastLng = lng; lastAcc = accuracy
        lastMoveMs = elapsedMs; lastSavedMs = elapsedMs; hasLast = true; rejectStreak = 0
        return Verdict.MOVE
    }

    companion object {
        const val HEARTBEAT_SEC = 120
        const val HEARTBEAT_MAX_ACCURACY_M = 100

        fun distanceM(lat1: Double, lng1: Double, lat2: Double, lng2: Double): Double {
            val dLat = Math.toRadians(lat2 - lat1)
            val dLng = Math.toRadians(lng2 - lng1)
            val h = sin(dLat / 2).pow(2) +
                cos(Math.toRadians(lat1)) * cos(Math.toRadians(lat2)) * sin(dLng / 2).pow(2)
            return 2 * 6_371_000 * asin(sqrt(h))
        }
    }
}
```

`app/src/test/java/com/tracker/field/tracking/PointFilterTest.kt`:

```kotlin
package com.tracker.field.tracking

import com.tracker.field.data.TrackingConfig
import com.tracker.field.tracking.Verdict.DROP
import com.tracker.field.tracking.Verdict.HEARTBEAT
import com.tracker.field.tracking.Verdict.MOVE
import org.junit.Assert.assertEquals
import org.junit.Test

class PointFilterTest {
    private val lat = 22.57
    private fun east(m: Double) = 88.36 + m / (111_195 * Math.cos(Math.toRadians(lat))) // 111,195 m/° = Earth radius used in distanceM
    private fun filter() = PointFilter(TrackingConfig())

    @Test fun dropsInaccurateFix() {
        assertEquals(DROP, filter().accept(lat, 88.36, accuracy = 80f, elapsedMs = 0))
    }

    @Test fun dropsJumpThenRecoversAfterThreeInARow() {
        val f = filter()
        assertEquals(MOVE, f.accept(lat, east(0.0), 5f, 0))
        assertEquals(DROP, f.accept(lat, east(5_000.0), 5f, 10_000))   // 1,800 km/h
        assertEquals(DROP, f.accept(lat, east(5_030.0), 5f, 20_000))
        assertEquals(MOVE, f.accept(lat, east(5_060.0), 5f, 30_000))   // 3rd in a row → re-anchor
        assertEquals(MOVE, f.accept(lat, east(5_100.0), 5f, 40_000))   // normal again
    }

    @Test fun dropsTinyMovesButKeepsHeartbeat() {
        val f = filter()
        assertEquals(MOVE, f.accept(lat, east(0.0), 5f, 0))
        assertEquals(DROP, f.accept(lat, east(3.0), 5f, 60_000))       // 3 m, 1 min
        assertEquals(HEARTBEAT, f.accept(lat, east(3.0), 60f, 121_000)) // 2 min keep-alive; looser accuracy OK
        assertEquals(DROP, f.accept(lat, east(8.0), 5f, 130_000))      // heartbeat did not move the anchor
        assertEquals(125_000L, f.msSinceMove(125_000))
    }

    @Test fun moveMustBeatBothAccuracyCircles() {
        val f = filter()
        assertEquals(MOVE, f.accept(lat, east(0.0), 25f, 0))
        assertEquals(DROP, f.accept(lat, east(30.0), 25f, 10_000))     // 30 m < 25 + 25
        assertEquals(MOVE, f.accept(lat, east(60.0), 25f, 20_000))
    }

    @Test fun keepsNormalDriving() {
        val f = filter()
        assertEquals(MOVE, f.accept(lat, east(0.0), 5f, 0))
        assertEquals(MOVE, f.accept(lat, east(100.0), 5f, 10_000))     // 36 km/h
    }

    @Test fun distanceIsAccurate() {
        assertEquals(1000.0, PointFilter.distanceM(lat, east(0.0), lat, east(1000.0)), 1.0)
    }
}
```

```bash
cd ~/Projects/tracker/android && ./gradlew testDebugUnitTest
```

---

## 9.10 Activity recognition

`tracking/ActivityReceiver.kt`:

```kotlin
package com.tracker.field.tracking

import android.Manifest
import android.app.PendingIntent
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.os.Build
import androidx.core.content.ContextCompat
import com.google.android.gms.location.ActivityRecognition
import com.google.android.gms.location.ActivityTransition
import com.google.android.gms.location.ActivityTransitionRequest
import com.google.android.gms.location.ActivityTransitionResult
import com.google.android.gms.location.DetectedActivity
import com.tracker.field.container

class ActivityReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val event = ActivityTransitionResult.extractResult(intent)?.transitionEvents
            ?.lastOrNull { it.transitionType == ActivityTransition.ACTIVITY_TRANSITION_ENTER } ?: return

        context.container.setActivity( // persisted: survives process death (9.4)
            when (event.activityType) {
                DetectedActivity.STILL -> "still"
                DetectedActivity.WALKING, DetectedActivity.RUNNING -> "walking"
                DetectedActivity.IN_VEHICLE, DetectedActivity.ON_BICYCLE -> "vehicle"
                else -> "unknown"
            }
        )
    }

    companion object {
        private val TYPES = listOf(
            DetectedActivity.STILL, DetectedActivity.WALKING, DetectedActivity.RUNNING,
            DetectedActivity.IN_VEHICLE, DetectedActivity.ON_BICYCLE,
        )

        private fun pendingIntent(context: Context) = PendingIntent.getBroadcast(
            context, 0, Intent(context, ActivityReceiver::class.java),
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE, // system adds the result extras
        )

        fun hasPermission(context: Context) = Build.VERSION.SDK_INT < 29 ||
            ContextCompat.checkSelfPermission(context, Manifest.permission.ACTIVITY_RECOGNITION) == PackageManager.PERMISSION_GRANTED

        @Suppress("MissingPermission")
        fun register(context: Context) {
            if (!hasPermission(context)) return // tracking falls back to "no move for 3 min → still" (9.11)
            val transitions = TYPES.map {
                ActivityTransition.Builder()
                    .setActivityType(it)
                    .setActivityTransition(ActivityTransition.ACTIVITY_TRANSITION_ENTER)
                    .build()
            }
            ActivityRecognition.getClient(context)
                .requestActivityTransitionUpdates(ActivityTransitionRequest(transitions), pendingIntent(context))
        }

        @Suppress("MissingPermission")
        fun unregister(context: Context) {
            if (hasPermission(context)) {
                ActivityRecognition.getClient(context).removeActivityTransitionUpdates(pendingIntent(context))
            }
        }
    }
}
```

---

## 9.11 Tracking service

`tracking/TrackingService.kt`:

```kotlin
package com.tracker.field.tracking

import android.Manifest
import android.annotation.SuppressLint
import android.app.Notification
import android.app.PendingIntent
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.content.pm.ServiceInfo
import android.location.Location
import android.os.BatteryManager
import android.os.Build
import android.os.Looper
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.core.app.ServiceCompat
import androidx.core.content.ContextCompat
import com.google.android.gms.location.LocationCallback
import com.google.android.gms.location.LocationRequest
import com.google.android.gms.location.LocationResult
import com.google.android.gms.location.LocationServices
import com.google.android.gms.location.Priority
import com.tracker.field.App
import com.tracker.field.MainActivity
import com.tracker.field.R
import com.tracker.field.container
import com.tracker.field.data.LocationPoint
import com.tracker.field.data.TrackingConfig
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.drop
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch

class TrackingService : Service() {
    private val c by lazy { container }
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
    private val fused by lazy { LocationServices.getFusedLocationProviderClient(this) }
    private var filter: PointFilter? = null
    private var config = TrackingConfig()
    private var still = false
    private var useActivity = false   // ACTIVITY_RECOGNITION granted

    override fun onBind(intent: Intent?) = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val s = c.session
        val onDuty = s.employeeId != null && s.token != null && s.onDuty && s.consentOk

        // Android 14+ throws if a location FGS starts without the permission → check first, never crash-loop.
        if (!hasLocationPermission(this)) return stopAndAskResume(onDuty)
        try {
            // Must call startForeground() promptly on every start, even if we stop right after.
            ServiceCompat.startForeground(this, NOTIFICATION_ID, notification(), FOREGROUND_TYPE)
        } catch (e: Exception) { // SecurityException / ForegroundServiceStartNotAllowedException: started from background
            return stopAndAskResume(onDuty)
        }

        // intent == null: the OS restarted us after killing the process (START_STICKY). Started from the
        // background without ACCESS_BACKGROUND_LOCATION we get no location → ask the employee to tap instead.
        if (!onDuty || intent == null) return stopAndAskResume(onDuty && intent == null)

        if (filter == null) start()
        return START_STICKY // only so an OS kill ends in the "tap to resume" notification above
    }

    private fun stopAndAskResume(ask: Boolean): Int {
        if (ask) BootReceiver.notifyResume(this)
        stopSelf()
        return START_NOT_STICKY
    }

    private fun start() = scope.launch {
        config = c.session.tracking.first()
        filter = PointFilter(config)
        useActivity = ActivityReceiver.hasPermission(this@TrackingService)
        requestUpdates()
        ActivityReceiver.register(this@TrackingService)

        // Still ↔ moving → change GPS interval (no permission → fallback in the location callback)
        if (useActivity) launch {
            c.activity.collect { setStill(it == "still") }
        }

        // Server changed tracking settings (from /me or upload response)
        launch {
            c.session.tracking.drop(1).collect {
                config = it; filter?.config = it; requestUpdates()
            }
        }

        // Uploads + duty end, checked every minute
        launch {
            var minutes = 0
            while (isActive) {
                delay(60_000)
                minutes++
                if (minutes % config.uploadEveryMin.coerceAtLeast(1) == 0) UploadWorker.enqueue(this@TrackingService)
                if (c.session.isAfterDutyEnd()) {
                    c.session.setOnDuty(false)
                    notifyDutyEnded()
                    stopSelf()
                }
            }
        }
    }

    private fun setStill(value: Boolean) {
        if (value != still) { still = value; requestUpdates() }
    }

    @SuppressLint("MissingPermission")
    private fun requestUpdates() {
        val intervalMs = (if (still) config.intervalStillSec else config.intervalMovingSec) * 1000L
        // Balanced (Wi-Fi/cell) only when activity recognition says still: it wakes us on movement.
        // The fallback needs GPS fixes to notice movement, so it keeps high accuracy at the still interval.
        val priority = if (still && useActivity) Priority.PRIORITY_BALANCED_POWER_ACCURACY else Priority.PRIORITY_HIGH_ACCURACY
        val request = LocationRequest.Builder(priority, intervalMs)
            .setMinUpdateIntervalMillis(intervalMs / 2)
            .setMinUpdateDistanceMeters(0f)     // PointFilter decides (needs fixes for the heartbeat)
            .setWaitForAccurateLocation(true)
            .setMaxUpdateDelayMillis(intervalMs * 3) // batch delivery saves battery
            .build()
        fused.removeLocationUpdates(callback)
        fused.requestLocationUpdates(request, callback, Looper.getMainLooper())
    }

    private val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            val employeeId = c.session.employeeId ?: return
            val f = filter ?: return
            val battery = batteryPercent()
            val activity = c.activity.value

            val points = result.locations.mapNotNull { loc ->
                val v = f.accept(loc.latitude, loc.longitude, loc.accuracy, loc.elapsedMs())
                if (v == Verdict.DROP) null else loc.toPoint(employeeId, activity, battery, heartbeat = v == Verdict.HEARTBEAT)
            }

            if (points.isNotEmpty()) scope.launch { c.db.points().insertAll(points) }

            // No ACTIVITY_RECOGNITION: no real move for STILL_AFTER_MS → still interval; next move → moving again
            if (!useActivity) result.lastLocation?.let { setStill(f.msSinceMove(it.elapsedMs()) >= STILL_AFTER_MS) }
        }
    }

    /** Uptime-clock fix time (monotonic). `Location.time` is the phone's wall clock, not GPS time (9.7). */
    private fun Location.elapsedMs() = elapsedRealtimeNanos / 1_000_000

    private fun Location.toPoint(employeeId: Long, activity: String, battery: Int?, heartbeat: Boolean) = LocationPoint(
        employeeId = employeeId,
        lat = latitude,
        lng = longitude,
        accuracy = accuracy,
        speed = if (hasSpeed()) speed else null,
        bearing = if (hasBearing()) bearing else null,
        activity = activity,
        battery = battery,
        isMock = if (Build.VERSION.SDK_INT >= 31) isMock else @Suppress("DEPRECATION") isFromMockProvider,
        recordedAt = c.timeKeeper.trustedAt(elapsedMs()) ?: time, // phone clock only without a server anchor
        isHeartbeat = heartbeat,
    )

    private fun batteryPercent(): Int? =
        getSystemService(BatteryManager::class.java)
            ?.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
            ?.takeIf { it in 0..100 }

    private fun openAppIntent() = PendingIntent.getActivity(
        this, 0, Intent(this, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE,
    )

    private fun notification(): Notification =
        NotificationCompat.Builder(this, App.CHANNEL_TRACKING)
            .setSmallIcon(R.drawable.ic_stat_tracking)
            .setContentTitle("On duty")
            .setContentText("Your location is shared with your company until duty ends.")
            .setOngoing(true)
            .setForegroundServiceBehavior(NotificationCompat.FOREGROUND_SERVICE_IMMEDIATE)
            .setContentIntent(openAppIntent())
            .build()

    @SuppressLint("MissingPermission") // POST_NOTIFICATIONS requested in onboarding; no-op if denied
    private fun notifyDutyEnded() {
        NotificationManagerCompat.from(this).notify(
            DUTY_END_ID,
            NotificationCompat.Builder(this, App.CHANNEL_DUTY)
                .setSmallIcon(R.drawable.ic_stat_tracking)
                .setContentTitle("Duty ended — tracking stopped")
                .setContentText("Still working? Tap to start duty again.")
                .setAutoCancel(true)
                .setContentIntent(openAppIntent())
                .build(),
        )
    }

    override fun onDestroy() {
        fused.removeLocationUpdates(callback)
        ActivityReceiver.unregister(this)
        UploadWorker.enqueue(this) // flush what's left
        scope.cancel()
        super.onDestroy()
    }

    companion object {
        private const val NOTIFICATION_ID = 1
        private const val DUTY_END_ID = 2
        private const val STILL_AFTER_MS = 3 * 60_000L
        private val FOREGROUND_TYPE =
            if (Build.VERSION.SDK_INT >= 29) ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION else 0

        fun hasLocationPermission(context: Context) =
            ContextCompat.checkSelfPermission(context, Manifest.permission.ACCESS_FINE_LOCATION) ==
                PackageManager.PERMISSION_GRANTED

        /** Call from a user action (app in foreground) only. No permission → don't start (9.14 asks first). */
        fun start(context: Context) {
            if (hasLocationPermission(context)) {
                ContextCompat.startForegroundService(context, Intent(context, TrackingService::class.java))
            }
        }

        fun stop(context: Context) = context.stopService(Intent(context, TrackingService::class.java))
    }
}
```

Add a monochrome 24 dp `res/drawable/ic_stat_tracking.xml` (Material Symbol `my_location`).

> `ponytail:` duty end check uses the phone's local clock (minute resolution). Fine for stopping tracking; it is not used as evidence.

| Start path | Result |
|---|---|
| "Start duty" tap / opening the app while on duty (9.15) | Runs; keeps location access in background (FGS started while visible) |
| OS kills the process → sticky restart (`intent == null`) | Stops, posts "Tap to resume tracking" |
| Reboot / app update | `BootReceiver` posts the same notification (9.13) |
| Location permission revoked / `startForeground` refused | Stops cleanly + notification; no crash loop |

---

## 9.12 Upload worker

`tracking/UploadWorker.kt`:

```kotlin
package com.tracker.field.tracking

import android.content.Context
import androidx.work.BackoffPolicy
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.ExistingWorkPolicy
import androidx.work.NetworkType
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import com.tracker.field.AppContainer
import com.tracker.field.container
import com.tracker.field.data.LocationBatch
import kotlinx.coroutines.flow.first
import java.io.IOException
import java.util.concurrent.TimeUnit

class UploadWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val c = applicationContext.container
        val employeeId = c.session.employeeId ?: return Result.success()
        var retry = false

        // Points first (live map). Each upload runs even if an earlier one failed; a 401 clears the token,
        // which skips the rest. Logged out / revoked: data is kept for the same employee.
        if (c.session.token != null) retry = uploadPoints(c, employeeId) || retry
        // Later steps add their uploads here, each as: if (c.session.token != null) retry = uploadX(...) || retry

        return if (retry) Result.retry() else Result.success()
    }

    /** true = try again later (network / 408 / 429 / 5xx). */
    private suspend fun uploadPoints(c: AppContainer, employeeId: Long): Boolean {
        val dao = c.db.points()
        dao.deleteOlderThan(c.timeKeeper.now() - c.session.tracking.first().maxBacklogDays * 86_400_000L)
        dao.capOthers(employeeId, OTHERS_MAX)

        while (true) {
            val batch = dao.oldest(employeeId, BATCH)
            if (batch.isEmpty()) return false

            val response = try {
                c.api.uploadLocations(LocationBatch(batch.map { it.toDto() }))
            } catch (e: IOException) {
                return true
            }

            when (response.code()) {
                in 200..299 -> {
                    dao.delete(batch.map { it.id })
                    response.body()?.tracking?.let { c.session.saveTracking(it) }
                }
                422 -> dao.delete(batch.map { it.id }) // malformed, never succeeds (Step 5)
                401 -> {
                    c.session.clearToken()
                    TrackingService.stop(applicationContext)
                    return false
                }
                403, 426 -> return false // password change / app update first (9.5); points stay queued
                else -> return true      // 408 / 429 / 5xx
            }
        }
    }

    companion object {
        private const val BATCH = 500
        private const val OTHERS_MAX = 20_000 // ~2 duty days of another employee's points
        private const val WORK = "upload"
        private val NETWORK = Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()

        /** The only way to run an upload: one unique work name → never two uploads at once. */
        fun enqueue(context: Context) {
            WorkManager.getInstance(context).enqueueUniqueWork(
                WORK,
                ExistingWorkPolicy.KEEP, // a running upload loops until the queue is empty
                OneTimeWorkRequestBuilder<UploadWorker>()
                    .setConstraints(NETWORK)
                    // Linear: retries stay ≤ a few minutes apart for the live map (exponential reaches hours).
                    // Offline time doesn't count: the network constraint just waits.
                    .setBackoffCriteria(BackoffPolicy.LINEAR, 60, TimeUnit.SECONDS)
                    .build(),
            )
        }

        fun schedulePeriodic(context: Context) {
            WorkManager.getInstance(context).enqueueUniquePeriodicWork(
                "upload-kick",
                ExistingPeriodicWorkPolicy.KEEP,
                PeriodicWorkRequestBuilder<UploadKickWorker>(15, TimeUnit.MINUTES).build(),
            )
        }
    }
}

/** 15-min safety net (off duty, service killed). Uploads nothing itself: it only enqueues [UploadWorker]. */
class UploadKickWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result {
        UploadWorker.enqueue(applicationContext)
        return Result.success()
    }
}
```

---

## 9.13 Boot receiver

`tracking/BootReceiver.kt`:

```kotlin
package com.tracker.field.tracking

import android.annotation.SuppressLint
import android.app.PendingIntent
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import com.tracker.field.App
import com.tracker.field.MainActivity
import com.tracker.field.R
import com.tracker.field.container

/**
 * Reboot, OEM quick boot, or a new APK installed (MY_PACKAGE_REPLACED). Without background location a
 * location FGS can't be started from here (Android 14+ throws; 11–13 get no location) → ask the employee.
 */
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val session = context.container.session
        if (session.onDuty && session.token != null) notifyResume(context)
    }

    companion object {
        @SuppressLint("MissingPermission") // POST_NOTIFICATIONS is optional (9.14); no-op if denied
        fun notifyResume(context: Context) {
            NotificationManagerCompat.from(context).notify(
                3,
                NotificationCompat.Builder(context, App.CHANNEL_DUTY)
                    .setSmallIcon(R.drawable.ic_stat_tracking)
                    .setContentTitle("Tracking paused")
                    .setContentText("Tap to resume tracking.")
                    .setAutoCancel(true)
                    .setContentIntent(PendingIntent.getActivity(
                        context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE))
                    .build(),
            )
        }
    }
}
```

Tapping it opens `MainActivity`, which starts the service while visible if `session.onDuty` is true (9.15). Also used by `TrackingService` after an OS kill (9.11).

---

## 9.14 Consent + permission onboarding

Order matters: the disclosure / consent comes before any permission request. No `ACCESS_BACKGROUND_LOCATION` and no "Allow all the time" step (9.1).

| # | Screen / request | Android | Required to start duty |
|---|---|---|---|
| 1 | **Consent screen** (`ConsentScreen`, text below): shown while `session.consentOk` is false, i.e. `/me` `consent_version` ≠ `privacy_version` | all | ✅ |
| 2 | `ACCESS_FINE_LOCATION` + `ACCESS_COARSE_LOCATION` (user must choose **Precise**; "While using the app" is enough) | all | ✅ |
| 3 | `POST_NOTIFICATIONS` | 13+ | optional (tracking still runs; without it the employee misses "Tap to resume" and "Duty ended") |
| 4 | `ACTIVITY_RECOGNITION` | 10+ | optional (better battery) |
| 5 | Battery: `Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` → one-tap system dialog "Let app always run in background?"; check `PowerManager.isIgnoringBatteryOptimizations()` | 6+ | strongly recommended |
| 6 | Manufacturer guidance: **Samsung** → Settings → Battery → Background usage limits → **Never sleeping apps** → add Tracker; Xiaomi / Oppo / Vivo / Realme autostart steps + link `https://dontkillmyapp.com/<brand>` | — | recommended |
| 7 | Location services (GPS) switched on: `LocationManager.isLocationEnabled()` → if off, `Settings.ACTION_LOCATION_SOURCE_SETTINGS` | all | ✅ |

**Permanently denied** ("Don't ask again", or denied twice on 11+): the request returns denied without showing a dialog. If `shouldShowRequestPermissionRationale()` is false **after we already asked once** (keep an "asked" flag per permission in DataStore), the button changes to **Open settings** → app details (location, activity) or app notification settings (notifications).

### Disclosure text

> **Location tracking during duty hours**
>
> Tracker collects your **precise location, also while the app is closed or not in use**, **only while you are on duty** (between Start duty and End duty, or your duty hours {09:00–19:00}). It is used to record your travel route, distance, stops and customer visits for your employer, and is shared with your company's managers.
>
> Location is not collected when you are off duty. A notification is shown while tracking is active.
>
> [Privacy policy](`BuildConfig.WEB_URL + "privacy"`)
>
> [ I agree ]  [ Not now ]

"I agree" → `api.consent(ConsentRequest(version = session.privacyVersion()))` → 2xx → `session.saveConsent(agreed = v, current = v)`. If `privacy_version` isn't known yet (no `/me` since login), call `/me` → `c.applyProfile(...)` first. Offline / error → "No internet connection. Try again." and stay here. "Not now" stays on this screen: tracking is blocked until agreed. A new `privacy_version` on any later `/me` brings the screen back.

### Request snippet

```kotlin
val foreground = rememberLauncherForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { refresh() }
val single = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { refresh() }
val pkg = Uri.parse("package:${context.packageName}")

// step 2
foreground.launch(arrayOf(Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION))
// step 3 (API 33+)
single.launch(Manifest.permission.POST_NOTIFICATIONS)
// step 4 (API 29+)
single.launch(Manifest.permission.ACTIVITY_RECOGNITION)
// step 5 — one-tap dialog (needs REQUEST_IGNORE_BATTERY_OPTIMIZATIONS, 9.3; OK for a sideloaded APK)
if (!context.getSystemService(PowerManager::class.java).isIgnoringBatteryOptimizations(context.packageName)) {
    context.startActivity(Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS, pkg))
}
// permanently denied → settings
context.startActivity(Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, pkg))
context.startActivity(Intent(Settings.ACTION_APP_NOTIFICATION_SETTINGS).putExtra(Settings.EXTRA_APP_PACKAGE, context.packageName))
```

`refresh()` re-checks every permission with `ContextCompat.checkSelfPermission` on each `ON_RESUME` (user may change them in Settings).

---

## 9.15 Screens

`MainActivity.kt` — screen switch:

```kotlin
package com.tracker.field

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import com.tracker.field.tracking.TrackingService
import com.tracker.field.ui.ChangePasswordScreen
import com.tracker.field.ui.ConsentScreen
import com.tracker.field.ui.HomeScreen
import com.tracker.field.ui.LoginScreen
import com.tracker.field.ui.PermissionsScreen
import com.tracker.field.ui.UpdateRequiredScreen
import com.tracker.field.ui.rememberPermissionsOk
import com.tracker.field.ui.theme.TrackerTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()

        val c = container
        val session = c.session
        // Resume tracking if on duty ("Tap to resume" after reboot / app update / OS kill). App is visible → allowed.
        if (session.onDuty && session.token != null && session.consentOk) {
            TrackingService.start(this)   // no-op without location permission
        }

        setContent {
            TrackerTheme {
                val updateUrl by c.updateApkUrl.collectAsState()
                val mustChange by c.mustChangePassword.collectAsState()
                val loggedIn by session.loggedIn.collectAsState(initial = session.token != null)
                val profile by session.profile.collectAsState(initial = null)
                val consentOk by session.consentOkFlow.collectAsState(initial = session.consentOk)
                val permissionsOk = rememberPermissionsOk()

                when {
                    updateUrl != null -> UpdateRequiredScreen(updateUrl!!)   // 426: blocks everything
                    !loggedIn -> LoginScreen()
                    profile?.mustChangePassword == true || mustChange -> ChangePasswordScreen()
                    !consentOk -> ConsentScreen()                             // 9.14; tracking blocked until agreed
                    !permissionsOk -> PermissionsScreen()
                    else -> HomeScreen()
                }
            }
        }
    }
}
```

### Update required

Shown on HTTP 426 or `employee.min_app_version` > `BuildConfig.VERSION_CODE`. No back, no other screen. Text: "A new version of Tracker is required." Button **Download update** → `startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(apkUrl)))` (browser downloads the APK; the first time Android asks to allow "Install unknown apps" for the browser). Blank `apkUrl` → "Ask your admin for the new app." Queued points / visits stay on the phone and upload from the new version (installing over keeps app data; sign the APK with the same key).

### Login

| Element | Spec |
|---|---|
| Fields | Phone (`KeyboardType.Phone`, autofill `Username`), Password (autofill `Password`, show/hide) |
| Submit | `api.login(LoginRequest(phone, password, deviceName = "${Build.MANUFACTURER} ${Build.MODEL}"))` |
| 200 | `session.signIn(token, employee)` + `c.applyProfile(employee)` (consent versions, `min_app_version`) |
| 426 | Interceptor shows Update required (9.5) |
| 422 | Show `errors.phone[0]` under the phone field ("Invalid phone or password." / "Account disabled…") |
| 429 | "Too many attempts. Try again in a minute." |
| IOException | "No internet connection." |

Core logic:

```kotlin
scope.launch {
    loading = true
    error = try {
        val res = c.api.login(LoginRequest(phone.trim(), password, "${Build.MANUFACTURER} ${Build.MODEL}"))
        when {
            res.isSuccessful -> { res.body()!!.let { c.session.signIn(it.token, it.employee); c.applyProfile(it.employee) }; null }
            res.code() == 429 -> "Too many attempts. Try again in a minute."
            else -> "Invalid phone or password." // 422 body has the exact message if you parse it
        }
    } catch (e: IOException) { "No internet connection." }
    loading = false
}
```

### Change password (first login)

Fields: current (temporary) password, new password (min 8), confirm. `PUT /password` → `session.saveToken(newToken)` → `c.mustChangePassword.value = false` → refresh with `api.me()` → `c.applyProfile(employee)`. Shown when `profile.mustChangePassword` or any call returned 403 `password_change_required` (9.5). Tracking cannot start until this is done.

### Home (temporary until attendance step)

```
┌──────────────────────────────┐
│ Hi, Rahul             (RD)   │
│ ┌──────────────────────────┐ │
│ │ ● On duty since 09:12    │ │  status card: moving/stopped from last point
│ │ Last fix 14:31 · ±8 m    │ │
│ └──────────────────────────┘ │
│ ⚠ 340 points waiting · last  │  pending banner (only when > 0)
│   sync 14:20                 │
│                              │
│ ┏━━━━━━━━ End duty ━━━━━━━━┓ │  primary button (Start duty when off)
│                              │
│ Sign out                     │  text button (blocked while pending > 0)
└──────────────────────────────┘
```

Duty actions:

```kotlin
suspend fun startDuty(context: Context) {
    context.container.session.setOnDuty(true)
    TrackingService.start(context)   // user tap → app in foreground → allowed
}

suspend fun endDuty(context: Context) {
    context.container.session.setOnDuty(false)
    TrackingService.stop(context)    // onDestroy flushes uploads
}

suspend fun signOut(context: Context): String? {
    val c = context.container
    if (c.db.points().pendingTotal() > 0) {
        UploadWorker.enqueue(context)
        return "Some data is not uploaded yet. Connect to the internet and try again."
    }
    endDuty(context)
    runCatching { c.api.logout() }
    c.session.clearToken()
    return null
}
```

Refresh settings on app open: `api.me()` → `c.applyProfile(employee)` (also picks up new duty hours, tracking config, consent versions and `min_app_version`).

---

## 9.16 Testing

### Unit

`app/src/test/java/com/tracker/field/data/ApiGateTest.kt` — interceptor (426 / 403 / header) and consent gate:

```kotlin
package com.tracker.field.data

import com.tracker.field.BuildConfig
import kotlinx.coroutines.flow.MutableStateFlow
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.mockwebserver.MockResponse
import okhttp3.mockwebserver.MockWebServer
import okhttp3.mockwebserver.RecordedRequest
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class ApiGateTest {
    private val server = MockWebServer()
    private val update = MutableStateFlow<String?>(null)
    private val mustChange = MutableStateFlow(false)
    private val client = OkHttpClient.Builder().addInterceptor(apiInterceptor({ "tok" }, {}, update, mustChange)).build()

    private fun call(code: Int, body: String): RecordedRequest {
        server.enqueue(MockResponse().setResponseCode(code).setBody(body))
        client.newCall(Request.Builder().url(server.url("/me")).build()).execute().close()
        return server.takeRequest()
    }

    @Test fun sendsAppVersionAndToken() {
        val req = call(200, "{}")
        assertEquals(BuildConfig.VERSION_CODE.toString(), req.getHeader("X-App-Version"))
        assertEquals("Bearer tok", req.getHeader("Authorization"))
        assertNull(update.value)
    }

    @Test fun upgradeRequiredOpensUpdateScreen() {
        call(426, """{"message":"Update the app","min_version":5,"apk_url":"https://x.test/tracker.apk"}""")
        assertEquals("https://x.test/tracker.apk", update.value)
    }

    @Test fun onlyPasswordChange403RoutesToChangePassword() {
        call(403, """{"message":"Forbidden"}""")
        assertFalse(mustChange.value)
        call(403, """{"message":"Change your password","code":"password_change_required"}""")
        assertTrue(mustChange.value)
    }

    @Test fun consentGate() {
        assertFalse(hasConsent(agreed = null, current = null))  // no /me yet
        assertFalse(hasConsent(agreed = null, current = "2026-12-05"))
        assertFalse(hasConsent(agreed = "2026-01-01", current = "2026-12-05"))   // policy changed
        assertTrue(hasConsent(agreed = "2026-12-05", current = "2026-12-05"))
    }
}
```

```bash
./gradlew testDebugUnitTest            # PointFilterTest, TimeKeeperTest, ApiGateTest
./gradlew connectedDebugAndroidTest    # PointQueueTest (phone or emulator attached)
```

### Emulator (quick functional check)

1. Emulator → Extended controls → Location → **Routes** → load a GPX/route, play at 2×.
2. Start duty → server: `php artisan tinker --execute="dump(App\Models\Location::count());"` grows every 3 min.
3. Airplane mode for 10 min → points stay in Room (`Pending` banner) → network back → uploaded, `stored` = all, no duplicates.

### Real phone (required)

| Test | Expected |
|---|---|
| Walk 1 km outside, phone in pocket, screen off | Continuous route; distance in `daily_summaries` within ~5% of real |
| Sit still 20 min | One point every ~2 min with `is_heartbeat = true`, stop detected, no fake distance |
| Same, with Physical activity permission denied | After ~3 min the interval drops to `interval_still_sec`; walking off → back to moving interval |
| Drive 10 km | Speed and bearing present, no jumps on the route |
| Phone clock set 1 h wrong while on duty | `recorded_at` on the server still matches real time |
| Swipe app away from recents | Notification stays, tracking continues |
| Reboot while on duty | "Tap to resume tracking" notification → tap → tracking runs |
| `adb shell am kill com.tracker.field` with the app in background (OS kill) | Same notification; no crash dialog |
| Install a newer APK while on duty | Same notification (MY_PACKAGE_REPLACED) |
| Revoke location in Settings while on duty | Service stops, no crash loop; app shows the permissions screen |
| Server `min_app_version` above the app's `versionCode` | "Update required" screen; button downloads the APK |
| Server bumps `privacy_version` | Consent screen on next app open; Home blocked until "I agree" |
| Leave phone 1 h on a Xiaomi/Oppo/Vivo with default settings | Note whether the OS kills it → refine the battery/autostart guidance |
| Admin deactivates employee | Next upload gets 401 → app shows login, tracking stops, pending points kept |
| Duty end time passes | Tracking stops, "Duty ended" notification |
| Fake GPS app enabled (developer options → mock location app) | Points uploaded with `is_mock = true`, alert raised (Step 5) |

### Battery

Run a full 8-hour duty on a mid-range phone. Target: tracking costs **≤ 10–15%** battery. If higher: raise `interval_moving_sec` (10 → 15) or `interval_still_sec` from the server config — no app update needed.

---

## 9.17 Not yet covered (later steps)

| Item | Step |
|---|---|
| Attendance check-in/out with selfie (replaces Start/End duty buttons) | Attendance |
| Device-state heartbeat (GPS off, permission revoked, tracking stopped) for admin alerts (design U3) | Alerts |
| "No sync for 24 h on a duty day" alert | Alerts |
| Visit report screens, local store copy, camera, QR | Step 10 |
| Release signing (one key forever: installs over the old APK keep queued data); v1 is a sideloaded APK at `apk_url` | Release |
| Only if ever published on Play: Foreground Service (location) declaration + demo video, prominent disclosure review, and drop or justify `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Release |
| Server: points with `is_heartbeat = true` count for "last seen" / stops but never for distance (Step 6); `PointDto.isHeartbeat` → `is_heartbeat` in the batch (Step 5) | Steps 5–6 |

---

## 9.18 Done when

- [ ] Project builds; `PointFilterTest`, `TimeKeeperTest`, `ApiGateTest` pass; `PointQueueTest` passes on a device; `app/schemas/` committed
- [ ] Login → change password → consent → permissions → home flow works against local server
- [ ] 426 shows Update required; 403 `password_change_required` shows change password
- [ ] Start duty starts the foreground service with notification; End duty stops it
- [ ] Points appear in `locations` every ~3 minutes while online
- [ ] Offline points upload after reconnect, no duplicates
- [ ] 401 stops tracking and returns to login without deleting pending points
- [ ] Sign out blocked while points are pending
- [ ] Tracking survives swipe-away; reboot / OS kill / app update → "Tap to resume tracking", never a crash
- [ ] Real-phone walk/drive/still tests pass; 8-hour battery measured
