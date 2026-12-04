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
│ BootReceiver ─► resume tracking if on duty                   │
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
| Upload timing | Service enqueues a one-time upload every `upload_every_min` (3); periodic 15-min worker as safety net | WorkManager periodic minimum is 15 min — too slow for the live map |
| Upload trigger needs network | WorkManager `NetworkType.CONNECTED` + exponential backoff | Offline queue handled by the OS |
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
        versionCode = 1
        versionName = "1.0.0"
    }

    buildTypes {
        debug {
            // PC's LAN IP + port from Step 2.7, e.g. api.url=http://192.168.1.10:8000/
            buildConfigField("String", "API_URL", "\"${localProps.getProperty("api.url", "http://10.0.2.2:8000/")}\"")
        }
        release {
            buildConfigField("String", "API_URL", "\"https://api.example.com/\"")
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
}
```

`local.properties` (not committed):

```properties
api.url=http://192.168.1.10:8000/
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
│   └── BootReceiver.kt       resume after reboot
└── ui/
    ├── theme/                Tokens.kt from design/07-rules-tokens §3.2 (+ TrackerTheme)
    ├── LoginScreen.kt
    ├── ChangePasswordScreen.kt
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
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
    <!-- Activity recognition on Android 8–9 -->
    <uses-permission android:name="com.google.android.gms.permission.ACTIVITY_RECOGNITION" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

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
import androidx.room.Room
import com.tracker.field.data.AppDb
import com.tracker.field.data.Session
import com.tracker.field.data.TimeKeeper
import com.tracker.field.data.createApi
import com.tracker.field.tracking.UploadWorker
import kotlinx.coroutines.flow.MutableStateFlow

class AppContainer(context: Context) {
    val session = Session(context)
    val timeKeeper = TimeKeeper(context)
    val db = Room.databaseBuilder(context, AppDb::class.java, "tracker.db").build()
    val api = createApi(session, timeKeeper)
    val activity = MutableStateFlow("unknown") // still | walking | vehicle | unknown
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
    val reviewBaseUrl: String? = null,
)

@Serializable data class LoginRequest(val phone: String, val password: String, val deviceName: String)
@Serializable data class LoginResponse(val token: String, val employee: Profile)
@Serializable data class MeResponse(val employee: Profile)
@Serializable data class ChangePasswordRequest(val currentPassword: String, val password: String, val passwordConfirmation: String)
@Serializable data class TokenResponse(val token: String)

@Serializable
data class PointDto(
    val lat: Double, val lng: Double, val accuracy: Float,
    val speed: Float?, val bearing: Float?, val activity: String,
    val battery: Int?, val isMock: Boolean, val recordedAt: Long,
)

@Serializable data class LocationBatch(val points: List<PointDto>)
@Serializable data class BatchResponse(val received: Int, val stored: Int, val serverTime: Long, val tracking: TrackingConfig)

interface Api {
    @POST("login") suspend fun login(@Body body: LoginRequest): Response<LoginResponse>
    @GET("me") suspend fun me(): Response<MeResponse>
    @POST("logout") suspend fun logout(): Response<Unit>
    @PUT("password") suspend fun changePassword(@Body body: ChangePasswordRequest): Response<TokenResponse>
    @POST("locations/batch") suspend fun uploadLocations(@Body body: LocationBatch): Response<BatchResponse>
}

fun createApi(session: Session, timeKeeper: TimeKeeper): Api {
    val client = OkHttpClient.Builder()
        .addInterceptor { chain ->
            val request = chain.request().newBuilder()
                .header("Accept", "application/json")
                .apply { session.token?.let { header("Authorization", "Bearer $it") } }
                .build()
            chain.proceed(request).also { response ->
                response.headers.getDate("Date")?.let { timeKeeper.onServerTime(it.time) }
            }
        }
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

class Session(private val context: Context) {
    private object K {
        val TOKEN = stringPreferencesKey("token")
        val EMPLOYEE = longPreferencesKey("employee_id")
        val PROFILE = stringPreferencesKey("profile")
        val ON_DUTY = booleanPreferencesKey("on_duty")
    }

    // Cached for synchronous readers (OkHttp interceptor, receivers, location callback)
    @Volatile var token: String? = null
        private set
    @Volatile var employeeId: Long? = null
        private set
    @Volatile var onDuty: Boolean = false
        private set

    init {
        // ponytail: one small blocking read at app start; move to async init if startup profiling complains
        runBlocking {
            val p = context.store.data.first()
            token = p[K.TOKEN]; employeeId = p[K.EMPLOYEE]; onDuty = p[K.ON_DUTY] ?: false
        }
    }

    val profile: Flow<Profile?> = context.store.data.map { p ->
        p[K.PROFILE]?.let { AppJson.decodeFromString(Profile.serializer(), it) }
    }
    val tracking: Flow<TrackingConfig> = profile.map { it?.tracking ?: TrackingConfig() }
    val loggedIn: Flow<Boolean> = context.store.data.map { it[K.TOKEN] != null }
    val onDutyFlow: Flow<Boolean> = context.store.data.map { it[K.ON_DUTY] ?: false }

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

    /** Server-anchored now, or null if no server contact since the last reboot. */
    fun trustedNow(): Long? {
        if (prefs.getInt("boot", -2) != bootCount()) return null
        return prefs.getLong("server", 0) + (SystemClock.elapsedRealtime() - prefs.getLong("elapsed", 0))
    }

    /** Phone clock differs > 2 min from server-anchored time, or no anchor since reboot. */
    fun clockSuspect(): Boolean =
        trustedNow()?.let { abs(System.currentTimeMillis() - it) > 2 * 60_000 } ?: true

    /** Best available "now": server-anchored if possible, else the phone clock. */
    fun now(): Long = trustedNow() ?: System.currentTimeMillis()
}
```

Location points don't need this: they use the GPS fix time (`Location.time`).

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
    val recordedAt: Long,          // GPS fix time, epoch ms
) {
    fun toDto() = PointDto(lat, lng, accuracy, speed, bearing, activity, battery, isMock, recordedAt)
}

@Dao
interface PointDao {
    @Insert suspend fun insertAll(points: List<LocationPoint>)

    @Query("SELECT * FROM points WHERE employeeId = :employeeId ORDER BY recordedAt LIMIT :limit")
    suspend fun oldest(employeeId: Long, limit: Int): List<LocationPoint>

    @Query("DELETE FROM points WHERE id IN (:ids)")
    suspend fun delete(ids: List<Long>)

    @Query("SELECT COUNT(*) FROM points WHERE employeeId = :employeeId")
    fun pendingCount(employeeId: Long): Flow<Int>

    @Query("SELECT COUNT(*) FROM points")
    suspend fun pendingTotal(): Int
}

@Database(entities = [LocationPoint::class], version = 1, exportSchema = false)
abstract class AppDb : RoomDatabase() {
    abstract fun points(): PointDao
}
```

Points are deleted only after the server accepts them (or rejects them as malformed — Step 5 contract).

---

## 9.9 Point filter (pure Kotlin)

Same rules as Step 2 of the plan, plus a **heartbeat** so a stationary employee still sends a point every 2 minutes (otherwise the admin map would show them as delayed/offline — design/03-map §3.2).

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
class PointFilter(@Volatile var config: TrackingConfig) {
    private var lastLat = 0.0
    private var lastLng = 0.0
    private var lastTime = 0L
    private var hasLast = false
    private var rejectStreak = 0

    fun accept(lat: Double, lng: Double, accuracy: Float, timeMs: Long): Boolean {
        if (accuracy > config.maxAccuracyM) return false

        if (hasLast) {
            val dtSec = (timeMs - lastTime) / 1000.0
            if (dtSec <= 0) return false

            val d = distanceM(lastLat, lastLng, lat, lng)
            if (d / dtSec * 3.6 > config.maxSpeedKmh) {
                if (++rejectStreak < 3) return false
                // 3 jumps in a row: the previous point was the bad one → re-anchor here
            } else if (d < config.minDistanceM && dtSec < HEARTBEAT_SEC) {
                return false // barely moved, and a point was saved recently
            }
        }

        lastLat = lat; lastLng = lng; lastTime = timeMs; hasLast = true; rejectStreak = 0
        return true
    }

    companion object {
        const val HEARTBEAT_SEC = 120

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
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test

class PointFilterTest {
    private val lat = 22.57
    private fun east(m: Double) = 88.36 + m / (111_195 * Math.cos(Math.toRadians(lat))) // 111,195 m/° = Earth radius used in distanceM
    private fun filter() = PointFilter(TrackingConfig())

    @Test fun dropsInaccurateFix() {
        assertFalse(filter().accept(lat, 88.36, accuracy = 80f, timeMs = 0))
    }

    @Test fun dropsJumpThenRecoversAfterThreeInARow() {
        val f = filter()
        assertTrue(f.accept(lat, east(0.0), 5f, 0))
        assertFalse(f.accept(lat, east(5_000.0), 5f, 10_000))   // 1,800 km/h
        assertFalse(f.accept(lat, east(5_030.0), 5f, 20_000))
        assertTrue(f.accept(lat, east(5_060.0), 5f, 30_000))    // 3rd in a row → re-anchor
        assertTrue(f.accept(lat, east(5_100.0), 5f, 40_000))    // normal again
    }

    @Test fun dropsTinyMovesButKeepsHeartbeat() {
        val f = filter()
        assertTrue(f.accept(lat, east(0.0), 5f, 0))
        assertFalse(f.accept(lat, east(3.0), 5f, 60_000))       // 3 m, 1 min
        assertTrue(f.accept(lat, east(3.0), 5f, 121_000))       // 2 min heartbeat
    }

    @Test fun keepsNormalDriving() {
        val f = filter()
        assertTrue(f.accept(lat, east(0.0), 5f, 0))
        assertTrue(f.accept(lat, east(100.0), 5f, 10_000))      // 36 km/h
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

        context.container.activity.value = when (event.activityType) {
            DetectedActivity.STILL -> "still"
            DetectedActivity.WALKING, DetectedActivity.RUNNING -> "walking"
            DetectedActivity.IN_VEHICLE, DetectedActivity.ON_BICYCLE -> "vehicle"
            else -> "unknown"
        }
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
            if (!hasPermission(context)) return // tracking still works, just always at the "moving" interval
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

    override fun onBind(intent: Intent?) = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // Must call startForeground() promptly on every start, even if we stop right after.
        ServiceCompat.startForeground(this, NOTIFICATION_ID, notification(), FOREGROUND_TYPE)

        if (c.session.employeeId == null || c.session.token == null || !c.session.onDuty || !hasLocationPermission(this)) {
            stopSelf()
            return START_NOT_STICKY
        }

        if (filter == null) start()
        return START_STICKY // OS restarts the service if it kills it
    }

    private fun start() = scope.launch {
        config = c.session.tracking.first()
        filter = PointFilter(config)
        requestUpdates()
        ActivityReceiver.register(this@TrackingService)

        // Still ↔ moving → change GPS interval
        launch {
            c.activity.collect { activity ->
                val nowStill = activity == "still"
                if (nowStill != still) { still = nowStill; requestUpdates() }
            }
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
                if (minutes % config.uploadEveryMin == 0) UploadWorker.enqueue(this@TrackingService)
                if (c.session.isAfterDutyEnd()) {
                    c.session.setOnDuty(false)
                    notifyDutyEnded()
                    stopSelf()
                }
            }
        }
    }

    @SuppressLint("MissingPermission")
    private fun requestUpdates() {
        val intervalMs = (if (still) config.intervalStillSec else config.intervalMovingSec) * 1000L
        val request = LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, intervalMs)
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

            val points = result.locations
                .filter { f.accept(it.latitude, it.longitude, it.accuracy, it.time) }
                .map { it.toPoint(employeeId, activity, battery) }

            if (points.isNotEmpty()) scope.launch { c.db.points().insertAll(points) }
        }
    }

    private fun Location.toPoint(employeeId: Long, activity: String, battery: Int?) = LocationPoint(
        employeeId = employeeId,
        lat = latitude,
        lng = longitude,
        accuracy = accuracy,
        speed = if (hasSpeed()) speed else null,
        bearing = if (hasBearing()) bearing else null,
        activity = activity,
        battery = battery,
        isMock = if (Build.VERSION.SDK_INT >= 31) isMock else @Suppress("DEPRECATION") isFromMockProvider,
        recordedAt = time, // GPS fix time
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
        private val FOREGROUND_TYPE =
            if (Build.VERSION.SDK_INT >= 29) ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION else 0

        fun hasLocationPermission(context: Context) =
            ContextCompat.checkSelfPermission(context, Manifest.permission.ACCESS_FINE_LOCATION) ==
                PackageManager.PERMISSION_GRANTED

        /** Call from a user action (app in foreground) or allowed exemptions only. */
        fun start(context: Context) =
            ContextCompat.startForegroundService(context, Intent(context, TrackingService::class.java))

        fun stop(context: Context) = context.stopService(Intent(context, TrackingService::class.java))
    }
}
```

Add a monochrome 24 dp `res/drawable/ic_stat_tracking.xml` (Material Symbol `my_location`).

> `ponytail:` duty end check uses the phone's local clock (minute resolution). Fine for stopping tracking; it is not used as evidence.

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
import com.tracker.field.container
import com.tracker.field.data.LocationBatch
import java.io.IOException
import java.util.concurrent.TimeUnit

class UploadWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val c = applicationContext.container
        val employeeId = c.session.employeeId ?: return Result.success()
        if (c.session.token == null) return Result.success() // logged out / revoked: keep data for same employee

        val dao = c.db.points()

        while (true) {
            val batch = dao.oldest(employeeId, BATCH)
            if (batch.isEmpty()) return Result.success()

            val response = try {
                c.api.uploadLocations(LocationBatch(batch.map { it.toDto() }))
            } catch (e: IOException) {
                return Result.retry()
            }

            when {
                response.isSuccessful -> {
                    dao.delete(batch.map { it.id })
                    response.body()?.tracking?.let { c.session.saveTracking(it) }
                }
                response.code() == 422 -> dao.delete(batch.map { it.id }) // malformed, never succeeds (Step 5)
                response.code() == 401 -> {
                    c.session.clearToken()
                    TrackingService.stop(applicationContext)
                    return Result.success()
                }
                else -> return Result.retry() // 429 / 5xx
            }
        }
    }

    companion object {
        private const val BATCH = 500
        private val NETWORK = Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()

        fun enqueue(context: Context) {
            WorkManager.getInstance(context).enqueueUniqueWork(
                "upload-locations",
                ExistingWorkPolicy.KEEP, // a running upload loops until the queue is empty
                OneTimeWorkRequestBuilder<UploadWorker>()
                    .setConstraints(NETWORK)
                    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
                    .build(),
            )
        }

        fun schedulePeriodic(context: Context) {
            WorkManager.getInstance(context).enqueueUniquePeriodicWork(
                "upload-locations-periodic",
                ExistingPeriodicWorkPolicy.KEEP,
                PeriodicWorkRequestBuilder<UploadWorker>(15, TimeUnit.MINUTES).setConstraints(NETWORK).build(),
            )
        }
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

class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED) return
        val session = context.container.session
        if (!session.onDuty || session.token == null) return

        try {
            TrackingService.start(context)
        } catch (e: Exception) {
            // Some Android versions / OEMs block starting a location service at boot → ask the user
            notifyResume(context)
        }
    }

    @SuppressLint("MissingPermission")
    private fun notifyResume(context: Context) {
        NotificationManagerCompat.from(context).notify(
            3,
            NotificationCompat.Builder(context, App.CHANNEL_DUTY)
                .setSmallIcon(R.drawable.ic_stat_tracking)
                .setContentTitle("Tracking paused after restart")
                .setContentText("Tap to resume duty tracking.")
                .setAutoCancel(true)
                .setContentIntent(PendingIntent.getActivity(
                    context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE))
                .build(),
        )
    }
}
```

`MainActivity` resumes the service on open if `session.onDuty` is true (9.15), which covers the "tap to resume" case.

---

## 9.14 Permission onboarding

Order matters (Android requires foreground location before background, and Play requires an in-app disclosure before asking).

| # | Screen / request | Android | Required to start duty |
|---|---|---|---|
| 1 | **Disclosure screen** (text below), button "I agree" | all | ✅ |
| 2 | `ACCESS_FINE_LOCATION` + `ACCESS_COARSE_LOCATION` (user must choose **Precise**) | all | ✅ |
| 3 | `ACCESS_BACKGROUND_LOCATION` → on 11+ the system opens Settings; user picks **Allow all the time** | 10+ | ✅ |
| 4 | `POST_NOTIFICATIONS` | 13+ | ✅ (foreground service notification must be visible) |
| 5 | `ACTIVITY_RECOGNITION` | 10+ | optional (better battery) |
| 6 | Battery optimisation: open `Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`; check `PowerManager.isIgnoringBatteryOptimizations()` | 6+ | strongly recommended |
| 7 | Manufacturer autostart / background guidance (Xiaomi, Oppo, Vivo, Realme, Samsung): show brand-specific steps + link `https://dontkillmyapp.com/<brand>` | — | recommended |
| 8 | Location services (GPS) switched on: `LocationManager.isLocationEnabled()` → if off, `Settings.ACTION_LOCATION_SOURCE_SETTINGS` | all | ✅ |

### Disclosure text (Play "prominent disclosure")

> **Location tracking during duty hours**
>
> Tracker collects your **precise location, including in the background when the app is closed**, **only while you are on duty** (between Start duty and End duty, or your duty hours {09:00–19:00}). It is used to record your travel route, distance, stops and customer visits for your employer, and is shared with your company's managers.
>
> Location is not collected when you are off duty. A notification is always visible while tracking is active.
>
> [ I agree ]  [ Not now ]

Store "agreed" in DataStore; show this screen again if any required permission is later revoked.

### Request snippet

```kotlin
val foreground = rememberLauncherForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { refresh() }
val background = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { refresh() }
val single = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { refresh() }

// step 2
foreground.launch(arrayOf(Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION))
// step 3 (API 29+), only after step 2 granted
background.launch(Manifest.permission.ACCESS_BACKGROUND_LOCATION)
// step 4 (API 33+)
single.launch(Manifest.permission.POST_NOTIFICATIONS)
// step 5 (API 29+)
single.launch(Manifest.permission.ACTIVITY_RECOGNITION)
// step 6
context.startActivity(Intent(Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS))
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
import com.tracker.field.ui.HomeScreen
import com.tracker.field.ui.LoginScreen
import com.tracker.field.ui.PermissionsScreen
import com.tracker.field.ui.rememberPermissionsOk
import com.tracker.field.ui.theme.TrackerTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()

        val session = container.session
        // Resume tracking if on duty (e.g. after reboot notification or OS killed the service)
        if (session.onDuty && session.token != null && TrackingService.hasLocationPermission(this)) {
            TrackingService.start(this)
        }

        setContent {
            TrackerTheme {
                val loggedIn by session.loggedIn.collectAsState(initial = session.token != null)
                val profile by session.profile.collectAsState(initial = null)
                val permissionsOk = rememberPermissionsOk()

                when {
                    !loggedIn -> LoginScreen()
                    profile?.mustChangePassword == true -> ChangePasswordScreen()
                    !permissionsOk -> PermissionsScreen()
                    else -> HomeScreen()
                }
            }
        }
    }
}
```

### Login

| Element | Spec |
|---|---|
| Fields | Phone (`KeyboardType.Phone`, autofill `Username`), Password (autofill `Password`, show/hide) |
| Submit | `api.login(LoginRequest(phone, password, deviceName = "${Build.MANUFACTURER} ${Build.MODEL}"))` |
| 200 | `session.signIn(token, employee)` |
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
            res.isSuccessful -> { res.body()!!.let { c.session.signIn(it.token, it.employee) }; null }
            res.code() == 429 -> "Too many attempts. Try again in a minute."
            else -> "Invalid phone or password." // 422 body has the exact message if you parse it
        }
    } catch (e: IOException) { "No internet connection." }
    loading = false
}
```

### Change password (first login)

Fields: current (temporary) password, new password (min 8), confirm. `PUT /password` → `session.saveToken(newToken)` → refresh profile with `api.me()` → `session.saveProfile(...)`. Tracking cannot start until this is done.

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

Refresh settings on app open: `api.me()` → `session.saveProfile(employee)` (also picks up new duty hours and tracking config).

---

## 9.16 Testing

### Unit

```bash
./gradlew testDebugUnitTest      # PointFilterTest
```

### Emulator (quick functional check)

1. Emulator → Extended controls → Location → **Routes** → load a GPX/route, play at 2×.
2. Start duty → server: `php artisan tinker --execute="dump(App\Models\Location::count());"` grows every 3 min.
3. Airplane mode for 10 min → points stay in Room (`Pending` banner) → network back → uploaded, `stored` = all, no duplicates.

### Real phone (required)

| Test | Expected |
|---|---|
| Walk 1 km outside, phone in pocket, screen off | Continuous route; distance in `daily_summaries` within ~5% of real |
| Sit still 20 min | One point every ~2 min (heartbeat), stop detected, no fake distance |
| Drive 10 km | Speed and bearing present, no jumps on the route |
| Swipe app away from recents | Notification stays, tracking continues |
| Reboot while on duty | Tracking resumes or "Tap to resume" notification |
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
| Release signing, Play Console background-location declaration + demo video | Release |

---

## 9.18 Done when

- [ ] Project builds; `PointFilterTest` passes
- [ ] Login → change password → permissions → home flow works against local server
- [ ] Start duty starts the foreground service with notification; End duty stops it
- [ ] Points appear in `locations` every ~3 minutes while online
- [ ] Offline points upload after reconnect, no duplicates
- [ ] 401 stops tracking and returns to login without deleting pending points
- [ ] Sign out blocked while points are pending
- [ ] Tracking survives swipe-away and resumes after reboot (or notifies)
- [ ] Real-phone walk/drive/still tests pass; 8-hour battery measured
