# Step 10 — Android Visit Report Screens

Build the employee's visit report in the app: a local copy of stores and products, a 3-step form (Store → Deal → Proof) with a review screen, camera photos stamped with time, GPS and store name, offline queue + upload, and the QR modal for the store review.

**Prerequisites:** Step 8 API running locally (`/customers/sync`, `/products`, `/visits`); Step 9 app working (login, tracking, `UploadWorker`, `TimeKeeper`).

Server contract: Step 8.5 (payload), 8.3 (field rules), 8.9 + 8.9a (Android + offline rules). This step implements those rules; it does not change them.

---

## 10.1 Architecture

```
┌──────────────────────────── Android app ─────────────────────────────┐
│ Home ── [New visit] ──► VisitScreen(uuid)                             │
│   recent visits list          step 0 Store ─ 1 Deal ─ 2 Proof ─ 3 Review
│   (Waiting / Uploaded /        │ every change → Room `visits` (draft)  │
│    Needs fix)                  └ Submit → GPS + time → status pending  │
│                                         → QR screen (offline OK)      │
│                                                                       │
│ Catalog                        Room                                   │
│   GET /customers/sync ───────► stores   (nearby + search on phone)    │
│   GET /products ─────────────► products (+ Coil image disk cache)     │
│                                visits   (draft JSON + status)         │
│                                files/visits/{uuid}/*.jpg (photos)     │
│                                                                       │
│ UploadWorker (Step 9, extended)                                       │
│   1. pending visits ─► POST /visits (multipart) ─► uploaded / needs fix│
│   2. store sync if > 30 min                                           │
│   3. location points (unchanged)                                      │
└───────────────────────────────────────────────────────────────────────┘
```

