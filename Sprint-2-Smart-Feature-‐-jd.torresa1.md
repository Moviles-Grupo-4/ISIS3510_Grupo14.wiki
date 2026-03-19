# Smart Feature: Weather-Aware Pickup Advice

## Why this is a smart feature

This functionality uses external forecast data and decision rules to produce actionable guidance for user behavior (where/how to schedule pickup).

It is "smart" because it does more than display raw weather:
- gathers context (pickup coordinates + optional time),
- queries forecast provider,
- computes nearest forecast slot,
- classifies conditions (rainy vs clear),
- generates recommendation + user-friendly message.

---

## End-to-end flow

## A) Feature trigger in UI

### File
- `ISIS3510_G14_FLUTTER/lib/features/resources/presentation/resource_editor_page.dart`

### Trigger moment
- User selects a pickup location in the pickup selector.

### What happens
1. `_openPickupSelector()` opens the map/list bottom sheet.
2. User picks predefined location or custom map pin.
3. Selected pickup location is stored in `_pickupLocation`.
4. Controller call is executed: `fetchWeatherAdvice(latitude, longitude)`.
5. Returned recommendation is shown in dialog:
   - rainy -> "Rain Alert",
   - clear -> "Sunny Heads-Up".

So the feature directly informs user decision in the listing flow.

---

## B) Frontend application orchestration

### File
- `ISIS3510_G14_FLUTTER/lib/features/resources/presentation/resources_controller.dart`

### Method
- `fetchWeatherAdvice(...)`

### What happens
1. Controller calls `GetWeatherAdvice` use case.
2. On success, stores result as `latestWeatherAdvice` in state.
3. Returns advice object to caller page.
4. On failure, stores error message.

This centralizes smart-feature state handling in one place.

---

## C) Domain/use-case layer

### File
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/usecases/get_weather_advice.dart`

### What happens
- Encapsulates intent: "get weather-based advice for this pickup context".
- Delegates to repository method `getWeatherAdvice(...)`.

This keeps business operation clean and testable.

---

## D) Repository and API integration

### Files
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/repositories/resource_repository.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/repositories_impl/resource_repository_impl.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/datasources/resources_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/models/weather_advice_dto.dart`

### What happens
1. Repository contract exposes `getWeatherAdvice(...)`.
2. Implementation calls datasource endpoint `GET /v1/weather/advice`.
3. DTO parses response fields:
   - `condition`,
   - `recommendation`,
   - `message`,
   - `source`.
4. DTO maps to domain entity `WeatherAdvice`.

---

## E) Backend API endpoint

### File
- `ISIS3510_G14_BACKEND/app/api/routes.py`

### Endpoint
- `GET /v1/weather/advice`

### Inputs
- `latitude`
- `longitude`
- optional `scheduled_at`

The API is purpose-built to return recommendation output, not just meteorological data.

---

## F) Smart logic implementation on backend

### File
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

### Method
- `get_weather_advice(...)`

### Smart decision pipeline
1. Determine target timestamp:
   - `scheduled_at` (if given) or current UTC time.
2. Query Open-Meteo forecast endpoint.
3. Read hourly arrays:
   - `time`,
   - `precipitation_probability`,
   - `weathercode`.
4. Compute nearest forecast point to target timestamp.
5. Evaluate rain likelihood using combined signals:
   - probability threshold (`>= 45%`),
   - rain weather codes.
6. Produce recommendation object:
   - rainy -> `recommendation="covered"` + rain warning message,
   - clear -> `recommendation="outdoor-ok"` + positive message.

This explicit rule-based inference is the smart behavior.

---

## G) Relationship with pickup-location data

### Files
- `ISIS3510_G14_FLUTTER/lib/features/resources/presentation/resource_editor_page.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/models/resource_dto.dart`
- `ISIS3510_G14_BACKEND/app/schemas.py`

### Why it matters
- Pickup coordinates are stored per listing.
- Weather advice is computed from that chosen pickup point.
- Therefore recommendations are personalized to listing context, not generic city-wide weather.

---

## Why this satisfies the requirement

The feature applies external data + decision logic to provide practical recommendations to users in real time.

It is not a static form field and not a plain API passthrough; it is a decision-support capability integrated in the listing creation workflow.
