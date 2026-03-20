# Authentication Flow: Sign-in, Session Restore, and Identity Propagation

## What this functionality covers

This functionality manages the full authentication lifecycle of the app:

- user sign-in with institutional email/password,
- user registration,
- cached session restore on app startup,
- token propagation to backend requests,
- backend profile bootstrap for authenticated users,
- logout and local session cleanup.

This is the authentication backbone of the application because it determines who the current user is, whether a session already exists, and how authenticated identity is propagated across the rest of the system.

---

## End-to-end flow

## A) Frontend entry points: login and registration screens

### Files
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/login_page.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/register_page.dart`

### Key flow in those files
1. User enters institutional email and password in `LoginPage`.
2. UI validates that the email ends with `@uniandes.edu.co`.
3. On submit, page calls `authControllerProvider.notifier.signInWithEmail(...)`.
4. In `RegisterPage`, user enters name, institutional email, password, and confirmation.
5. On submit, page calls `authControllerProvider.notifier.registerWithEmail(...)`.
6. Both pages listen to auth state changes:
   - if `errorMessage` changes, they show a `SnackBar`,
   - if `user` becomes non-null, they navigate to `/resources`.

This means authentication is triggered from the UI, but navigation depends on centralized auth state.

---

## B) Frontend state and session orchestration

### File
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/auth_controller.dart`

### Key flow in that file
1. `AuthController` is created at app startup through Riverpod.
2. In its constructor, it automatically calls `restore()`.
3. `restore()` tries to recover an existing session before the user signs in again.
4. `signInWithEmail(...)` and `registerWithEmail(...)` set loading state and clear previous errors.
5. On success, controller stores the authenticated `AppUser` in state.
6. Controller also updates analytics identity with `_setAuthenticatedUser(...)`.
7. On failure, controller exposes a user-facing `errorMessage`.
8. `logout()` clears auth state, tracks logout analytics, and removes current user from state.

This controller is the single orchestration point for login, registration, restore, and logout.

---

## C) Domain / use-case layer

### Files
- `ISIS3510_G14_FLUTTER/lib/features/auth/domain/usecases/sign_in_with_email.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/domain/usecases/register_with_email.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/domain/usecases/restore_session.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/domain/usecases/sign_out.dart`

### What it does
- Each use case represents one auth action with a narrow responsibility.
- Presentation never talks directly to Firebase, Hive, or Dio.
- The use cases delegate auth operations to the `AuthRepository` contract.

This keeps authentication intent-focused and independent from infrastructure details.

---

## D) Repository orchestration: remote auth, local cache, and backend bootstrap

### Files
- `ISIS3510_G14_FLUTTER/lib/features/auth/domain/repositories/auth_repository.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/repositories_impl/auth_repository_impl.dart`

### What happens
1. `AuthRepository` defines the auth contract for the feature.
2. `AuthRepositoryImpl` delegates credential validation to `AuthRemoteDataSource`.
3. After successful sign-in or registration, repository persists the session locally through `AuthLocalDataSource`.
4. Repository then triggers a best-effort backend bootstrap through `AuthBootstrapDataSource`.
5. During app startup, `restoreSession()` first checks local Hive cache.
6. If no cached session exists, it tries remote restore from the auth provider.
7. On logout, repository signs out remotely and clears local cached session.

This repository is the bridge between authentication provider, persistent session storage, and backend user bootstrap.

---

## E) Remote authentication provider

### File
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_remote_data_source.dart`

### What happens
1. App chooses one of two auth providers:
   - `FirebaseAuthRemoteDataSource` when Firebase Auth is enabled and initialized,
   - `MockAuthRemoteDataSource` otherwise.
2. In Firebase mode:
   - email/password uses `signInWithEmailAndPassword`,
   - registration uses `createUserWithEmailAndPassword`,
   - current user is mapped into `AppUserDto`,
   - ID token and role claims are extracted from Firebase.
3. In mock mode:
   - app validates institutional domain locally,
   - enforces a minimum password length,
   - generates a demo token,
   - returns a synthetic authenticated user.

Important: credential verification is handled on the client auth provider side, not through a backend `/login` endpoint in this architecture.

---

## F) Local session persistence

### File
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_local_data_source.dart`

