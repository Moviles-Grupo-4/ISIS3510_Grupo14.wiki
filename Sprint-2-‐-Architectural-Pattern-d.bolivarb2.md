# Architectural Pattern

## Selected Pattern: Strategy Pattern

```mermaid
flowchart LR

    subgraph P["Presentation Layer"]
        direction LR
        P1["Login / Register Pages (UI)

- Email/password form
- Institutional email validation
- Navigation on success
- Error rendering"]
        P2["AuthController

- Receives UI actions
- Calls auth use cases
- Updates loading/error/user state
- No Firebase / no Dio / no Hive logic"]

        P1 --> P2
    end

    subgraph D["Domain Layer"]
        direction LR
        D1["Use Cases

- SignInWithEmail
- RegisterWithEmail
- RestoreSession
- SignOut"]
        D2["AuthRepository (Interface / Contract)

- Defines auth operations needed by use cases
- Stable API for domain
- No implementation details"]

        D1 --> D2
    end

    subgraph DL["Data Layer"]
        direction LR
        R["AuthRepositoryImpl
(Concrete Implementation)

- Implements AuthRepository
- Delegates auth to selected strategy
- Persists session locally
- Triggers backend bootstrap"]

        S["AuthRemoteDataSource
(Strategy Interface)

- Common contract for auth provider
- signInWithEmail
- registerWithEmail
- restoreSession
- signOut"]

        F["FirebaseAuthRemoteDataSource
(Concrete Strategy)

- Firebase Auth operations
- Maps provider user to AppUserDto
- Extracts idToken and roles"]

        M["MockAuthRemoteDataSource
(Concrete Strategy)

- Demo auth behavior
- Institutional email validation
- Synthetic token generation"]

        L["AuthLocalDataSource

- Hive session cache
- Restore cached session
- Clear session on logout
- Exposes token for HTTP interceptor"]

        B["AuthBootstrapDataSource

- POST /v1/auth/bootstrap
- Best-effort user bootstrap
- Syncs backend profile context"]

        E["Domain Entity Returned Upward

- AppUser
- Clean model for controller / UI"]

        R --> S
        F --> S
        M --> S
        R --> L
        R --> B
        R --> E
    end

    P2 --> D1
    D2 --> R

```

For this deliverable, the implemented pattern I am presenting is the **Strategy Pattern**.

Why this pattern:
- It allows the authentication feature to switch between different authentication providers behind one stable contract.
- It keeps the rest of the app independent from provider-specific logic.
- It makes the auth flow easier to test, because the app can run with a mock strategy instead of the real Firebase-based one.
- It supports configuration-based behavior without changing controller or repository code.

---

## What problem this pattern solves in our app

The authentication feature needed to support:
- email/password sign-in,
- registration,
- session restore,
- logout,
- different execution environments.

The key architectural issue is that authentication is not always executed the same way:
- in one environment, the app uses a real authentication provider,
- in another environment, the app uses a mock authentication provider for demo/testing purposes.

If the controller or repository contained `if Firebase ... else mock ...` logic everywhere, authentication behavior would be scattered across upper layers.

With the strategy pattern, the flow is:
1. UI triggers an auth action.
2. Controller calls a use case.
3. Use case calls repository.
4. Repository delegates auth operations to a selected `AuthRemoteDataSource`.
5. The concrete strategy decides how sign-in, registration, restore, and logout are actually executed.

This separation is the core architectural argument.

---

## Where this pattern is implemented

### 1) Strategy interface (common contract)
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_remote_data_source.dart`

What to notice:
- `AuthRemoteDataSource` defines the common authentication contract.
- It exposes operations like `signInWithEmail`, `registerWithEmail`, `restoreSession`, and `signOut`.
- Upper layers depend on this abstraction, not on a specific provider.

### 2) Concrete strategy: Firebase-based authentication
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_remote_data_source.dart`

What to notice:
- `FirebaseAuthRemoteDataSource` is one concrete strategy.
- It implements the common contract using Firebase Auth.
- It translates Firebase user/session data into `AppUserDto`.

### 3) Concrete strategy: Mock authentication
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/datasources/auth_remote_data_source.dart`

What to notice:
- `MockAuthRemoteDataSource` is another concrete strategy.
- It implements the same contract without depending on real backend authentication.
- It validates institutional email format, generates a demo token, and simulates authenticated sessions.

### 4) Context selecting the strategy
- `ISIS3510_G14_FLUTTER/lib/app/di.dart`

What to notice:
- Dependency injection decides which auth strategy is used at runtime.
- If Firebase auth is enabled and initialized, the app provides `FirebaseAuthRemoteDataSource`.
- Otherwise, it provides `MockAuthRemoteDataSource`.
- This is the point where the strategy is selected, while the rest of the app remains unchanged.

### 5) Repository consuming the strategy
- `ISIS3510_G14_FLUTTER/lib/features/auth/data/repositories_impl/auth_repository_impl.dart`

What to notice:
- `AuthRepositoryImpl` depends on `AuthRemoteDataSource`, not on Firebase or mock classes directly.
- It delegates sign-in, registration, restore, and logout to the selected strategy.
- It adds extra responsibilities around the strategy result, such as local session persistence and backend bootstrap.

### 6) Presentation remains independent from auth provider details
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/auth_controller.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/login_page.dart`
- `ISIS3510_G14_FLUTTER/lib/features/auth/presentation/register_page.dart`

What to notice:
- Presentation only triggers auth actions through controller and use cases.
- It never talks directly to Firebase or mock auth code.
- This is exactly the behavior expected when strategy pattern is correctly applied.

---

## Why this pattern is a good fit here

The Strategy Pattern is a good fit because authentication in this app has the same high-level behavior but different underlying implementations.

The app always needs to:
- authenticate a user,
- restore a session,
- sign out a user.

However, the exact algorithm changes depending on the selected auth provider. Strategy isolates those interchangeable behaviors into separate classes and keeps the rest of the feature stable.

That is why this pattern is clearly present in the authentication feature.