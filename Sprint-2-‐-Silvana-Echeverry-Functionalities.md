# Dinoapp - Silvana Echeverry Features 

This document describes the implementation narrative for:

-  BQ Type 2 analytics and home personalization
-  Camera-based item upload

---

## BQ Type 2 Analytics and Home Personalization

### Analytics Functionality: Type 2 Question (Q4)

**Question answered**

Which product categories are most viewed or purchased by users from each academic program?

### What makes it a Type 2 analytics functionality

This functionality answers a descriptive/aggregated analytics question by combining behavioral events with user academic program information.

With the answer to this question, the system can provide recommendations to users.

### Context/data signals used

- `listing_viewed` events
- `purchase_completed` events
- user academic program (`major`) from user profile
- listing category from the listing involved in the event

### End-to-end flow

### A) Where data is captured

**File**

- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

**Key flow in that file**

Backend emits analytics events during real business operations, especially:

- when a user opens a listing: `listing_viewed`
- when a purchase is completed: `purchase_completed`

These events are emitted from backend service methods, not only from the client.

**Why this matters**

Capture is more reliable because it happens in transactional backend flows:

- listing detail read
- purchase confirmation/completion

The backend also enriches each event with:

- current user major
- listing category

This means the event already carries the dimensions needed to answer Q4.

### B) Event ingestion and enrichment

**Files**

- `ISIS3510_G14_BACKEND/app/api/routes.py`
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

**Key flow**

Client analytics can also be posted to:

- `POST /v1/events`

Inside backend service logic, `_track_analytics_event(...)` and `ingest_analytics_events(...)` send telemetry to analytics storage.

Before writing the event, backend resolves:

- current user profile
- current role
- current academic program (`major`)
- current category

This means Q4 does not depend only on raw frontend telemetry. The backend is responsible for attaching academic context.

### C) Analytics writer / persistence layer

**File**

- `ISIS3510_G14_BACKEND/app/analytics/bigquery_writer.py`

**What happens**

`BigQueryAnalyticsWriter.track(...)` writes each event into the BigQuery events table with fields such as:

- `event_name`
- `user_id`
- `major`
- `category`
- `listing_id`
- `purchase_id`
- `event_timestamp`

This creates the raw event stream used later for analytics views.

**Relevant event names for Q4**

- `listing_viewed`
- `resources_viewed`
- `purchase_completed`

### D) BigQuery transformation layer

**File**

- `ISIS3510_G14_BACKEND/app/analytics/bigquery_writer.py`

**View used**

- `vw_program_category_views_purchases`

**What the view does**

The view:

- groups events by academic program and category
- counts how many times a category was viewed
- counts how many purchases were completed
- normalizes labels so output is cleaner

**Logic**

- `major` becomes `academic_program`
- `category` is normalized for reporting
- `COUNTIF(...)` computes:
  - views
  - purchases

This is the core analytics computation for Q4.

### E) Backend bootstrap of analytics resources

**File**

- `ISIS3510_G14_BACKEND/app/analytics/bigquery_writer.py`

**What happens**

When analytics bootstrap is enabled, backend automatically:

- creates dataset if needed
- creates/ensures the events table
- recreates analytics views including:
  - `vw_program_category_views_purchases`

This ensures the analytical question can be answered without manual SQL execution every time.

### F) Dashboard visualization

**File**

- `ISIS_3510_G14_AnalyticsEngine/app/questions/[slug]/page.tsx`

**Route**

- `/questions/q4-category-preference-by-program`

**What happens**

The dashboard runs a query against:

- `vw_program_category_views_purchases`

Then it renders a table with:

- Program
- Category
- Views
- Purchases

The UI also explains that legacy activity without saved academic program may appear as `Unknown`.

### G) Source of academic program data

**Files**

- `dinoapp/dinoapp/lib/features/auth/presentation/register_page.dart`
- `dinoapp/dinoapp/lib/features/auth/data/repositories_impl/auth_repository_impl.dart`
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

**What happens**

During registration, the app asks for academic program.
That value is sent through bootstrap/profile creation.
Backend stores it in user profile as `major`.
Later, when users view or buy listings, backend includes that major in analytics events.

This is what makes Q4 grouping by academic program possible.

### Where data is captured (summary)

Backend event hooks emit:

- `listing_viewed`
- `purchase_completed`

Backend enriches each event with:

- user profile major
- listing category

### When it is sent

During backend business operations in transactional server context:

- when a listing is viewed
- when a purchase is completed

Optionally through `POST /v1/events` for client telemetry.

### How it is processed

BigQuery view:

- `vw_program_category_views_purchases`

The view:

- groups by `academic_program + category`
- counts views
- counts purchases

### Where it is visualized

**Dashboard route**

- `/questions/q4-category-preference-by-program`

Shown as a table with:

- Program
- Category
- Views
- Purchases

### App personalization usage