| Decision | Choice | Why |
|---|---|---|
| Form state | One `@Serializable VisitDraft`, stored as JSON in Room, saved 300 ms after every change | One object = draft, offline queue item and upload source. No column-per-field migrations |
| One draft at a time | "New visit" with an open draft → **Resume / Discard** | An employee is in one store at a time |
| Navigation | `openVisit` uuid in `MainActivity` (state switch from Step 9) + step number inside the draft | Still no navigation library; the step survives process death because it lives in the draft |
| Camera | **System camera** (`ActivityResultContracts.TakePicture`) + stamp and compress in the app | No CameraX code or camera permission. Step 8.9 said CameraX; the system camera gives the same proof (stamp is added by the app) with ~150 fewer lines |
| Gallery | Android photo picker (`PickVisualMedia`) | No storage permission |
| Images | Coil 2 with disk cache, cache headers ignored | Product thumbnails work offline after first refresh |
| QR | ZXing `core` (encoder only) | 1 small library, no camera |
| New store offline | Saved in the visit **and** as a local store row with a negative id | Second visit before sync finds it (8.9a #3); server merges by phone |
| Upload | Same `UploadWorker`, visits first | One worker, one network constraint, one 401 path |
| Validation | Same rules as the server, pure Kotlin, unit-tested | Errors shown on the phone, offline, before submit; server 422 is the safety net |

---

## 10.2 Server tweaks (already applied to Steps 3 and 8)

| Change | Where | Why |
|---|---|---|
| `Customer` casts `lat/lng: float` | Step 3 models table | MySQL decimals come out as strings (`"22.5726000"`); the app expects JSON numbers |
| `store_photo` (index in `photos`) → saved as `customers.photo_path` if empty | Step 8 `VisitController` + payload | Step 8.3 lists a storefront photo but the API had no field for it |

---

## 10.3 Dependencies

Add to `gradle/libs.versions.toml` (known-good minimums; accept newer versions Android Studio suggests):

```toml
[versions]
# ...Step 9 versions...
coil = "2.7.0"
zxing = "3.5.3"
exifinterface = "1.3.7"
coroutinesPlayServices = "1.9.0"

[libraries]
# ...Step 9 libraries...
coil-compose = { module = "io.coil-kt:coil-compose", version.ref = "coil" }
zxing-core = { module = "com.google.zxing:core", version.ref = "zxing" }
androidx-exifinterface = { module = "androidx.exifinterface:exifinterface", version.ref = "exifinterface" }
coroutines-play-services = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-play-services", version.ref = "coroutinesPlayServices" }
androidx-compose-material-icons = { module = "androidx.compose.material:material-icons-core" }
```

`app/build.gradle.kts` → `dependencies { }`:

```kotlin
implementation(libs.coil.compose)
implementation(libs.zxing.core)
implementation(libs.androidx.exifinterface)
implementation(libs.coroutines.play.services)
implementation(libs.androidx.compose.material.icons)   // version from the Compose BOM
```

> Use `material-icons-core` only. For icons it lacks (`photo_camera`, `photo_library`, `storefront`), add Material Symbols as vector drawables (`res/drawable`) instead of the multi-MB `material-icons-extended`.

---

## 10.4 Manifest + FileProvider

The system camera and PDF viewers need a `content://` URI to our files.

`AndroidManifest.xml` → inside `<application>`:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.files"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
```

`res/xml/file_paths.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <cache-path name="camera" path="camera/" />
    <cache-path name="brochures" path="brochures/" />
</paths>
```

> **Do not add the `CAMERA` permission.** If the manifest declares it but the user hasn't granted it, Android blocks `ACTION_IMAGE_CAPTURE` with a `SecurityException`. Without it, the system camera app needs no permission from us.

---

## 10.5 API additions

`data/Api.kt` — add:

```kotlin
import kotlinx.serialization.json.JsonElement
import okhttp3.MultipartBody
import okhttp3.RequestBody
import retrofit2.http.Multipart
import retrofit2.http.Part
import retrofit2.http.Query

@Serializable
data class VisitOptions(                       // config/visits.php (Step 8.4); map order = display order
    val outcomes: Map<String, String> = emptyMap(),
    val notInterestedReasons: Map<String, String> = emptyMap(),
    val storeTypes: Map<String, String> = emptyMap(),
    val designations: Map<String, String> = emptyMap(),
    val paymentModes: Map<String, String> = emptyMap(),
    val maxPhotos: Int = 10,
)

@Serializable
data class ContactDto(val id: Long, val name: String, val phone: String, val email: String? = null, val designation: String? = null)

@Serializable
data class StoreDto(
    val id: Long, val name: String, val phone: String,
    val email: String? = null, val address: String? = null, val city: String? = null,
    val area: String? = null, val pincode: String? = null, val storeType: String? = null,
    val lat: Double? = null, val lng: Double? = null,
    val isActive: Boolean = true,
    val contacts: List<ContactDto> = emptyList(),
)

@Serializable data class SyncResponse(val serverTime: Long, val customers: List<StoreDto>)

@Serializable
data class ProductDto(
    val id: Long, val name: String,
    val sku: String? = null, val category: String? = null, val shortDescription: String? = null,
    val specs: JsonElement? = null,            // {"Weight": "2 kg"}; PHP sends [] when empty
    val images: List<String> = emptyList(),
    val brochureUrl: String? = null,
)

@Serializable data class ProductsResponse(val products: List<ProductDto>)
@Serializable data class VisitResult(val id: Long, val reviewUrl: String)
```

In `Profile`, replace `val visitOptions: JsonObject? = null` with:

```kotlin
val visitOptions: VisitOptions = VisitOptions(),
```

Add to `interface Api`:

```kotlin
@GET("customers/sync") suspend fun syncStores(@Query("since") since: Long?): Response<SyncResponse>
@GET("products") suspend fun products(): Response<ProductsResponse>

@Multipart @POST("visits")
suspend fun submitVisit(
    @Part("data") data: RequestBody,
    @Part photos: List<MultipartBody.Part>,
): Response<VisitResult>
```

In `createApi`, give photo uploads time on slow networks:

```kotlin
.writeTimeout(60, TimeUnit.SECONDS)
```

---

## 10.6 Room additions

`data/Db.kt` — add the entities and DAOs, then list them in `AppDb`:

```kotlin
import androidx.room.Transaction
import androidx.room.Upsert

@Entity(tableName = "stores", indices = [Index("phone"), Index("lat", "lng")])
data class StoreEntity(
    @PrimaryKey val id: Long,          // server id; < 0 = store created on this phone, not synced yet
    val name: String,
    val phone: String,
    val email: String?,
    val address: String?,
    val city: String?,
    val area: String?,
    val pincode: String?,
    val storeType: String?,
    val lat: Double?,
    val lng: Double?,
    val contactsJson: String,          // List<ContactDto>
)

@Dao
abstract class StoreDao {
    @Upsert abstract suspend fun upsert(stores: List<StoreEntity>)
    @Query("DELETE FROM stores WHERE id IN (:ids)") abstract suspend fun delete(ids: List<Long>)
    @Query("DELETE FROM stores WHERE id < 0 AND phone IN (:phones)") abstract suspend fun deleteLocal(phones: List<String>)
    @Query("DELETE FROM stores WHERE id > 0") abstract suspend fun deleteServer()
    @Query("DELETE FROM stores") abstract suspend fun deleteAll()

    @Query("SELECT * FROM stores WHERE lat BETWEEN :minLat AND :maxLat AND lng BETWEEN :minLng AND :maxLng")
    abstract suspend fun inBox(minLat: Double, maxLat: Double, minLng: Double, maxLng: Double): List<StoreEntity>

    @Query("SELECT * FROM stores WHERE name LIKE '%' || :q || '%' OR phone LIKE '%' || :q || '%' ORDER BY name LIMIT 50")
    abstract suspend fun search(q: String): List<StoreEntity>

    @Query("SELECT * FROM stores WHERE phone = :phone LIMIT 1")
    abstract suspend fun byPhone(phone: String): StoreEntity?

    /** One sync response. Chunks keep IN (...) under SQLite's 999-variable limit on old phones. */
    @Transaction
    open suspend fun applySync(full: Boolean, changed: List<StoreEntity>, removed: List<Long>) {
        if (full) deleteServer()
        changed.chunked(500).forEach { chunk ->
            deleteLocal(chunk.map { it.phone })  // phone-made store now exists on the server
            upsert(chunk)
        }
        removed.chunked(500).forEach { delete(it) }
    }
}

@Entity(tableName = "products")
data class ProductEntity(@PrimaryKey val id: Long, val sort: Int, val json: String) // json = ProductDto

@Dao
abstract class ProductDao {
    @Query("SELECT * FROM products ORDER BY sort") abstract suspend fun all(): List<ProductEntity>
    @Insert abstract suspend fun insertAll(products: List<ProductEntity>)
    @Query("DELETE FROM products") abstract suspend fun deleteAll()

    @Transaction
    open suspend fun replace(products: List<ProductEntity>) { deleteAll(); insertAll(products) }
}

@Entity(tableName = "visits", indices = [Index("employeeId", "status")])
data class VisitEntity(
    @PrimaryKey val uuid: String,
    val employeeId: Long,              // uploaded only while this employee is logged in (8.9a #12)
    val status: String,                // Status.*
    val storeName: String,
    val startedAt: Long,
    val draftJson: String,             // VisitDraft
    val error: String? = null,         // server message when "Needs fix"
    val serverId: Long? = null,
    val updatedAt: Long,
)

@Dao
interface VisitDao {
    @Upsert suspend fun save(visit: VisitEntity)
    @Query("SELECT * FROM visits WHERE uuid = :uuid") suspend fun get(uuid: String): VisitEntity?

    /** Auto-save. Never touches a report that was already submitted. */
    @Query("UPDATE visits SET draftJson = :json, storeName = :storeName WHERE uuid = :uuid AND status IN ('draft', 'needs_fix')")
    suspend fun saveDraft(uuid: String, json: String, storeName: String)

    @Query("SELECT * FROM visits WHERE employeeId = :employeeId AND status = 'draft' LIMIT 1")
    suspend fun draft(employeeId: Long): VisitEntity?

    @Query("SELECT * FROM visits WHERE employeeId = :employeeId AND status = 'pending' ORDER BY startedAt LIMIT 1")
    suspend fun nextPending(employeeId: Long): VisitEntity?

    @Query("SELECT * FROM visits WHERE employeeId = :employeeId AND status != 'draft' ORDER BY startedAt DESC LIMIT 30")
    fun recent(employeeId: Long): Flow<List<VisitEntity>>

    @Query("SELECT COUNT(*) FROM visits WHERE employeeId = :employeeId AND status = 'pending'")
    fun pendingCount(employeeId: Long): Flow<Int>

    @Query("SELECT COUNT(*) FROM visits WHERE status IN ('draft', 'pending', 'needs_fix')")
    suspend fun unfinishedTotal(): Int

    @Query("DELETE FROM visits WHERE uuid = :uuid") suspend fun delete(uuid: String)
    @Query("DELETE FROM visits WHERE status = 'uploaded' AND updatedAt < :before") suspend fun pruneUploaded(before: Long)
    @Query("DELETE FROM visits") suspend fun deleteAll()
}

@Database(
    entities = [LocationPoint::class, StoreEntity::class, ProductEntity::class, VisitEntity::class],
    version = 1,
    exportSchema = false,
)
abstract class AppDb : RoomDatabase() {
    abstract fun points(): PointDao
    abstract fun stores(): StoreDao
    abstract fun products(): ProductDao
    abstract fun visits(): VisitDao
}
```

> **Schema version:** the app isn't released yet, so keep `version = 1` and uninstall the dev build once. After the first release, every schema change needs `version + 1` and a `Migration`. Never use `fallbackToDestructiveMigration()`: it would delete unsent points and visits.

---

## 10.7 Catalog (store copy + products)

`data/Catalog.kt`:

```kotlin
package com.tracker.field.data

import android.content.Context
import androidx.core.content.edit
import coil.imageLoader
import coil.request.ImageRequest
import com.tracker.field.tracking.PointFilter
import kotlinx.coroutines.CancellationException
import kotlinx.serialization.builtins.ListSerializer
import kotlin.math.cos

/** null on network / HTTP / parse failure. Never swallows coroutine cancellation. */
inline fun <T> orNull(block: () -> T): T? =
    try { block() } catch (e: CancellationException) { throw e } catch (e: Exception) { null }

class Catalog(private val context: Context, private val api: Api, private val db: AppDb) {
    private val prefs = context.getSharedPreferences("catalog", Context.MODE_PRIVATE)

    /** 8.9a #1: full copy the first time, then only changes. false = offline / failed. */
    suspend fun syncStores(): Boolean {
        val since = prefs.getLong("since", 0).takeIf { it > 0 }
        val body = orNull { api.syncStores(since).body() } ?: return false
        val (active, inactive) = body.customers.partition { it.isActive }

        db.stores().applySync(full = since == null, changed = active.map { it.toEntity() }, removed = inactive.map { it.id })
        prefs.edit { putLong("since", body.serverTime); putLong("synced_at", System.currentTimeMillis()) }
        return true
    }

    fun syncDue() = System.currentTimeMillis() - prefs.getLong("synced_at", 0) > 30 * 60_000

    /** Replaces the cached product list and pre-downloads the first image of each (8.9a #5). */
    suspend fun refreshProducts(): Boolean {
        val products = orNull { api.products().body() }?.products ?: return false
        db.products().replace(products.mapIndexed { i, p ->
            ProductEntity(p.id, i, AppJson.encodeToString(ProductDto.serializer(), p))
        })
        products.mapNotNull { it.images.firstOrNull() }.forEach {
            context.imageLoader.enqueue(ImageRequest.Builder(context).data(it).build())
        }
        return true
    }

    suspend fun products(): List<ProductDto> =
        db.products().all().map { AppJson.decodeFromString(ProductDto.serializer(), it.json) }

    /** Stores within [radiusM] of a point, nearest first. Stores without a location only show up in search. */
    suspend fun nearby(lat: Double, lng: Double, radiusM: Double = 300.0): List<Pair<StoreEntity, Double>> {
        val dLat = radiusM / 111_195
        val dLng = dLat / cos(Math.toRadians(lat))
        return db.stores().inBox(lat - dLat, lat + dLat, lng - dLng, lng + dLng)
            .map { it to PointFilter.distanceM(lat, lng, it.lat!!, it.lng!!) }
            .filter { it.second <= radiusM }
            .sortedBy { it.second }
    }

    /** Logout: company data leaves the phone (Step 8.5 note). */
    suspend fun clear() {
        db.stores().deleteAll()
        db.products().deleteAll()
        prefs.edit { clear() }
    }

    private fun StoreDto.toEntity() = StoreEntity(
        id, name, phone, email, address, city, area, pincode, storeType, lat, lng,
        contactsJson = AppJson.encodeToString(ListSerializer(ContactDto.serializer()), contacts),
    )
}

fun StoreEntity.contacts(): List<ContactDto> =
    AppJson.decodeFromString(ListSerializer(ContactDto.serializer()), contactsJson)
```

> `ponytail:` stores inside the bounding box are loaded and then filtered by exact distance. Fine for thousands of stores; there's no spatial index on the phone.

### Container + Coil

`App.kt`:

```kotlin
class AppContainer(context: Context) {
    // ...Step 9 fields...
    val catalog = Catalog(context, api, db)
}

class App : Application(), ImageLoaderFactory {
    // ...Step 9 onCreate...

    // Image URLs change whenever an image changes (random file names), so cached copies never go stale.
    // Ignoring cache headers makes thumbnails show offline.
    override fun newImageLoader() = ImageLoader.Builder(this).respectCacheHeaders(false).build()
}
```

### When the catalog refreshes

| When | What |
|---|---|
| Login (after `session.signIn`) | `syncStores()` (full: `since` is empty) + `refreshProducts()` |
| App open (`MainActivity`, logged in) | `api.me()` → `saveProfile` (Step 9) + `syncStores()` + `refreshProducts()` |
| Pull-to-refresh on Home | Same as app open |
| Every upload run, if `syncDue()` (> 30 min) | `syncStores()` |
| After a visit with a new store uploads | `syncStores()` → local row replaced by the server store |

```kotlin
suspend fun refreshAll(c: AppContainer) {
    orNull { c.api.me().body() }?.let { c.session.saveProfile(it.employee) }
    c.catalog.syncStores()
    c.catalog.refreshProducts()
}
```

---

## 10.8 The draft

`visit/VisitDraft.kt` — the form, its rules and the upload payload. Pure Kotlin, no Android.

```kotlin
package com.tracker.field.visit

import kotlinx.serialization.Serializable

object Status {
    const val DRAFT = "draft"
    const val PENDING = "pending"        // submitted, waiting for upload
    const val NEEDS_FIX = "needs_fix"    // server said 422 → employee edits and resends
    const val UPLOADED = "uploaded"
}

@Serializable data class Fix(val lat: Double, val lng: Double, val accuracy: Float, val time: Long, val isMock: Boolean)

@Serializable
data class NewStore(
    val name: String = "", val phone: String = "", val email: String = "",
    val address: String = "", val city: String = "", val area: String = "", val pincode: String = "",
    val storeType: String? = null, val ownerName: String = "", val gstNumber: String = "",
)

@Serializable
data class ContactInput(val name: String = "", val phone: String = "", val email: String = "", val designation: String? = null)

/** Amount fields stay as typed text until upload, so "12." mid-typing is not lost. */
@Serializable
data class Line(val productId: Long, val productName: String, val quantity: String = "", val deal: String = "", val paid: String = "")

@Serializable
data class Photo(val file: String, val source: String, val takenAt: Long?, val lat: Double?, val lng: Double?, val storefront: Boolean = false)

@Serializable
data class VisitDraft(
    val uuid: String,
    val reviewToken: String,
    val step: Int = 0,                      // 0 store · 1 deal · 2 proof · 3 review
    // Step 1 — store
    val storeId: Long? = null,              // picked store (> 0 server, < 0 made on this phone)
    val storeName: String = "",
    val newStore: NewStore? = null,         // non-null → sent as `customer` (new or not yet synced)
    val storeRemarks: String = "",
    // Step 2 — deal
    val outcome: String? = null,
    val lines: List<Line> = emptyList(),
    val paymentMode: String? = null,
    val followUpOn: String? = null,         // yyyy-MM-dd
    val notInterestedReason: String? = null,
    val contactId: Long? = null,            // existing contact of the picked store
    val contact: ContactInput = ContactInput(),
    // Step 3 — proof
    val photos: List<Photo> = emptyList(),
    val notes: String = "",
    val rating: Int = 0,
    // automatic
    val startedAt: Long,
    val start: Fix? = null,
    val submittedAt: Long? = null,
    val end: Fix? = null,
    val clockSuspect: Boolean = false,
)

private val PHONE = Regex("^\\d{10,15}$")
private val EMAIL = Regex("^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$")
internal fun String.n() = trim().ifBlank { null }
private fun String.amount() = trim().toDoubleOrNull()

/** Same rules as the server (Step 8.3 / VisitController). Keys = field names shown under inputs. */
fun VisitDraft.errors(step: Int, maxPhotos: Int): Map<String, String> = buildMap {
    when (step) {
        0 -> {
            val s = newStore
            if (storeId == null && s == null) put("store", "Pick a store or add a new one.")
            if (s != null) {
                if (s.name.isBlank()) put("store.name", "Store name is required.")
                if (!PHONE.matches(s.phone.trim())) put("store.phone", "Enter a 10–15 digit phone number.")
                if (s.email.isNotBlank() && !EMAIL.matches(s.email.trim())) put("store.email", "Invalid email.")
                if (s.gstNumber.isNotBlank() && s.gstNumber.trim().length != 15) put("store.gstNumber", "GST number has 15 characters.")
            }
            if (storeRemarks.length > 2000) put("storeRemarks", "Max 2,000 characters.")
        }
        1 -> {
            when (outcome) {
                null -> put("outcome", "Select the visit outcome.")
                "order" -> {
                    if (lines.isEmpty()) put("lines", "Add at least one product.")
                    lines.forEachIndexed { i, l ->
                        val deal = l.deal.amount()
                        val paid = l.paid.amount()
                        if (deal == null || deal <= 0) put("lines.$i.deal", "Enter the deal amount.")
                        if (paid == null || paid < 0) put("lines.$i.paid", "Enter the paid amount (0 if nothing).")
                        else if (deal != null && paid > deal) put("lines.$i.paid", "Paid cannot be more than the deal.")
                    }
                    if (lines.sumOf { it.paid.amount() ?: 0.0 } > 0 && paymentMode == null) put("paymentMode", "Select cash or online.")
                }
                "follow_up" -> if (followUpOn == null) put("followUpOn", "Pick a follow-up date.")
                "not_interested" -> if (notInterestedReason == null) put("notInterestedReason", "Select a reason.")
            }
            // Contact: required for order / follow-up; optional for not interested; none for closed
            val c = contact
            val typed = c.name.isNotBlank() || c.phone.isNotBlank()
            if (outcome != "closed" && contactId == null && (outcome == "order" || outcome == "follow_up" || typed)) {
                if (c.name.isBlank()) put("contact.name", "Contact name is required.")
                if (!PHONE.matches(c.phone.trim())) put("contact.phone", "Enter a 10–15 digit phone number.")
                if (c.email.isNotBlank() && !EMAIL.matches(c.email.trim())) put("contact.email", "Invalid email.")
            }
        }
        2 -> {
            if (photos.none { it.source == "camera" }) put("photos", "Take at least one photo with the camera.")
            if (photos.size > maxPhotos) put("photos", "Max $maxPhotos photos.")
            if (outcome != "closed" && rating !in 1..5) put("rating", "Give a rating.")
            if (notes.length > 2000) put("notes", "Max 2,000 characters.")
        }
    }
}

fun VisitDraft.firstInvalidStep(maxPhotos: Int): Int? = (0..2).firstOrNull { errors(it, maxPhotos).isNotEmpty() }

// ── Upload payload (Step 8.5). No defaults → every field is encoded; nulls are dropped (explicitNulls = false).

@Serializable data class StorePayload(
    val name: String, val phone: String, val email: String?, val address: String?, val city: String?,
    val area: String?, val pincode: String?, val storeType: String?, val ownerName: String?, val gstNumber: String?,
)
@Serializable data class ContactPayload(val name: String, val phone: String, val email: String?, val designation: String?)
@Serializable data class ItemPayload(val productId: Long, val quantity: Double?, val dealAmount: Double?, val paidAmount: Double?)
@Serializable data class FixPayload(val lat: Double, val lng: Double, val accuracy: Float, val locationAt: Long)
@Serializable data class PhotoPayload(val source: String, val takenAt: Long?, val lat: Double?, val lng: Double?)

@Serializable
data class VisitPayload(
    val uuid: String,
    val reviewToken: String,
    val customerId: Long?,
    val customer: StorePayload?,
    val storeRemarks: String?,
    val storePhoto: Int?,
    val outcome: String,
    val notInterestedReason: String?,
    val followUpOn: String?,
    val contactId: Long?,
    val contact: ContactPayload?,
    val items: List<ItemPayload>,
    val paymentMode: String?,
    val notes: String?,
    val rating: Int?,
    val startedAt: Long,
    val start: FixPayload?,
    val submittedAt: Long,
    val lat: Double,
    val lng: Double,
    val accuracy: Float,
    val isMock: Boolean,
    val locationAt: Long,
    val clockSuspect: Boolean,
    val photos: List<PhotoPayload>,
)

/** Only fields that belong to the chosen outcome are sent (switching outcome keeps typed data in the draft). */
fun VisitDraft.toPayload(): VisitPayload {
    val end = checkNotNull(end) { "set on submit" }
    val order = outcome == "order"
    val items = if (order || outcome == "follow_up") lines.map {
        ItemPayload(
            productId = it.productId,
            quantity = it.quantity.amount(),
            dealAmount = if (order) it.deal.amount() else null,
            paidAmount = if (order) it.paid.amount() ?: 0.0 else null,
        )
    } else emptyList()
    val paid = items.sumOf { it.paidAmount ?: 0.0 }
    val sendContact = outcome != "closed" && contactId == null && contact.name.isNotBlank()

    return VisitPayload(
        uuid = uuid,
        reviewToken = reviewToken,
        customerId = if (newStore == null) storeId else null,
        customer = newStore?.let {
            StorePayload(it.name.trim(), it.phone.trim(), it.email.n(), it.address.n(), it.city.n(),
                it.area.n(), it.pincode.n(), it.storeType, it.ownerName.n(), it.gstNumber.n())
        },
        storeRemarks = storeRemarks.n(),
        storePhoto = if (newStore != null) photos.indexOfFirst { it.storefront }.takeIf { it >= 0 } else null,
        outcome = checkNotNull(outcome),
        notInterestedReason = notInterestedReason.takeIf { outcome == "not_interested" },
        followUpOn = followUpOn.takeIf { outcome == "follow_up" },
        contactId = contactId.takeIf { outcome != "closed" },
        contact = if (sendContact) ContactPayload(contact.name.trim(), contact.phone.trim(), contact.email.n(), contact.designation) else null,
        items = items,
        paymentMode = paymentMode.takeIf { order && paid > 0 },
        notes = notes.n(),
        rating = rating.takeIf { outcome != "closed" },
        startedAt = startedAt,
        start = start?.let { FixPayload(it.lat, it.lng, it.accuracy, it.time) },
        submittedAt = checkNotNull(submittedAt),
        lat = end.lat,
        lng = end.lng,
        accuracy = end.accuracy,
        isMock = end.isMock || start?.isMock == true,
        locationAt = end.time,
        clockSuspect = clockSuspect,
        photos = photos.map { PhotoPayload(it.source, it.takenAt, it.lat, it.lng) },
    )
}
```

`visit/VisitRepo.kt` — Room mapping + new / discard / submit:

```kotlin
package com.tracker.field.visit

import android.content.Context
import com.tracker.field.container
import com.tracker.field.data.AppJson
import com.tracker.field.data.StoreEntity
import com.tracker.field.data.VisitEntity
import com.tracker.field.tracking.UploadWorker
import java.util.UUID

fun VisitEntity.draft(): VisitDraft = AppJson.decodeFromString(VisitDraft.serializer(), draftJson)

fun VisitDraft.toEntity(employeeId: Long, status: String) = VisitEntity(
    uuid = uuid, employeeId = employeeId, status = status, storeName = storeName, startedAt = startedAt,
    draftJson = AppJson.encodeToString(VisitDraft.serializer(), this), updatedAt = System.currentTimeMillis(),
)

/** Form opened = visit start (time now; GPS fix is added by the screen when it arrives). */
suspend fun newVisit(context: Context): String {
    val c = context.container
    val d = VisitDraft(
        uuid = UUID.randomUUID().toString(),
        reviewToken = UUID.randomUUID().toString().replace("-", ""),   // 32 lowercase hex → QR works offline
        startedAt = c.timeKeeper.now(),
        clockSuspect = c.timeKeeper.clockSuspect(),
    )
    c.db.visits().save(d.toEntity(c.session.employeeId!!, Status.DRAFT))
    return d.uuid
}

suspend fun discardVisit(context: Context, uuid: String) {
    context.container.db.visits().delete(uuid)
    Photos.dir(context, uuid).deleteRecursively()
}

/**
 * Locks the report and queues it. null = no GPS fix at all (location switched off).
 * A "Needs fix" re-submit keeps the original time and place: the visit happened then and there.
 */
suspend fun submitVisit(context: Context, d: VisitDraft): VisitDraft? {
    val c = context.container
    val employeeId = c.session.employeeId ?: return null
    val first = d.submittedAt == null

    val done = if (!first) d else {
        val cap = capture(context, waitMs = 20_000)
        val fix = cap.fix ?: return null
        d.copy(submittedAt = cap.now, end = fix, clockSuspect = d.clockSuspect || cap.clockSuspect)
    }

    // 8.9a #2–3: make a new store findable for the next visit before it syncs
    val s = done.newStore
    if (first && s != null && done.storeId == null) {
        val end = done.end!!
        c.db.stores().upsert(listOf(StoreEntity(
            id = -System.currentTimeMillis(), name = s.name.trim(), phone = s.phone.trim(),
            email = s.email.n(), address = s.address.n(), city = s.city.n(), area = s.area.n(),
            pincode = s.pincode.n(), storeType = s.storeType, lat = end.lat, lng = end.lng, contactsJson = "[]",
        )))
    }

    c.db.visits().save(done.toEntity(employeeId, Status.PENDING))
    UploadWorker.enqueue(context)
    return done
}
```

> Picking a local store (`id < 0`) in Step 1 sets `storeId` **and** copies its fields into `newStore`, so the visit still sends the full `customer` object (8.5).

---

## 10.9 Location + time for a visit

`visit/Capture.kt`:

```kotlin
package com.tracker.field.visit

import android.annotation.SuppressLint
import android.content.Context
import android.location.Location
import android.os.Build
import android.os.SystemClock
import com.google.android.gms.location.CurrentLocationRequest
import com.google.android.gms.location.LocationServices
import com.google.android.gms.location.Priority
import com.google.android.gms.tasks.CancellationTokenSource
import com.tracker.field.container
import com.tracker.field.data.orNull
import kotlinx.coroutines.tasks.await

data class Capture(val fix: Fix?, val now: Long, val clockSuspect: Boolean)

/**
 * Best fix within [waitMs], else the last known fix with its real time (8.9a #6).
 * `now` = server-anchored time (Step 9.7); without an anchor, the GPS time of a fresh fix; last resort, phone clock.
 */
@SuppressLint("MissingPermission") // location permission is required before the app reaches Home (Step 9.14)
suspend fun capture(context: Context, waitMs: Long): Capture {
    val fused = LocationServices.getFusedLocationProviderClient(context)
    val request = CurrentLocationRequest.Builder()
        .setPriority(Priority.PRIORITY_HIGH_ACCURACY)
        .setDurationMillis(waitMs)
        .setMaxUpdateAgeMillis(30_000)            // fix from the last 30 s (e.g. tracking service) is fine
        .build()
    val cts = CancellationTokenSource()
    val loc = orNull { fused.getCurrentLocation(request, cts.token).await(cts) }
        ?: orNull { fused.lastLocation.await() }

    val tk = context.container.timeKeeper
    val gpsNow = loc?.let { l ->
        val ageMs = (SystemClock.elapsedRealtimeNanos() - l.elapsedRealtimeNanos) / 1_000_000
        if (ageMs < 60_000) l.time + ageMs else null
    }

    return Capture(
        fix = loc?.let { Fix(it.latitude, it.longitude, it.accuracy, it.time, it.mock()) },
        now = tk.trustedNow() ?: gpsNow ?: System.currentTimeMillis(),
        clockSuspect = tk.clockSuspect(),
    )
}

fun Location.mock(): Boolean = if (Build.VERSION.SDK_INT >= 31) isMock else @Suppress("DEPRECATION") isFromMockProvider
```

| Moment | Wait | Stored |
|---|---|---|
| Form opened | in background, up to 20 s | `startedAt` = `timeKeeper.now()` at open; `start` fix when it arrives (retried on reopen if missing) |
| Camera photo | up to 5 s | photo `takenAt`, `lat/lng` + stamp text |
| Submit | up to 20 s ("Getting location…") | `submittedAt`, `end`, `clockSuspect` |

---

## 10.10 Photos

`visit/Photos.kt`:

```kotlin
package com.tracker.field.visit

import android.content.Context
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Matrix
import android.graphics.Paint
import android.net.Uri
import androidx.core.content.FileProvider
import androidx.exifinterface.media.ExifInterface
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.File
import java.io.FileOutputStream
import java.time.Instant
import java.time.ZoneId
import java.time.format.DateTimeFormatter
import java.util.Locale
import kotlin.math.max
import kotlin.math.min
import kotlin.math.roundToInt

object Photos {
    private const val MAX_PX = 1600

    fun root(context: Context) = File(context.filesDir, "visits")
    fun dir(context: Context, uuid: String) = File(root(context), uuid).apply { mkdirs() }

    /** The system camera writes the full-size photo here (one at a time). */
    private fun cameraFile(context: Context) = File(context.cacheDir, "camera/capture.jpg").apply { parentFile?.mkdirs() }
    fun cameraUri(context: Context): Uri =
        FileProvider.getUriForFile(context, "${context.packageName}.files", cameraFile(context))

    /** Decode → upright → ≤ 1600 px → stamp (camera only) → JPEG 80 % (~300 KB). Drops EXIF (incl. GPS). */
    suspend fun save(context: Context, source: Uri, out: File, stamp: List<String>?) = withContext(Dispatchers.IO) {
        val cr = context.contentResolver
        val bounds = BitmapFactory.Options().apply { inJustDecodeBounds = true }
        cr.openInputStream(source)!!.use { BitmapFactory.decodeStream(it, null, bounds) }

        var sample = 1 // power-of-2 downsampling while decoding keeps memory low on 50 MP cameras
        while (max(bounds.outWidth, bounds.outHeight) / (sample * 2) >= MAX_PX) sample *= 2

        val raw = cr.openInputStream(source)!!.use {
            BitmapFactory.decodeStream(it, null, BitmapFactory.Options().apply { inSampleSize = sample })
        } ?: error("Not an image")
        val degrees = cr.openInputStream(source)!!.use { ExifInterface(it).rotationDegrees }

        val scale = min(1f, MAX_PX.toFloat() / max(raw.width, raw.height))
        val matrix = Matrix().apply { postScale(scale, scale); postRotate(degrees.toFloat()) }
        val upright = Bitmap.createBitmap(raw, 0, 0, raw.width, raw.height, matrix, true)
        val bmp = if (upright.isMutable) upright else upright.copy(Bitmap.Config.ARGB_8888, true)

        stamp?.let { draw(bmp, it) }
        FileOutputStream(out).use { bmp.compress(Bitmap.CompressFormat.JPEG, 80, it) }
    }

    fun stampLines(storeName: String, now: Long, fix: Fix?): List<String> = listOfNotNull(
        DateTimeFormatter.ofPattern("dd MMM yyyy, HH:mm", Locale.ENGLISH)
            .withZone(ZoneId.systemDefault()).format(Instant.ofEpochMilli(now)),
        fix?.let { "%.5f, %.5f  ±%d m".format(Locale.US, it.lat, it.lng, it.accuracy.roundToInt()) },
        storeName.ifBlank { null },
    )

    private fun draw(bmp: Bitmap, lines: List<String>) {
        val canvas = Canvas(bmp)
        val size = bmp.width / 32f
        val lineH = size * 1.35f
        val top = bmp.height - lineH * lines.size - size * 0.8f
        canvas.drawRect(0f, top, bmp.width.toFloat(), bmp.height.toFloat(), Paint().apply { color = 0x99000000.toInt() })
        val text = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.WHITE; textSize = size }
        lines.forEachIndexed { i, s -> canvas.drawText(s, size * 0.6f, top + lineH * (i + 1), text) }
    }
}