### What it does
1. Authenticated user session is serialized to JSON.
2. Session is stored in Hive under the session box.
3. On startup, cached session can be restored from Hive.
4. `readToken()` exposes the stored `idToken` for authenticated HTTP requests.
5. On logout, cached session is deleted.

This is what allows the app to remember the latest authenticated user between launches.

---

## G) Token propagation to the backend

### Files
- `ISIS3510_G14_FLUTTER/lib/core/network/dio_provider.dart`
- `ISIS3510_G14_FLUTTER/lib/core/network/auth_interceptor.dart`

### What happens
1. App builds a shared `Dio` client for backend communication.
2. `AuthInterceptor` reads the current token from `AuthLocalDataSource`.
3. If a token exists, request header `Authorization: Bearer <token>` is attached automatically.
4. When Firebase auth is disabled and mock API is not used, the app can also send debug identity headers:
   - `x-debug-user-id`
   - `x-debug-email`
   - `x-debug-roles`

This makes authenticated identity available to backend endpoints without each feature rebuilding auth headers manually.

---

## H) Backend identity bootstrap

### Files
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_bootstrap_data_source.dart`
- `ISIS3510_G14_FLUTTER/Architecture/OpenAPI.json`

### Endpoint
- `POST /v1/auth/bootstrap`

### What happens
1. After a successful sign-in or registration, repository calls `bootstrap(...)`.
2. App sends:
   - `name`
   - `major`
   - `courses`
3. Request is authenticated through the shared `Authorization` header or debug headers.
4. Backend creates or refreshes the current user profile.
5. This bootstrap is best-effort:
   - it does not block the auth flow on connection issues,
   - it tolerates some validation/conflict responses.

This step connects external authentication identity with the backend user profile used by the marketplace.

---

## I) Authenticated profile hydration after login

### Files
- `ISIS3510_G14_FLUTTER/lib/features/user/data/datasources/user_remote_data_source.dart`
- `ISIS3510_G14_FLUTTER/lib/features/user/data/repositories_impl/user_repository_impl.dart`
- `ISIS3510_G14_FLUTTER/lib/features/user/presentation/user_profile_controller.dart`
- `ISIS3510_G14_FLUTTER/Architecture/OpenAPI.json`

### Endpoints
- `GET /v1/me`
- `PUT /v1/me/profile`
- `PUT /v1/me/preferences`

### What happens
1. Once the app is running with an authenticated session, user profile data is loaded from `/v1/me`.
2. Backend profile fields such as `name` and `major` are mapped into domain models.
3. Repository updates the locally cached auth session with refreshed profile data while preserving the current token.
4. Later profile or preference changes also go through authenticated `/v1/me/...` endpoints.

So authentication is not only about login; it also enables all identity-aware profile operations afterward.

---

## J) Logout flow

### Files
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/profile_page.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/auth_controller.dart`

### What happens
1. User taps `Log Out` from the profile screen.
2. UI calls `authControllerProvider.notifier.logout()`.
3. Controller invokes repository `signOut()`.
4. Remote provider session is closed.
5. Local Hive session is cleared.
6. Auth state becomes unauthenticated and UI navigates back to `/login`.

This guarantees that both local and remote session state are cleaned up.

---

## Why this satisfies the authentication requirement

This implementation covers the full authentication lifecycle end to end:

- it authenticates the user through institutional email/password,
- it persists the authenticated session locally,
- it restores session state when the app starts,
- it propagates the bearer token to backend requests,
- it bootstraps and refreshes backend user identity,
- and it clears everything correctly on logout.

That makes it a complete authentication process, not just a login screen.