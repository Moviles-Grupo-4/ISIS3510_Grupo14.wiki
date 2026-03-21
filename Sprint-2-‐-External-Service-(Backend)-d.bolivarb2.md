# External Service Integration: Backend - Firebase

<img width="1080" height="516" alt="image" src="https://github.com/user-attachments/assets/6a9c00c5-466d-492c-9a30-768a23b75832" />


## What this functionality covers

This functionality describes how the mobile app integrates with the backend as its main external service.

The backend is responsible for exposing the core business capabilities consumed by the app, including:

- authentication-related profile bootstrap,
- user profile and preferences management,
- marketplace listings and nearby search,
- media upload orchestration,
- purchases and transaction flow,
- notifications,
- analytics/event ingestion.

At a macro level, the backend acts as the system-of-record and service layer that centralizes domain operations, persistence, and business rules outside the Flutter client.

---

## End-to-end flow

## A) Frontend initiates requests to the external service

### Files
- `ISIS3510_G14_FLUTTER/lib/core/network/dio_provider.dart`
- `ISIS3510_G14_FLUTTER/lib/core/network/auth_interceptor.dart`
- `ISIS3510_G14_FLUTTER/lib/app/env.dart`

### Key flow in those files
1. The app creates a shared `Dio` client for backend communication.
2. Base URL is resolved from environment configuration.
3. Common headers are attached to every request.
4. If a session exists, the app adds `Authorization: Bearer <token>`.
5. Feature modules reuse this same HTTP client instead of creating isolated integrations.

This means the backend is consumed as a centralized external platform, not as isolated per-screen integrations.

---

## B) Frontend architecture delegates feature operations to backend-facing data sources

### Files
- `ISIS3510_G14_FLUTTER/lib/app/di.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_bootstrap_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/datasources/resources_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/user/data/datasources/user_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/media/data/datasources/media_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/purchases/data/datasources/purchases_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/notifications/data/datasources/notifications_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/core/analytics/analytics_remote_data_source.dart`

### What happens
1. Each feature has a remote datasource dedicated to backend communication.
2. Those datasources encapsulate endpoint paths, request payloads, and response parsing.
3. Repositories use those datasources and transform DTOs into domain entities.
4. Controllers and UI never call backend endpoints directly.

This keeps backend integration consistent across the whole app.

---

## C) External service surface exposed by the backend API

### File
- `ISIS3510_G14_FLUTTER/Architecture/OpenAPI.json`

### Macro-level backend capabilities exposed to the app
- `POST /v1/auth/bootstrap`
- `GET /v1/me`
- `PUT /v1/me/profile`
- `PUT /v1/me/preferences`
- listings endpoints such as:
  - `GET /v1/listings`
  - `GET /v1/listings/nearby`
  - `POST /v1/listings`
- media endpoints such as:
  - `POST /v1/media/uploads`
  - `POST /v1/media/{media_id}/complete`
  - `GET /v1/me/media`
- purchase endpoints for request/accept/confirm/cancel flows
- notification endpoints
- analytics/event ingestion endpoints

This makes the backend the main external service boundary for the mobile application.

---

## D) What the backend does for the app at a macro level

### Macro responsibilities of the backend
1. Receives authenticated requests from the mobile client.
2. Applies business rules and validates operations.
3. Persists and retrieves application data.
4. Coordinates user, listing, media, purchase, and notification workflows.
5. Returns structured JSON responses consumed by the app.
6. Serves as the shared source of truth across all app features.

This is the core reason the backend is considered an external service and not just a storage layer.

---

## E) How the app depends on the backend across features

### Auth-related integration
- The app uses the backend to bootstrap and maintain the current user profile after authentication.

### User-related integration
- The app loads and updates profile and preference data through backend endpoints.

### Marketplace integration
- The app retrieves listings, listing details, nearby results, and publishes listing changes through the backend.

### Media integration
- The app requests upload grants, completes uploads, and lists user media through backend-managed flows.

### Purchase integration
- The app uses the backend for buyer/seller workflow coordination and purchase state transitions.

### Notification and analytics integration
- The app depends on backend services for notification retrieval and event ingestion.

This shows that the backend is not tied to one screen or one use case; it supports the whole product.

---

## F) Why this is an external service integration

This qualifies as external service functionality because the Flutter client depends on a separate backend system to execute core business operations.

Without the backend:
- the app would not have a central source of truth,
- user data and listings would not persist consistently,
- transaction flows would not be coordinated,
- media upload orchestration would not work,
- profile and marketplace features would be fragmented across the client.

So, at the macro level, the backend is the primary external service that enables the application to function as an integrated platform.

---

## Why this satisfies the Sprint 2 external service requirement

This integration satisfies the requirement because the app communicates with an external backend service that provides the main business capabilities of the system.

The backend:
- is outside the mobile client,
- is consumed through HTTP APIs,
- centralizes business logic and data management,
- and supports multiple app features through one service platform.

That makes it a valid and strong example of **External Service** integration at the system level.