/** Processes a camera / gallery image into the visit folder. null = unreadable image. */
suspend fun addPhoto(context: Context, d: VisitDraft, uri: Uri, camera: Boolean, storefront: Boolean = false): Photo? {
    val cap = if (camera) capture(context, waitMs = 5_000) else null
    val name = "${java.util.UUID.randomUUID()}.jpg"
    val out = File(Photos.dir(context, d.uuid), name)
    return com.tracker.field.data.orNull {
        Photos.save(context, uri, out, stamp = cap?.let { Photos.stampLines(d.storeName, it.now, it.fix) })
        Photo(name, if (camera) "camera" else "gallery", cap?.now, cap?.fix?.lat, cap?.fix?.lng, storefront)
    }
}
```

In the screen:

```kotlin
var storefrontShot by rememberSaveable { mutableStateOf(false) }

val takePicture = rememberLauncherForActivityResult(ActivityResultContracts.TakePicture()) { ok ->
    val d = draft ?: return@rememberLauncherForActivityResult
    if (ok) scope.launch {
        addPhoto(context, d, Photos.cameraUri(context), camera = true, storefront = storefrontShot)
            ?.let { p -> update { it.copy(photos = it.photos + p) } }
            ?: snackbar.showSnackbar("Could not read the photo. Try again.")
    }
}
val pickImage = rememberLauncherForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
    val d = draft ?: return@rememberLauncherForActivityResult
    if (uri != null) scope.launch {
        addPhoto(context, d, uri, camera = false)?.let { p -> update { it.copy(photos = it.photos + p) } }
    }
}