The same Q4 result is also usable operationally: backend can read top categories for a user's academic program and recommend listings accordingly in the app.

In the app, this is exposed as a recommendation area (for example, a "featured for you" style section).

### Why this satisfies the requirement

This feature satisfies Type 2 analytics because it:

- captures real behavioral events,
- enriches them with academic context,
- aggregates them in BigQuery,
- visualizes the result in a dedicated analytics question,
- and reuses the output for recommendation/personalization.

---

## Sensor-Based Functionality: Camera Capture for Listing Photos

### What makes it sensor-based

This functionality uses the phone camera sensor to capture a live image and attach it to a marketplace listing.

### Sensor signals used

- live image captured from the device camera
- camera permission granted by the OS
- image bytes returned by the native camera flow

### End-to-end flow

### A) Frontend - invoke camera and capture image

**File**

- `dinoapp/dinoapp/lib/features/resources/presentation/resource_editor_page.dart`

**Key flow in that file**

- The listing creation screen creates an `ImagePicker` instance.
- When user taps the photo tile, `_captureAndUploadPhoto()` is called.
- The app invokes:
  - `pickImage(source: ImageSource.camera, imageQuality: 85, maxWidth: 1600)`
- This opens native camera UI and uses the phone camera sensor.
- If user accepts the shot, Flutter reads image bytes with `file.readAsBytes()`.
- Bytes are sent to `mediaController.uploadCapturedPhoto(...)`.
- On success, the image is added to editor state and shown as preview.

This means listing editor behavior depends directly on live sensor input.

### B) Frontend state/application orchestration

**File**

- `dinoapp/dinoapp/lib/features/media/presentation/media_controller.dart`

**Key flow in that file**

`uploadCapturedPhoto(...)` orchestrates the full upload pipeline:

- request upload grant from backend
- upload raw image bytes
- mark media as completed/uploaded

On success, controller updates Riverpod state with uploaded `MediaAsset`.
The editor reacts and displays the photo.

### C) Domain/use-case layer

**Files**

- `dinoapp/dinoapp/lib/features/media/domain/usecases/request_media_upload.dart`
- `dinoapp/dinoapp/lib/features/media/domain/usecases/upload_media_binary.dart`
- `dinoapp/dinoapp/lib/features/media/domain/usecases/complete_media_upload.dart`

**What they do**

- `RequestMediaUpload` asks backend for media slot and upload URL.
- `UploadMediaBinary` sends captured bytes.
- `CompleteMediaUpload` confirms upload so asset becomes usable by listing.

This keeps operation intent separate from UI and transport details.

### D) Repository + remote call

**Files**

- `dinoapp/dinoapp/lib/features/media/domain/repositories/media_repository.dart`
- `dinoapp/dinoapp/lib/features/media/data/repositories_impl/media_repository_impl.dart`
- `dinoapp/dinoapp/lib/features/media/data/datasources/media_remote_data_source.dart`

**What happens**

Repository defines media upload contract.
Implementation coordinates cache + remote datasource.
Remote datasource performs three backend calls:

- `POST /v1/media/uploads`
- `PUT /v1/media/{id}/content`
- `POST /v1/media/{id}/complete`

Captured camera image is transformed from local bytes into persisted media asset linked to listing flow.

### E) Backend API endpoints

**File**

- `ISIS3510_G14_BACKEND/app/api/routes.py`

**Endpoints involved**

- `POST /v1/media/uploads`
- `PUT /v1/media/{media_id}/content`
- `POST /v1/media/{media_id}/complete`
- `GET /v1/media/{media_id}/content`

**Inputs**

- file metadata:
  - filename
  - content type
  - size
  - optional listing id
- binary image payload for upload
- completion payload with final size

This API design makes media pipeline explicit and supports camera-originated images.

### F) Backend service logic

**File**

- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

**Methods**

- `request_media_upload(...)`
- `upload_media_binary(...)`
- `complete_media_upload(...)`
- `get_media_content(...)`

**Logic**

- Create `MediaAsset` in pending state.
- Build storage path for image.
- Accept uploaded binary bytes and write to storage.
- Mark asset as uploaded.
- Generate download URL.
- Return media metadata so frontend can preview and publish listing.

This is core backend logic that turns a camera shot into a reusable listing photo.

### G) Platform permission/configuration

**Files**

- `dinoapp/dinoapp/android/app/src/main/AndroidManifest.xml`
- `dinoapp/dinoapp/ios/Runner/Info.plist`

**What was added**

- iOS usage description: `NSCameraUsageDescription`

Mobile camera access must be explicitly declared to the OS.

### Why this satisfies the requirement

This feature uses a real phone sensor (camera) to produce behavior that would not exist without device hardware access:

- user opens device camera
- captures a real-world image
- app reads resulting image bytes
- image is uploaded and attached to listing
- listing preview and publish flow change based on that captured sensor data


