# Context-Aware Functionality: Proximity Window (Nearby Listings)

## What makes it context-aware

This functionality adapts output based on the user's **current physical location** and a user-controlled **radius window**.

Context signals used:
- current latitude/longitude from device geolocation,
- chosen radius in kilometers,
- pickup location of each listing.

Because the result changes depending on where the user is and selected radius, this is a clear context-aware feature.

---

## End-to-end flow

## A) Frontend - capture context and trigger search

### File
- `ISIS3510_G14_FLUTTER/lib/features/resources/presentation/resources_page.dart`

### Key flow in that file
1. On page initialization, `_loadNearby()` is called.
2. App checks and requests location permission using `geolocator`.
3. App fetches current position (`latitude`, `longitude`).
4. Coordinates are stored in local state (`_userLatitude`, `_userLongitude`).
5. Controller method `loadNearbyResources(...)` is called.
6. User can change radius with slider; on release, app requests nearby data again.

This means the UI continuously adapts nearby recommendations to current context.

---

## B) Frontend state/application orchestration

### File
- `ISIS3510_G14_FLUTTER/lib/features/resources/presentation/resources_controller.dart`

### Key flow in that file
1. `setNearbyRadius(double)` updates radius in state.
2. `loadNearbyResources(latitude, longitude)` sets loading state.
3. Controller calls `GetNearbyResources` use case with:
   - current latitude,
   - current longitude,
   - current `nearbyRadiusKm` from state.
4. On success, stores nearby result list in `nearbyResources`.
5. On failure, exposes a user-facing error state.

---

## C) Domain/use-case layer

### File
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/usecases/get_nearby_resources.dart`

### What it does
- Receives coordinates and radius from controller.
- Calls repository contract method `listNearbyResources(...)`.
- Keeps operation intent-focused and independent from network details.

---

## D) Repository + remote call

### Files
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/repositories/resource_repository.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/repositories_impl/resource_repository_impl.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/datasources/resources_remote_data_source.dart`

### What happens
1. Repository contract defines `listNearbyResources`.
2. Implementation calls datasource endpoint `/v1/listings/nearby`.
3. Query sends:
   - `latitude`,
   - `longitude`,
   - `radius_km`.
4. DTOs are converted to domain entities and returned to presentation.

---

## E) Backend API endpoint

### File
- `ISIS3510_G14_BACKEND/app/api/routes.py`

### Endpoint
- `GET /v1/listings/nearby`

### Inputs
- `latitude`
- `longitude`
- `radius_km`
- `limit`
- `offset`

This endpoint makes context explicit in API design.

---

## F) Backend service logic (context filtering)

### File
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

### Method
- `list_nearby_listings(...)`

### Logic
1. Load active listings from store.
2. Skip listings without pickup location.
3. Compute distance from user coordinates to listing pickup coordinates.
4. Keep only listings where distance <= radius window.
5. Sort by nearest first.
6. Return paginated nearby list.

This is the core context-aware computation.

---

## G) Data source at startup (demo context data)

### File
- `ISIS3510_G14_BACKEND/app/stores/memory.py`

### What was added
- Seeded active demo listings with realistic pickup coordinates around campus.
- This ensures nearby filtering has meaningful data immediately after startup.

---

## Why this satisfies the requirement

This feature uses runtime context (location + radius) to produce different behavior and results:
- user in one area sees one set of products,
- user elsewhere sees a different set,
- changing radius changes returned set.

That is a direct implementation of context-aware functionality.