// Camera button
storefrontShot = false; takePicture.launch(Photos.cameraUri(context))
// Gallery button
pickImage.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
```

Removing a photo: drop it from `photos` and delete its file.

> **Low-memory phones:** Android may kill the app while the camera is open. The draft (step included) is already in Room, `openVisit` is `rememberSaveable`, and the camera always writes to the same file. After the app comes back, the launcher still gets its result and the photo is added.

---

## 10.11 Screens

### `MainActivity` changes

```kotlin
setContent {
    TrackerTheme {
        val loggedIn by session.loggedIn.collectAsState(initial = session.token != null)
        val profile by session.profile.collectAsState(initial = null)
        val permissionsOk = rememberPermissionsOk()
        var openVisit by rememberSaveable { mutableStateOf<String?>(null) }

        LaunchedEffect(loggedIn) { if (loggedIn) refreshAll(container) }   // 10.7

        when {
            !loggedIn -> LoginScreen()
            profile?.mustChangePassword == true -> ChangePasswordScreen()
            !permissionsOk -> PermissionsScreen()
            openVisit != null -> VisitScreen(openVisit!!, onClose = { openVisit = null })
            else -> HomeScreen(onOpenVisit = { openVisit = it })
        }
    }
}
```

### Home additions

```
┌──────────────────────────────┐
│ Hi, Rahul             (RD)   │
│ ● On duty since 09:12        │
│ ⚠ 2 visits, 340 points       │  pending banner: visits + points
│   waiting · last sync 14:20  │
│ ┏━━━━━━ + New visit ━━━━━━━┓ │  primary (filled) button
│ ┏━━━━━━━ End duty ━━━━━━━━┓  │  tonal button
│                              │
│ Today's visits               │
│ Sharma Traders  14:05        │
│ Order · ₹12,400   ◷ Waiting  │  tap → QR again (7 days)
│ City Mart       12:40        │
│ Follow-up         ✓ Uploaded │
│ Gupta Stores    11:10        │
│ Order        ⚠ Needs fix     │  tap → opens the form
└──────────────────────────────┘
```

| Element | Behaviour |
|---|---|
| New visit | `visits().draft(employeeId)` exists → dialog "Resume visit to {store or 'new store'}?" **Resume** / **Discard** (confirm). Else `openVisit = newVisit(context)` |
| List | `visits().recent(employeeId)`; status chip **Waiting** (`pending`), **Uploaded**, **Needs fix** (error colour) |
| Tap row | Needs fix → `openVisit = uuid` · Waiting / Uploaded → QR screen if outcome ≠ closed and started < 7 days ago |
| Pull-to-refresh | `refreshAll()` + `UploadWorker.enqueue()` |
| Visits allowed off duty | Yes. The visit has its own GPS + time; tracking duty is separate |

### Sign out (replaces Step 9 version)

```kotlin
suspend fun signOut(context: Context): String? {
    val c = context.container
    if (c.db.points().pendingTotal() > 0 || c.db.visits().unfinishedTotal() > 0) {
        UploadWorker.enqueue(context)
        return "Some visits or location points are not uploaded yet. Connect to the internet, " +
            "finish or discard any draft, and fix reports marked “Needs fix”."
    }
    endDuty(context)
    runCatching { c.api.logout() }
    c.session.clearToken()
    // Company data leaves the phone (Step 8.5): store copy, products, visit history, photos
    c.db.visits().deleteAll()
    c.catalog.clear()
    Photos.root(context).deleteRecursively()
    return null
}
```

### `VisitScreen` skeleton

`ui/visit/VisitScreen.kt`:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun VisitScreen(uuid: String, onClose: () -> Unit) {
    val context = LocalContext.current
    val c = context.container
    val scope = rememberCoroutineScope()
    val snackbar = remember { SnackbarHostState() }
    val profile by c.session.profile.collectAsState(initial = null)
    val options = profile?.visitOptions ?: VisitOptions()

    var draft by remember { mutableStateOf<VisitDraft?>(null) }
    var serverError by remember { mutableStateOf<String?>(null) }
    var errors by remember { mutableStateOf(emptyMap<String, String>()) }
    var busy by remember { mutableStateOf(false) }
    var submitted by remember { mutableStateOf<VisitDraft?>(null) }
    val update: ((VisitDraft) -> VisitDraft) -> Unit = { f -> draft = draft?.let(f) }

    LaunchedEffect(uuid) {
        val row = c.db.visits().get(uuid)
        if (row == null || row.status !in setOf(Status.DRAFT, Status.NEEDS_FIX)) return@LaunchedEffect onClose()
        draft = row.draft()
        serverError = row.error
        if (draft?.start == null) capture(context, 20_000).fix?.let { fix -> update { it.copy(start = fix) } }
    }

    // Auto-save: each change restarts the effect → written 300 ms after the last edit
    LaunchedEffect(draft) {
        val d = draft ?: return@LaunchedEffect
        delay(300)
        c.db.visits().saveDraft(uuid, AppJson.encodeToString(VisitDraft.serializer(), d), d.storeName)
    }

    submitted?.let { v ->
        ReviewQrScreen(url = profile?.reviewBaseUrl.orEmpty() + v.reviewToken, storeName = v.storeName, onDone = onClose)
        return
    }
    val d = draft ?: return  // loading (a few ms)

    BackHandler { if (d.step > 0) update { it.copy(step = it.step - 1) } else onClose() }

    fun next() {
        errors = d.errors(d.step, options.maxPhotos)
        if (errors.isEmpty()) update { it.copy(step = it.step + 1) }
    }

    fun submit() = scope.launch {
        d.firstInvalidStep(options.maxPhotos)?.let { bad ->
            errors = d.errors(bad, options.maxPhotos)
            update { it.copy(step = bad) }
            return@launch
        }
        busy = true
        val saved = submitVisit(context, d)
        busy = false
        when {
            saved == null -> snackbar.showSnackbar("No location. Turn on location (GPS) and try again.")
            saved.outcome == "closed" || profile?.reviewBaseUrl == null -> onClose()   // no QR for closed shops
            else -> submitted = saved
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(if (d.step < 3) "Visit · step ${d.step + 1} of 3" else "Review") },
                navigationIcon = { IconButton(onClick = onClose) { Icon(Icons.Default.Close, "Close, keep as draft") } },
            )
        },
        bottomBar = {
            Row(Modifier.fillMaxWidth().navigationBarsPadding().padding(16.dp), horizontalArrangement = Arrangement.spacedBy(12.dp)) {
                if (d.step > 0) OutlinedButton(onClick = { update { it.copy(step = it.step - 1) } }, Modifier.weight(1f)) { Text("Back") }
                if (d.step < 3) Button(onClick = ::next, Modifier.weight(1f)) { Text("Next") }
                else Button(onClick = { submit() }, enabled = !busy, modifier = Modifier.weight(1f)) {
                    Text(if (busy) "Getting location…" else "Submit report")
                }
            }
        },
        snackbarHost = { SnackbarHost(snackbar) },
    ) { pad ->
        Column(Modifier.padding(pad).verticalScroll(rememberScrollState()).padding(16.dp)) {
            serverError?.let { NeedsFixBanner(it) }      // server's 422 messages, error container colours
            when (d.step) {
                0 -> StoreStep(d, errors, options, update, onStorefrontPhoto = { storefrontShot = true; takePicture.launch(Photos.cameraUri(context)) })
                1 -> DealStep(d, errors, options, update)
                2 -> ProofStep(d, errors, options, update, onCamera = { storefrontShot = false; takePicture.launch(Photos.cameraUri(context)) },
                        onGallery = { pickImage.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)) })
                else -> ReviewStep(d, options, onEdit = { step -> update { it.copy(step = step) } })
            }
        }
    }
}
```

