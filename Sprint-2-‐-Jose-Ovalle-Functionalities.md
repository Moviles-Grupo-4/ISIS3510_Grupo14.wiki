# Dinoapp - JOSE OVALLE Features Implementation

This document covers the implementation status of:

- External service integration
-  Authentication flow

---

## External Service Integration: Backend API (+ Firebase identity)

### What this functionality covers

This feature documents how the iOS app integrates with external services at system level:

- a backend API consumed over HTTP from the mobile client;
- Firebase Auth as identity provider for authenticated backend requests.

At architecture level, `APIClient` is the single integration boundary for backend communication, and feature modules consume it instead of building ad-hoc requests per screen.

### A) App integrates external services at startup

**Files**

- `Dinoapp/DinoappApp.swift`
- `Dinoapp/Services/AuthService.swift`
- `Dinoapp/Networking/APIClient.swift`
- `Dinoapp.xcodeproj/project.pbxproj`

**What happens**

- `FirebaseApp.configure()` initializes Firebase in app startup.
- `AuthService` wraps FirebaseAuth sign in/sign up/sign out and token retrieval.
- `APIClient.shared` centralizes base URL, request building, headers, decoding, and typed endpoint methods.
- The Xcode project includes `FirebaseAuth` as framework dependency.

### B) Frontend uses one shared backend client

**File**

- `Dinoapp/Networking/APIClient.swift`

**Key integration behavior**

- Generic `request<T>` builds URL, query params, body encoding, and response decoding.
- The client supports two auth modes:
  - Firebase token mode (`Authorization: Bearer <id_token>`) when `useFirebaseAuth == true`.
  - Debug header mode (`X-Debug-User-Id`, `X-Debug-Email`, `X-Debug-Roles`) for local backend workflows.
- JSON decode/encode strategy is normalized (`convertFromSnakeCase` and `convertToSnakeCase`).
- DTO-to-domain conversion is handled through `DTOs.swift` mapping methods.

### C) Feature modules delegate backend operations to APIClient

**Representative files**

- `Dinoapp/ViewModels/HomeViewModel.swift`
- `Dinoapp/ViewModels/SearchViewModel.swift`
- `Dinoapp/ViewModels/AddProductViewModel.swift`
- `Dinoapp/ViewModels/ListingsViewModel.swift`
- `Dinoapp/ViewModels/PurchasesViewModel.swift`
- `Dinoapp/ViewModels/NotificationsViewModel.swift`
- `Dinoapp/ViewModels/ProfileViewModel.swift`
- `Dinoapp/ViewModels/SettingsViewModel.swift`
- `Dinoapp/Views/ProductDetail/BuyFlowSheet.swift`
- `Dinoapp/ViewModels/SaleDetailViewModel.swift`
- `Dinoapp/Services/WeatherManager.swift`

**What this shows**

- Home/search/listings/purchases/notifications/profile/settings/add-product flows call typed `APIClient` methods.
- UI and ViewModels do not construct raw URL requests directly.
- Backend integration is reused across modules as a common service layer.

### D) External backend surface currently consumed by the app

**File**

- `Dinoapp/Networking/APIClient.swift`

**Implemented endpoint groups in client**

- Auth/profile bootstrap: `/auth/bootstrap`, `/me`, `/me/profile`, `/me/preferences`, `/users/{id}/public`
- Listings: `/listings`, `/listings/{id}`, `/listings/nearby`, `/me/listings`, `/listings/drafts`, `/listings/{id}/publish`
- Media: `/media/uploads`, `/media/{mediaId}/content`, `/media/{mediaId}/complete`
- Purchases: `/purchases`, `/purchases/{id}`, `/purchases/requests`, `/purchases/{id}/accept`, `/purchases/{id}/reschedule`, `/purchases/{id}/ready`, `/purchases/{id}/confirm`, `/purchases/{id}/cancel`
- Notifications: `/notifications`, `/notifications/unread-count`, `/notifications/{id}/read`, `/notifications/read-all`
- Device tokens: `/me/device-tokens`
- Weather advice: `/weather/advice`
- Analytics ingestion: `/events`
- Catalogs and health: `/catalogs`, `/health`

### E) Why this is external service integration

This qualifies as external service functionality because core app capabilities depend on systems outside the iOS client:

- Firebase provides authentication identity and ID tokens.
- Backend API provides business operations and persistence-facing workflows.

Without these integrations, profile synchronization, listings publication, purchase lifecycle, notifications sync, and analytics ingestion would not work end-to-end as currently designed.

### F) Current implementation status and limits (important for wiki accuracy)

- `baseURL` is hardcoded to `http://127.0.0.1:8000/v1` in `APIClient` (no env switching layer yet).
- Many ViewModels intentionally degrade to `MockDataService` when API calls fail.
- No separate Repository abstraction yet; `APIClient` acts as direct service boundary.
- Token refresh/rotation policies are not explicitly modeled in a dedicated auth networking layer.

### G) Why this satisfies Sprint external-service requirement

The app consumes external services through explicit API and auth integrations used by multiple product modules, not a single isolated screen. This is a valid external service integration at platform level.

---

## Authentication Flow: Firebase Auth + profile bootstrap

### What this functionality covers

This feature documents user authentication and session flow implemented in the app:

- account creation and sign in with FirebaseAuth;
- institutional-email guard (`@uniandes.edu.co`);
- onboarding profile bootstrap against backend;
- persisted session restore on app start;
- sign out and auth-state reset.

### A) Startup and session restore flow

**Files**

- `Dinoapp/App/AppCoordinator.swift`
- `Dinoapp/App/AppState.swift`
- `Dinoapp/Views/Onboarding/SplashScreen.swift`

**Flow**

- App starts in `splash`.
- After splash delay, `AppState.checkExistingSession()` is executed.
- If Firebase already has a current user:
  - app enables `APIClient.useFirebaseAuth` and sets current user identity;
  - app attempts `fetchMe()` from backend.
- Result:
  - existing backend profile -> go to `main`.
  - missing profile -> go to `profileSetup`.
  - no Firebase session -> go to `login`.

### B) Sign-up flow

**Files**

- `Dinoapp/Views/Onboarding/SignUpScreen.swift`
- `Dinoapp/App/AppState.swift`
- `Dinoapp/Services/AuthService.swift`

**Flow**

- User fills full name, email, password, confirm password.
- UI validates:
  - `@uniandes.edu.co` domain,
  - password match,
  - min 6 chars.
- `AppState.signUp(...)` calls `AuthService.signUp(...)`.
- On success, app switches API auth mode to Firebase (`useFirebaseAuth = true`) and stores Firebase user identity.
- Then app routes to `profileSetup` to complete backend profile bootstrap.

### C) Sign-in flow

**Files**

- `Dinoapp/Views/Onboarding/LoginScreen.swift`
- `Dinoapp/App/AppState.swift`
- `Dinoapp/Services/AuthService.swift`

**Flow**

- Login screen triggers `appState.signIn(email,password)`.
- `AuthService.signIn(...)` authenticates against Firebase.
- App enables Firebase-backed API auth and sets user identity in `APIClient`.
- App tries `APIClient.fetchMe()`:
  - success -> `currentUser` is loaded and app enters `main`.
  - failure (for example user not bootstrapped in backend yet) -> app routes to `profileSetup`.

### D) Profile setup and bootstrap flow

**Files**

- `Dinoapp/Views/Onboarding/ProfileSetupScreen.swift`
- `Dinoapp/ViewModels/OnboardingViewModel.swift`
- `Dinoapp/App/AppState.swift`
- `Dinoapp/Networking/APIClient.swift`

**Flow**

- Profile setup loads majors/courses from backend catalogs (`fetchCatalogs`) with local defaults as fallback.
- User confirms name, major, and optional courses.
- `AppState.completeProfileSetup(...)` calls `APIClient.bootstrap(...)`.
- On success, backend profile is created/retrieved and app enters `main`.
- If bootstrap fails, app creates a local fallback user in memory and still completes onboarding.

### E) Authenticated backend requests after login

**Files**

- `Dinoapp/Networking/APIClient.swift`
- `Dinoapp/Services/AuthService.swift`

**Behavior**

- `APIClient` obtains Firebase ID token through `AuthService.getIDToken()`.
- Requests include `Authorization: Bearer <token>` when Firebase mode is active.
- This allows authenticated backend consumption for profile, listings, purchases, notifications, and other protected operations.

### F) Sign-out flow

**Files**

- `Dinoapp/Views/Settings/SettingsScreen.swift`
- `Dinoapp/App/AppState.swift`
- `Dinoapp/Services/AuthService.swift`

**Flow**

- User taps `Log Out` in Settings.
- App calls `AuthService.signOut()`.
- App clears `currentUser`, resets `isLoggedIn`, disables Firebase auth mode in `APIClient`, and routes to `login`.

### G) Error handling currently implemented

**File**

- `Dinoapp/Services/AuthService.swift`

**Behavior**

- Firebase error codes are mapped to user-facing app errors:
  - invalid email,
  - non-Uniandes domain,
  - weak password,
  - email already in use,
  - user not found,
  - wrong password,
  - unknown fallback.

### H) Current status and limits (document as-is)

- Flow is implemented for email/password auth with Firebase.
- `forgot password`, email verification, and social login are not implemented.
- Sign-up captures full name in UI, but canonical persisted profile is completed in backend bootstrap step.
- Some onboarding success paths include local fallback if backend is unavailable.

### I) Why this satisfies the authentication requirement

The app has a real sign-up/sign-in/sign-out flow integrated with FirebaseAuth, session restoration on app launch, and backend profile bootstrap. That is a complete authentication flow at the current project scope.

---

## Evidence (quick reference)

- `Dinoapp/Services/AuthService.swift`
- `Dinoapp/App/AppState.swift`
- `Dinoapp/App/AppCoordinator.swift`
- `Dinoapp/Networking/APIClient.swift`
- `Dinoapp/Networking/DTOs.swift`
- `Dinoapp/DinoappApp.swift`
- `Dinoapp/Views/Onboarding/LoginScreen.swift`
- `Dinoapp/Views/Onboarding/SignUpScreen.swift`
- `Dinoapp/Views/Onboarding/ProfileSetupScreen.swift`
- `Dinoapp/Views/Settings/SettingsScreen.swift`
- `DinoappTests/APIClientTests.swift`
