# Architectural Design / Pattern (Viva Voce - Part 2)

## Selected Pattern: Repository Pattern (inside a Clean Architecture-style flow)

For this deliverable, the implemented pattern I am presenting is the **Repository Pattern**.

Why this pattern:
- It decouples UI/business logic from network and persistence details.
- It gives one stable contract (`ResourceRepository`) while allowing multiple data sources (remote API + local cache).
- It makes the app easier to test and evolve, because upper layers do not depend on HTTP or storage implementation details.
 
Diagram: 

![Repository Diagram](https://github.com/user-attachments/assets/15549526-984a-4d50-9424-24b762056390)

---

## What problem this pattern solves in our app

The resources feature needed to support:
- normal listing retrieval,
- nearby listings retrieval,
- weather advice retrieval,
- create/update listing with pickup location,
- cache fallback if remote fails.

If UI code called Dio directly, all these concerns would be mixed in the presentation layer.

With the repository pattern, the flow is:
1. UI triggers a controller action.
2. Controller calls a use case.
3. Use case calls repository interface.
4. Repository implementation decides how to fetch/transform/cache data.

This separation is the core architectural argument.

---

## Where this pattern is implemented

### 1) Repository contract (abstraction)
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/repositories/resource_repository.dart`

What to notice:
- Defines the contract used by domain/use cases.
- Includes methods like `listNearbyResources`, `getWeatherAdvice`, `createResource`, `updateResource`.
- No Dio, no JSON parsing, no UI dependencies.

### 2) Repository implementation (concrete adapter)
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/repositories_impl/resource_repository_impl.dart`

What to notice:
- Implements the domain contract.
- Delegates API calls to remote datasource.
- Converts DTOs to domain entities.
- Handles local cache fallback for resources list.
- Encapsulates payload mapping for pickup location.

### 3) Remote datasource (infrastructure details)
- `ISIS3510_G14_FLUTTER/lib/features/resources/data/datasources/resources_remote_data_source.dart`

What to notice:
- Contains all Dio endpoint calls (`/v1/listings/nearby`, `/v1/weather/advice`, etc.).
- Builds query params and raw request bodies.
- Returns DTOs, not domain entities.

### 4) Use cases consuming repository (application layer)
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/usecases/get_nearby_resources.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/usecases/get_weather_advice.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/usecases/create_resource.dart`
- `ISIS3510_G14_FLUTTER/lib/features/resources/domain/usecases/update_resource.dart`

What to notice:
- Use cases depend on `ResourceRepository` interface.
- They orchestrate intent-level operations without knowing transport/storage details.

### 5) Dependency injection wiring
- `ISIS3510_G14_FLUTTER/lib/app/di.dart`

What to notice:
- Wires repository implementation into providers.
- Injects use cases into `ResourcesController`.
- Confirms inversion of dependencies (upper layers depend on abstraction).

### 6) Presentation consuming use cases (not infrastructure)
- `ISIS3510_G14_FLUTTER/lib/features/resources/presentation/resources_controller.dart`

What to notice:
- Controller receives `GetNearbyResources`, `GetWeatherAdvice`, etc.
- Controller never calls Dio directly.
- This is exactly the behavior expected when repository pattern is correctly applied.
