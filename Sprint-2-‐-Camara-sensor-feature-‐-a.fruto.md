# Sensor-Based Functionality: Camera Capture for Listing Photos

## What makes it sensor-based
This functionality uses the phone’s **camera sensor** to capture a live image and attach it to a marketplace listing.

### Sensor signals used
- live image captured from the **device camera**
- camera permission granted by the OS
- image bytes returned by the native camera flow


## End-to-end flow

### A) Frontend - invoke camera and capture image
**File**  
`dinoapp/dinoapp/lib/features/resources/presentation/resource_editor_page.dart`

### Key flow in that file
- The listing creation screen creates an `ImagePicker` instance.
- When the user taps the photo tile, `_captureAndUploadPhoto()` is called.
- The app invokes:
  - `pickImage(source: ImageSource.camera, imageQuality: 85, maxWidth: 1600)`
- This opens the native camera UI and uses the phone camera sensor.
- If the user accepts the shot, Flutter reads the image bytes with `file.readAsBytes()`.
- Those bytes are then sent to `mediaController.uploadCapturedPhoto(...)`.
- If upload succeeds, the image is added to the editor state and shown as preview.

This means the listing editor adapts directly to live sensor input from the camera.

---

### B) Frontend state/application orchestration
**File**  
`dinoapp/dinoapp/lib/features/media/presentation/media_controller.dart`

### Key flow in that file
- `uploadCapturedPhoto(...)` orchestrates the full upload pipeline.
- It first requests an upload grant from the backend.
- Then it uploads the raw image bytes.
- Then it calls the backend again to mark the media as completed/uploaded.
- On success, the controller updates Riverpod state with the uploaded `MediaAsset`.
- The editor screen reacts to that state change and displays the photo.

This is the presentation-layer coordination that connects camera capture to listing state.

---

### C) Domain/use-case layer
**Files**
- `dinoapp/dinoapp/lib/features/media/domain/usecases/request_media_upload.dart`
- `dinoapp/dinoapp/lib/features/media/domain/usecases/upload_media_binary.dart`
- `dinoapp/dinoapp/lib/features/media/domain/usecases/complete_media_upload.dart`

### What they do
- `RequestMediaUpload` asks the backend for a media slot and upload URL.
- `UploadMediaBinary` sends the actual captured bytes.
- `CompleteMediaUpload` confirms the upload so the asset becomes usable by the listing.

This keeps the intent of the operation separate from UI and transport details.

---

### D) Repository + remote call
**Files**
- `dinoapp/dinoapp/lib/features/media/domain/repositories/media_repository.dart`
- `dinoapp/dinoapp/lib/features/media/data/repositories_impl/media_repository_impl.dart`
- `dinoapp/dinoapp/lib/features/media/data/datasources/media_remote_data_source.dart`

### What happens
- The repository defines the media upload contract.
- The implementation coordinates cache + remote datasource.
- The remote datasource performs three backend interactions:
  1. `POST /v1/media/uploads`
  2. `PUT /v1/media/{id}/content`
  3. `POST /v1/media/{id}/complete`

The captured camera image is therefore transformed from local bytes into a persisted media asset linked to the listing flow.

---

### E) Backend API endpoints
**File**  
`ISIS3510_G14_BACKEND/app/api/routes.py`

### Endpoints involved
- `POST /v1/media/uploads`
- `PUT /v1/media/{media_id}/content`
- `POST /v1/media/{media_id}/complete`
- `GET /v1/media/{media_id}/content`

### Inputs
- file metadata:
  - filename
  - content type
  - size
  - optional listing id
- binary image payload for upload
- completion payload with final size

This API design makes the media pipeline explicit and supports real camera-originated images.

---

### F) Backend service logic
**File**  
`ISIS3510_G14_BACKEND/app/services/marketplace.py`

### Methods
- `request_media_upload(...)`
- `upload_media_binary(...)`
- `complete_media_upload(...)`
- `get_media_content(...)`

### Logic
- Create a `MediaAsset` in `pending` state.
- Build a storage path for the image.
- Accept uploaded binary bytes and write them to storage.
- Mark the asset as `uploaded`.
- Generate a download URL.
- Return media metadata so the frontend can preview and publish the listing.

This is the core backend logic that turns a camera shot into a reusable listing photo.

---

### G) Platform permission/configuration
**Files**
- `dinoapp/dinoapp/android/app/src/main/AndroidManifest.xml`
- `dinoapp/dinoapp/ios/Runner/Info.plist`

### What was added
- Android camera permission:
  - `android.permission.CAMERA`
- iOS usage description:
  - `NSCameraUsageDescription`

This is necessary because mobile camera access must be explicitly declared to the operating system.

---

## Why this satisfies the requirement
This feature uses a real phone sensor, the **camera**, to produce behavior that would not exist without device hardware access:

- the user opens the device camera
- captures a real-world image
- the app reads the resulting image bytes
- the image is uploaded and attached to a listing
- the listing preview and publish flow change based on that captured sensor data


## Note
On **mobile devices**, this uses the actual camera sensor.  
On **web/desktop browsers**, the same button may fall back to a file picker depending on platform/plugin behavior, so the strongest sensor-based validation is on Android.
