# Architectural Design / Pattern (Viva Voce - Part 2)
## Selected Pattern: Singleton Pattern

For this deliverable, the implemented pattern I am presenting is the **Singleton Pattern**.


## Diagram
![Singleton Diagram](https://github.com/user-attachments/assets/90671649-4466-464b-abc1-9bea2368d497) 
This diagram shows how the Singleton Pattern is implemented in the app through AppLogger. The class defines a private constructor and exposes a single shared instance, AppLogger.instance, which guarantees that only one logger object exists across the application. That same instance is then provided through dependency injection in di.dart using loggerProvider, and reused by different services and repositories such as AnalyticsService, AuthRepositoryImpl, ResourceRepositoryImpl, and CatalogRepositoryImpl. As a result, logging remains centralized and consistent across layers, which is exactly the architectural purpose of the Singleton Pattern for cross-cutting concerns.

This pattern can be explored in more depth in the following sections:

## Why this pattern
This pattern is useful for **cross-cutting services** that should exist as **one shared instance** across the application.

In our app, the clearest implementation is the **logger service**.

Why this makes sense:

- Logging is a global concern used by many layers.
- We do not need multiple logger objects with different lifecycles.
- A single shared instance keeps logging behavior consistent.
- It avoids repeatedly creating utility services that should behave identically everywhere.

---

## What problem this pattern solves in our app
Many parts of the app need to log information: network setup, authentication, analytics, repositories, fallback behavior, warnings and errors.

If each feature created its own logger instance, logging would be more fragmented and harder to manage consistently.

With the singleton pattern, the flow is:

- the app defines one logger instance,
- dependency injection exposes that same instance,
- services and repositories reuse it,
- all layers log through one shared object.

This is the architectural value of the pattern in our app.

---



## Where this pattern is implemented

### 1) Singleton class definition
[logger.dart](.../lib/core/utils/logger.dart)

### What to notice
The class is implemented as a classic singleton:

- private constructor:
  - `AppLogger._();`
- one shared static instance:
  - `static final AppLogger instance = AppLogger._();`

This prevents external code from creating arbitrary logger objects and guarantees that the app uses the same logger instance everywhere.

---

### 2) Dependency injection exposes the singleton
[di.dart](.../lib/app/di.dart)

### What to notice
The singleton is wired into Riverpod here:

- `final loggerProvider = Provider<AppLogger>((ref) => AppLogger.instance);`

So even though the app uses dependency injection, what gets injected is still the **same singleton instance**, not a new logger every time.

This is important architecturally because upper layers receive the logger through DI, but the lifecycle is still singleton-based.

---

### 3) Shared use across services
[analytics_service.dart](.../lib/core/analytics/analytics_service.dart)  
[auth_repository_impl.dart](.../lib/features/auth/data/repositories_impl/auth_repository_impl.dart)  
[resource_repository_impl.dart](.../lib/features/resources/data/repositories_impl/resource_repository_impl.dart)  
[catalog_repository_impl.dart](.../lib/features/catalogs/data/repositories_impl/catalog_repository_impl.dart)

### What to notice
These classes receive `AppLogger` through DI and use it for: info logging, warning logging, fallback tracing, analytics tracing and auth/session restoration messages.

Because the provider always returns `AppLogger.instance`, all these layers share the same logger object.

That is the practical runtime behavior of a singleton.

---

### 4) Example of how the singleton is consumed
In [analytics_service.dart](.../lib/core/analytics/analytics_service.dart), the constructor receives:

- `required AppLogger logger`

In [auth_repository_impl.dart](.../lib/features/auth/data/repositories_impl/auth_repository_impl.dart), the constructor also receives:

- `required AppLogger logger`

Both ultimately come from the same provider-backed singleton instance.

So the app is not creating a logger per repository or per screen.  
It is reusing one shared object across the system.