The `takePicture` / `pickImage` launchers from 10.10 sit in this function before `submitted?.let`. Launchers must be registered on every composition, so keep them above any early `return`.

Every field shows `errors["…"]` as `supportingText` with `isError = true`. Keys match `VisitDraft.errors()`.

### Step 1 — Store

```
┌──────────────────────────────┐
│ ✕  Visit · step 1 of 3       │
│ 🔍 Search name or phone      │
│ NEARBY                       │  query empty: stores ≤ 300 m from start fix
│ Sharma Traders       45 m    │
│ 12 Park Street · 98111…      │
│ City Mart           210 m    │
│ ＋ New store                 │
├──────────────────────────────┤
│ Remarks about store          │  always visible, optional
└──────────────────────────────┘
```

| Element | Behaviour |
|---|---|
| Nearby | `catalog.nearby(start.lat, start.lng)`; while `start` is null: "Finding your location…" + search still works |
| Search | `stores().search(q)` after 2+ characters, 200 ms debounce |
| Pick store | `storeId = id`, `storeName = name`, `contactId = null`; if `id < 0` also copy fields into `newStore` (10.8 note). Shows a selected card with **Change** |
| New store | Form with the fields from Step 8.3 (store type and designation dropdowns from `options`). Sets `storeId = null`, `newStore = NewStore()` |
| Phone duplicate | When the phone has 10+ digits: `stores().byPhone(phone)` → card "This number belongs to **Sharma Traders** (Park Street). Use this store?" **Use store** picks it |
| Address prefill | Opening the new-store form with an empty address and a `start` fix → `reverseGeocode()` below; offline it leaves the fields empty (8.9a #4) |
| Storefront photo | New store only, optional: camera button → photo with `storefront = true` (appears in the Step 3 grid too, labelled "Storefront") |

```kotlin
/** Android Geocoder needs internet; returns null offline. */
suspend fun reverseGeocode(context: Context, lat: Double, lng: Double): android.location.Address? =
    withContext(Dispatchers.IO) {
        if (!Geocoder.isPresent()) return@withContext null
        orNull { @Suppress("DEPRECATION") Geocoder(context).getFromLocation(lat, lng, 1)?.firstOrNull() }
    }

// fill: address = getAddressLine(0), city = locality ?: subAdminArea, area = subLocality, pincode = postalCode
```

### Step 2 — Deal

```
┌──────────────────────────────┐
│ Outcome                      │
│ (●) Order / deal             │  radio cards, labels from options.outcomes
│ ( ) Interested – follow up   │
│ ( ) Not interested           │
│ ( ) Shop closed              │
│ PRODUCTS                     │
│ Widget Pro               ✕   │
│ Qty [10]  Deal ₹[10,000]     │
│ Paid ₹[4,000]  Pending ₹6,000│  pending computed, read-only
│ ＋ Add product               │
│ Total ₹12,400 · Paid ₹4,400  │
│ Payment  [Cash] [Online]     │  only when paid > 0
│ CONTACT PERSON               │
│ (●) Ravi Sharma · Owner      │  store's saved contacts
│ ( ) New person               │
└──────────────────────────────┘
```

| Outcome | Shows |
|---|---|
| Order | Product lines (qty, deal, paid, pending), totals, payment mode chips when paid > 0, contact (required) |
| Follow-up | Products of interest (qty only), follow-up date (`DatePickerDialog`, today or later → `yyyy-MM-dd`), contact (required) |
| Not interested | Reason chips (`options.notInterestedReasons`), contact (optional) |
| Shop closed | Nothing else |

| Element | Behaviour |
|---|---|
| Amount fields | `KeyboardType.Decimal`; stored as typed text; shown with `₹` prefix |
| Totals | `NumberFormat.getCurrencyInstance(Locale("en", "IN"))` → ₹12,400 |
| Switching outcome | Keeps typed lines; `toPayload()` sends only what the outcome uses |
| Contact | Saved contacts = `stores().…contacts()` of the picked store (none for new stores) → `contactId`; **New person** → name, phone, email, designation |

**Product picker** (modal bottom sheet, from `catalog.products()`):

| Element | Behaviour |
|---|---|
| List | Search box + category filter chips; rows: 56 dp thumbnail (`AsyncImage`), name, category, short description. **No price** |
| Tap row | Adds a `Line(productId, name)` and closes |
| ⓘ on row | Detail sheet: image pager, specs table (when `specs` is a JSON object), **Brochure** button, **Add** |
| Empty cache | "Products not downloaded yet. Connect to the internet and pull to refresh on Home." |

```kotlin
/** 8.9a #5: download on first open, then from cache. Returns an error message or null. */
suspend fun openBrochure(context: Context, url: String): String? {
    val file = File(context.cacheDir, "brochures/${url.hashCode().toUInt()}.pdf")
    if (!file.exists()) {
        val ok = withContext(Dispatchers.IO) {
            orNull {
                file.parentFile!!.mkdirs()
                val part = File(file.path + ".part")
                URL(url).openConnection().apply { connectTimeout = 15_000; readTimeout = 30_000 }
                    .getInputStream().use { input -> part.outputStream().use { input.copyTo(it) } }
                part.renameTo(file)
            }
        }
        if (ok != true) return "Brochure not available offline."
    }
    val uri = FileProvider.getUriForFile(context, "${context.packageName}.files", file)
    return try {
        context.startActivity(Intent(Intent.ACTION_VIEW).setDataAndType(uri, "application/pdf")
            .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION))
        null
    } catch (e: ActivityNotFoundException) {
        "No PDF viewer installed."
    }
}
```

> `ponytail:` brochures download on first open only. Pre-download on Wi-Fi if employees often open them offline.

### Step 3 — Proof

```
┌──────────────────────────────┐
│ PHOTOS  2/10                 │
│ ┌────┐ ┌────┐ ┌ ─ ─ ┐        │  grid 3 columns, ✕ to remove
│ │ 📷 │ │GALL│ │  +  │        │  "Gallery" / "Storefront" badge
│ └────┘ └────┘ └ ─ ─ ┘        │
│ [📷 Camera]   [🖼 Gallery]    │  camera = filled, gallery = outlined
│ Notes                        │
│ Rating   ★ ★ ★ ★ ☆           │  hidden for Shop closed
└──────────────────────────────┘
```

| Element | Behaviour |
|---|---|
| Camera / Gallery | 10.10. Buttons disabled at `options.maxPhotos` |
| Thumbnails | `AsyncImage(File(Photos.dir(…), photo.file))` |
| Rating | `StarRating` below; whole stars only |

```kotlin
@Composable
fun StarRating(value: Int, onChange: (Int) -> Unit) {
    Row(Modifier.selectableGroup()) {
        for (i in 1..5) {
            IconButton(                                   // 48 dp touch target
                onClick = { onChange(i) },
                modifier = Modifier.semantics {
                    contentDescription = "$i star" + if (i > 1) "s" else ""
                    selected = i == value
                },
            ) {
                Icon(
                    Icons.Filled.Star, contentDescription = null, modifier = Modifier.size(36.dp),
                    tint = if (i <= value) Color(0xFFD99A32) else MaterialTheme.colorScheme.outlineVariant, // star token (review page)
                )
            }
        }
    }
}
```

### Review

Read-only summary cards: **Store** (name, phone, new-store badge, remarks), **Deal** (outcome, lines with qty / deal / paid / pending, totals, payment mode or follow-up date or reason, contact), **Proof** (photo strip, notes, stars). Each card has **Edit** → that step. Bottom button: **Submit report**.

### QR screen

Full screen instead of a dialog: easier to scan, and the screen can be set to full brightness.

`ui/visit/ReviewQrScreen.kt`:

```kotlin
@Composable
fun ReviewQrScreen(url: String, storeName: String, onDone: () -> Unit) {
    val activity = LocalContext.current as Activity
    val qr = remember(url) { qrBitmap(url).asImageBitmap() }

    DisposableEffect(Unit) { // full brightness while shown
        val window = activity.window
        val old = window.attributes.screenBrightness
        window.attributes = window.attributes.apply { screenBrightness = 1f }
        onDispose { window.attributes = window.attributes.apply { screenBrightness = old } }
    }
    BackHandler(onBack = onDone)

    Column(
        Modifier.fillMaxSize().background(Color.White).systemBarsPadding().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        Text("Report saved", style = MaterialTheme.typography.titleMedium, color = Color(0xFF4B5563))
        Text("Ask $storeName to scan", style = MaterialTheme.typography.headlineSmall, color = Color(0xFF111827), textAlign = TextAlign.Center)
        Spacer(Modifier.height(24.dp))
        Image(qr, contentDescription = "QR code for the store's review form", modifier = Modifier.size(280.dp))
        Spacer(Modifier.height(16.dp))
        Text("Opens a short review form on their phone. Works even if you are offline.",
            color = Color(0xFF4B5563), textAlign = TextAlign.Center)
        Spacer(Modifier.height(32.dp))
        Button(onClick = onDone, modifier = Modifier.fillMaxWidth().height(48.dp)) { Text("Done") }
    }
}

fun qrBitmap(text: String, size: Int = 720): Bitmap {
    val m = QRCodeWriter().encode(text, BarcodeFormat.QR_CODE, size, size, mapOf(EncodeHintType.MARGIN to 1))
    val px = IntArray(size * size) { if (m[it % size, it / size]) android.graphics.Color.BLACK else android.graphics.Color.WHITE }
    return Bitmap.createBitmap(px, size, size, Bitmap.Config.ARGB_8888)
}
```

The QR screen always has a white background, even in dark mode, because scanners need dark-on-light.

---

## 10.12 Upload

`visit/VisitUpload.kt`:

```kotlin
package com.tracker.field.visit

import android.annotation.SuppressLint
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.work.ListenableWorker
import com.tracker.field.App
import com.tracker.field.MainActivity
import com.tracker.field.R
import com.tracker.field.container
import com.tracker.field.data.AppJson
import com.tracker.field.data.orNull
import com.tracker.field.tracking.TrackingService
import kotlinx.serialization.json.jsonArray
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.jsonPrimitive
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.MultipartBody
import okhttp3.RequestBody.Companion.asRequestBody
import okhttp3.RequestBody.Companion.toRequestBody
import retrofit2.Response
import java.io.File
import java.io.IOException

/** Uploads this employee's pending visits, oldest first. null = done, carry on; else the worker result. */
suspend fun uploadVisits(context: Context, employeeId: Long): ListenableWorker.Result? {
    val c = context.container
    val dao = c.db.visits()
    dao.pruneUploaded(System.currentTimeMillis() - 30L * 24 * 3600_000)

    while (true) {
        val visit = dao.nextPending(employeeId) ?: return null
        val draft = visit.draft()
        val files = draft.photos.map { File(Photos.dir(context, draft.uuid), it.file) }

        if (files.any { !it.exists() }) { // app data partly cleared: never uploadable as is
            dao.save(visit.copy(status = Status.NEEDS_FIX, error = "A photo is missing. Remove it and take it again."))
            continue
        }

        val data = AppJson.encodeToString(VisitPayload.serializer(), draft.toPayload())
            .toRequestBody("text/plain".toMediaType())
        val parts = files.map {
            MultipartBody.Part.createFormData("photo_files[]", it.name, it.asRequestBody("image/jpeg".toMediaType()))
        }

        val res = try {
            c.api.submitVisit(data, parts)
        } catch (e: IOException) {
            return ListenableWorker.Result.retry()
        }

        when {
            res.isSuccessful -> { // 201 new, 200 already saved (same uuid)
                dao.save(visit.copy(status = Status.UPLOADED, serverId = res.body()?.id, error = null,
                    updatedAt = System.currentTimeMillis()))
                Photos.dir(context, draft.uuid).deleteRecursively()
                if (draft.newStore != null) c.catalog.syncStores() // get the new store's server id (8.9a #2)
            }
            res.code() == 401 -> {
                c.session.clearToken()
                TrackingService.stop(context)
                return ListenableWorker.Result.success()
            }
            res.code() == 408 || res.code() == 429 || res.code() >= 500 -> return ListenableWorker.Result.retry()
            else -> { // 422 / 413 …: never accepted as is → employee fixes it (8.9a #10, never deleted)
                dao.save(visit.copy(status = Status.NEEDS_FIX, error = errorText(res), updatedAt = System.currentTimeMillis()))
                notifyNeedsFix(context, visit.storeName)
            }
        }
    }
}

/** Laravel 422 body: {"message": "...", "errors": {"field": ["msg", ...]}} */
private fun errorText(res: Response<*>): String {
    val body = orNull { res.errorBody()?.string() }.orEmpty()
    return orNull {
        AppJson.parseToJsonElement(body).jsonObject["errors"]!!.jsonObject.values
            .flatMap { it.jsonArray.map { m -> m.jsonPrimitive.content } }
            .joinToString("\n")
    } ?: "The server rejected this report (HTTP ${res.code()}). Contact your admin."
}

@SuppressLint("MissingPermission") // POST_NOTIFICATIONS requested in onboarding
private fun notifyNeedsFix(context: Context, storeName: String) {
    NotificationManagerCompat.from(context).notify(
        storeName.hashCode(),
        NotificationCompat.Builder(context, App.CHANNEL_DUTY)
            .setSmallIcon(R.drawable.ic_stat_tracking)
            .setContentTitle("Visit report needs a fix")
            .setContentText("$storeName — open the app to correct and resend it.")
            .setAutoCancel(true)
            .setContentIntent(PendingIntent.getActivity(context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE))
            .build(),
    )
}
```

`tracking/UploadWorker.kt` — move the Step 9 `while (true)` loop unchanged into `private suspend fun uploadPoints(c: AppContainer, employeeId: Long): Result`, then:

```kotlin
override suspend fun doWork(): Result {
    val c = applicationContext.container
    val employeeId = c.session.employeeId ?: return Result.success()
    if (c.session.token == null) return Result.success() // revoked: keep data for the same employee

    uploadVisits(applicationContext, employeeId)?.let { return it } // reports first: few, important
    if (c.catalog.syncDue()) c.catalog.syncStores()
    return uploadPoints(c, employeeId)
}
```

| Response | Visit becomes | Photos on phone |
|---|---|---|
| 201 / 200 | Uploaded (kept 30 days for the list / QR) | Deleted |
| 422, 413, other 4xx | Needs fix + notification; editable again, same `uuid` | Kept |
| 401 | Pending (token cleared, tracking stopped) | Kept |
| No network, 408, 429, 5xx | Pending, WorkManager retries with backoff | Kept |

Resending after "Needs fix" keeps the original `submittedAt` and GPS (10.8 `submitVisit`), so a report fixed at home is not flagged as far from the store.

> `ponytail:` submit enqueues with `KEEP`. If an upload run is already busy with location points, the new visit goes in the next run (≤ 3 min on duty, ≤ 15 min off duty). The QR doesn't wait for the upload, so this delay costs nothing.

---

## 10.13 Tests

### Unit — `app/src/test/java/com/tracker/field/visit/VisitDraftTest.kt`

```kotlin
package com.tracker.field.visit

import com.tracker.field.data.AppJson
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

class VisitDraftTest {
    private fun order() = VisitDraft(
        uuid = "u1", reviewToken = "t1", startedAt = 1_000,
        storeId = 5, storeName = "City Mart",
        outcome = "order",
        lines = listOf(Line(4, "Widget", quantity = "10", deal = "10000", paid = "4000")),
        paymentMode = "cash",
        contact = ContactInput(name = "Ravi", phone = "9822222222"),
        photos = listOf(Photo("1.jpg", "camera", 2_000, 22.5, 88.3)),
        rating = 4,
        submittedAt = 3_000, end = Fix(22.5, 88.3, 8f, 2_900, isMock = false),
    )

    private fun VisitDraft.all() = (0..2).flatMap { errors(it, 10).keys }

    @Test fun validOrderHasNoErrors() {
        assertEquals(emptyList<String>(), order().all())
    }

    @Test fun paidAboveDealAndMissingPaymentMode() {
        val e = order().copy(lines = listOf(Line(4, "W", deal = "100", paid = "200")), paymentMode = null).errors(1, 10)
        assertTrue("lines.0.paid" in e)
        assertTrue("paymentMode" in e)
    }

    @Test fun outcomeRules() {
        assertTrue("followUpOn" in order().copy(outcome = "follow_up").errors(1, 10))
        assertTrue("notInterestedReason" in order().copy(outcome = "not_interested").errors(1, 10))
        val closed = order().copy(outcome = "closed", rating = 0, contact = ContactInput(), lines = emptyList())
        assertEquals(emptyList<String>(), closed.all())
    }

    @Test fun needsACameraPhoto() {
        val galleryOnly = order().copy(photos = listOf(Photo("1.jpg", "gallery", null, null, null)))
        assertTrue("photos" in galleryOnly.errors(2, 10))
    }

    @Test fun followUpPayloadDropsAmountsAndSendsNewStore() {
        val p = order().copy(
            outcome = "follow_up", followUpOn = "2026-12-10",
            storeId = null, newStore = NewStore(name = "New Shop", phone = "9811111111", email = " "),
        ).toPayload()

        assertNull(p.items.single().dealAmount)
        assertNull(p.paymentMode)
        assertNull(p.customerId)
        assertNull(p.customer!!.email)

        val json = AppJson.encodeToString(VisitPayload.serializer(), p)
        assertTrue("\"follow_up_on\":\"2026-12-10\"" in json)
        assertTrue("\"review_token\":\"t1\"" in json)
        assertFalse("customer_id" in json)
    }

    @Test fun closedPayloadHasNoRatingContactOrItems() {
        val p = order().copy(outcome = "closed").toPayload()
        assertNull(p.rating)
        assertNull(p.contact)
        assertTrue(p.items.isEmpty())
    }
}
```

```bash
./gradlew testDebugUnitTest      # PointFilterTest + VisitDraftTest
```

### Against the local server

| Test | Expected |
|---|---|
| Login | Stores and products appear (Room inspector: `stores`, `products`) |
| Order visit to an existing store, online | `visits` row on server, 2 items, photo stamped (open it in admin), QR opens `/r/{token}` |
| Same flow in airplane mode | Draft → Waiting; QR still shows and scans (store uses own internet); upload after network returns |
| New store offline, then a 2nd visit to it before sync | 2nd visit finds it in Nearby; server has **one** store with 2 visits |
| Kill app mid-form (swipe away) | "Resume visit to …" on New visit, step and fields kept |
| Low-memory camera: Developer options → "Don't keep activities" → take photo | Photo added after return |
| Deactivate a product in admin, submit an order with it from cache | Needs fix + notification; remove line → resend → Uploaded, same `uuid` |
| Submit twice quickly / kill during upload | Server has one visit (`uuid` idempotency) |
| Mock location app on | Visit `is_mock = true`, alert raised |
| Phone clock set 1 h ahead, no network | Visit `clock_suspect = true` after upload |
| Sign out with a Waiting visit | Blocked with message |
| Brochure online, then offline | Opens both times (cached) |

---

## 10.14 Not covered (later)

| Item | Where |
|---|---|
| Store's last 3 visits card in Step 1 (`GET /customers/{id}`, online only) | Add when asked |
| Assigned enquiries → visit (`enquiry_id`) | Enquiries step |
| Admin editing a submitted visit | Admin (Step 8.2: view only for now) |
| Visit pins on the employee's own map | Not planned (no map in the employee app) |
| Release: Play Data safety form (photos, location, contacts of stores) | Release |

---

## 10.15 Done when

- [ ] Dependencies, FileProvider, Room entities added; dev build reinstalled
- [ ] Store copy syncs at login and on changes; products cached with thumbnails
- [ ] 3-step form + review: validation matches the server, auto-saves, resumes after app kill
- [ ] Camera photos stamped (date, time, GPS, store), ≤ 1600 px; gallery photos labelled
- [ ] Submit works offline; QR shown (not for Shop closed) and scannable
- [ ] Upload: 201/200 → Uploaded, 422 → Needs fix (fix + resend works), 401 → login with data kept
- [ ] New store offline + second visit → one store on the server
- [ ] Sign out blocked while anything is unfinished; data cleared after sign out
- [ ] `VisitDraftTest` passes; manual tests in 10.13 pass on a real phone
