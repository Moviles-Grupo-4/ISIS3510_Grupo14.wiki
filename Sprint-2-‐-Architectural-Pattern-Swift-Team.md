# Architectural Design / Pattern (Viva Voce - Part 2)

## Juan Esteban Rios 
### Selected Pattern: Service Layer and Singleton Data Provider

For this deliverable, the implemented pattern I am presenting is the Service Layer combined with a Singleton data provider.

### Diagram

<img width="1600" height="1334" alt="image" src="https://github.com/user-attachments/assets/56e4c2ec-afe4-4be2-a415-81af4b39f054"/>

<img width="1600" height="667" alt="image" src="https://github.com/user-attachments/assets/29100dd2-4844-42fe-ae36-b6f01fceba0a" />


```text
SwiftUI Views
      ↓
@Observable ViewModels
      ↓
MockDataService.shared
      ↓
users / products / purchases / notifications
      ↓
helper queries: seller(for:), product(for:), buyer(for:)
```

Service Layer / Singleton Diagram. This diagram shows how the app centralizes mock domain data through `MockDataService`. The service stores the in-memory collections used across the app and exposes helper methods for common relationships such as seller lookup and purchase-to-product mapping. Because the class also exposes a single shared instance through `MockDataService.shared`, every ViewModel reads from the same provider instead of creating independent copies of the data source. That is the architectural purpose of the Service Layer plus Singleton combination in this codebase.

This pattern can be explored in more depth in the following sections:

### Why this pattern

This pattern is useful when many features need the same domain data and helper queries, but that logic should not be duplicated inside every screen.

In our app, the clearest implementation is the mock data provider used across Home, Search, Product Detail, Purchases, Listings, Notifications, and Sale Detail.

Why this makes sense:

- Multiple screens need the same users, products, purchases, and notifications.
- Common lookups such as seller, buyer, and product resolution belong in one place.
- A single shared service keeps the mock data consistent across the application.
- It avoids repeating seed data and relationship logic in every ViewModel.

### What problem this pattern solves in our app

Many parts of the app need shared marketplace data:

- Home needs products, featured products, trending products, and seller info.
- Search needs the full products list and seller lookups.
- Product Detail needs the seller for a selected product.
- Purchases and Sale Detail need purchase-to-product and purchase-to-user mapping.
- Notifications need a central notifications list.

If each ViewModel created its own in-memory arrays or its own lookup logic, the app would be harder to maintain and the mock state would drift between features.

With the Service Layer plus Singleton approach, the flow is:

- the app defines one centralized data service,
- the service owns the mock collections,
- ViewModels reuse that service,
- features read from the same source of truth for local demo data.

This is the architectural value of the pattern in our app.

### Where this pattern is implemented

#### 1) Service class definition

`Dinoapp/Services/MockDataService.swift`

##### What to notice

The class acts as a local service layer:

- it owns the app's main mock collections: `users`, `products`, `purchases`, and `notifications`,
- it exposes derived data such as `featuredProducts` and `trendingProducts`,
- it provides relationship helpers such as `seller(for:)`, `product(for:)`, and `buyer(for:)`.

This keeps the mock domain access centralized instead of spreading it across feature code.

#### 2) Singleton access point

`Dinoapp/Services/MockDataService.swift`

##### What to notice

The service is implemented as a singleton:

- shared instance:
`static let shared = MockDataService()`
- restricted construction:
`private init() {}`

This guarantees that the app uses the same data provider everywhere.

#### 3) Shared use across ViewModels

`Dinoapp/ViewModels/HomeViewModel.swift`  
`Dinoapp/ViewModels/SearchViewModel.swift`  
`Dinoapp/ViewModels/NotificationsViewModel.swift`  
`Dinoapp/ViewModels/ProductDetailViewModel.swift`  
`Dinoapp/ViewModels/PurchasesViewModel.swift`  
`Dinoapp/ViewModels/SaleDetailViewModel.swift`  
`Dinoapp/ViewModels/ListingsViewModel.swift`

##### What to notice

These ViewModels consume `MockDataService.shared` directly to retrieve or derive feature data.

Examples:

- `HomeViewModel` reads `featuredProducts`, `trendingProducts`, and seller data.
- `SearchViewModel` reads the full products list and filters it for the UI.
- `NotificationsViewModel` loads notifications from the shared service.
- `PurchasesViewModel` and `SaleDetailViewModel` use service helpers to resolve related entities.

Because they all access the same singleton-backed service, they share the same local dataset.

#### 4) Example of how the service is consumed

`Dinoapp/ViewModels/HomeViewModel.swift`  
`Dinoapp/ViewModels/PurchasesViewModel.swift`

##### What to notice

In `HomeViewModel`, the ViewModel stores:

`private let dataService = MockDataService.shared`

Then it exposes UI-ready data from that service:

- `products`
- `featuredProducts`
- `trendingProducts`
- `seller(for:)`

In `PurchasesViewModel`, the ViewModel reads:

- `MockDataService.shared.purchases`
- `MockDataService.shared.product(for: purchase)`
- `MockDataService.shared.users.first { ... }`

So the app is not rebuilding purchase and product data per screen.
It is reusing one shared service layer across the system.

## Jose Ovalle 

### Selected Pattern: Coordinator Pattern and Navigation Flow

For this deliverable, the implemented pattern I am presenting is the Coordinator Pattern and Navigation Flow.

### Diagram
<img width="1600" height="667" alt="image" src="https://github.com/user-attachments/assets/e665482a-5378-480e-a1c4-cd9ade9de072" />

```text
AppState.currentScreen
        ↓
   AppCoordinator
        ├─ splash → SplashScreen
        ├─ login → LoginScreen
        ├─ profileSetup → ProfileSetupScreen
        └─ main → MainTabView
                       ├─ Home
                       ├─ Search
                       ├─ Add Product (sheet)
                       ├─ Chat
                       └─ Profile
```

Coordinator / Navigation Flow Diagram. This diagram shows how top-level navigation is coordinated by `AppCoordinator` using `AppState` as the shared routing state. The coordinator decides which root screen to show during the startup and onboarding flow. Once the app reaches the main experience, `MainTabView` becomes the feature navigation container and each tab manages its own `NavigationStack` destinations. This is the architectural role of the coordinator in this app: centralize routing decisions and keep startup flow separate from feature UI code.

This pattern can be explored in more depth in the following sections:

### Why this pattern

This pattern is useful when an application has multiple top-level flows and navigation decisions should not be buried inside unrelated screens.

In our app, the clearest implementation is the startup and onboarding route:

- Splash
- Login
- Profile Setup
- Main tab-based experience

Why this makes sense:

- The app needs one place to decide which root screen is active.
- Onboarding transitions should be driven by app-level state, not by ad hoc pushes between views.
- Tab navigation and modal presentation belong in a central navigation container.
- Feature screens can focus on UI and user interaction while the coordinator handles route switching.

### What problem this pattern solves in our app

The app has more than one navigation concern:

- initial launch and splash state,
- login/onboarding progression,
- transition to the main app shell,
- tab selection between feature areas,
- feature-level pushes such as product details, purchases, notifications, and settings,
- modal presentation of the add-product flow.

If every screen controlled these transitions independently, navigation logic would be fragmented and harder to reason about.

With the coordinator-based flow, the navigation works like this:

- `AppState` stores the current top-level app screen,
- `AppCoordinator` reads that state and chooses the active root view,
- `MainTabView` manages the main feature shell and modal add-product flow,
- feature screens declare their own destinations within the navigation stacks.

This is the architectural value of the coordinator and navigation flow in our app.

### Where this pattern is implemented

#### 1) Top-level coordinator

`Dinoapp/App/AppCoordinator.swift`

##### What to notice

`AppCoordinator` is the main root-flow controller.

It switches on `appState.currentScreen` and decides whether the user sees:

- `SplashScreen`
- `LoginScreen`
- `ProfileSetupScreen`
- `MainTabView`

This is the clearest coordinator behavior in the repository.

#### 2) Shared app state driving navigation

`Dinoapp/App/AppState.swift`

##### What to notice

`AppState` is the shared routing state consumed by the coordinator.

It owns:

- `currentScreen`
- `currentUser`
- `isLoggedIn`

It also exposes flow-changing methods:

- `login()`
- `completeOnboarding()`
- `completeProfileSetup(...)`

Those methods mutate app-level state, and `AppCoordinator` reacts by showing the correct root screen.

#### 3) Main navigation container

`Dinoapp/Views/Main/MainTabView.swift`

##### What to notice

Once the app reaches the main flow, `MainTabView` becomes the navigation shell.

It manages:

- the selected tab,
- tab switching between Home, Search, Chat, and Profile,
- modal presentation of `AddProductFlow` using `showAddProduct`,
- per-tab `NavigationStack` roots.

This file is important because it shows that navigation is layered:

- app-level routing in `AppCoordinator`,
- feature-shell routing in `MainTabView`,
- screen-level destinations in feature views.

#### 4) Feature-level navigation destinations

`Dinoapp/Views/Home/HomeScreen.swift`  
`Dinoapp/Views/Search/SearchScreen.swift`  
`Dinoapp/Views/Profile/ProfileScreen.swift`  
`Dinoapp/Views/Purchases/MyPurchasesScreen.swift`

##### What to notice

These files define the concrete navigation paths inside features.

Examples:

- `HomeScreen` routes to `NotificationsScreen` and `ProductDetailScreen`.
- `SearchScreen` routes to `ProductDetailScreen`.
- `ProfileScreen` routes to `MyPurchasesScreen`, `MyListingsScreen`, `NotificationsScreen`, and `SettingsScreen`.
- `MyPurchasesScreen` routes to `SaleDetailScreen`.

This is the practical runtime behavior of the navigation flow:
the coordinator handles the app shell, and feature screens declare their local destinations.

## Silvana Echeverry 

### Selected Pattern: MVVM (Model-View-ViewModel)

For this deliverable, the implemented pattern I am presenting is MVVM (Model-View-ViewModel).

### Diagram

<img width="1600" height="1429" alt="image" src="https://github.com/user-attachments/assets/5c14b9f4-6c52-4757-9146-9a2525cbd095" />


```text
SwiftUI View
   ↓ binds to / triggers actions on
@Observable ViewModel
   ↓ reads / transforms
Models + AppState + MockDataService
   ↓ updates UI reactively
SwiftUI View
```

MVVM Diagram. This diagram shows how the app separates UI structure from UI state and screen logic. SwiftUI views render the layout and bind to a dedicated ViewModel. The ViewModel exposes state, derived properties, and user actions, while the underlying domain models and shared app/service objects provide the data needed for the screen. Because the ViewModel sits between the View and the data layer, the UI remains more declarative and easier to evolve screen by screen. That is the architectural purpose of MVVM in this codebase.

This pattern can be explored in more depth in the following sections:

### Why this pattern

This pattern is useful when the app has many interactive screens with local state, derived UI values, validation, and navigation flags that should not live directly in the SwiftUI body.

In our app, MVVM is the clearest and most consistently implemented architectural pattern.

Why this makes sense:

- SwiftUI views stay focused on layout and bindings.
- ViewModels hold screen state, computed values, and user actions.
- Models represent domain entities independently from screen layout.
- The pattern scales well across onboarding, search, profile, listings, product detail, and add-product flows.

### What problem this pattern solves in our app

The app has many screens that need more than static UI:

- onboarding needs validation and selected state,
- search needs filtering logic,
- home needs derived product groups,
- product detail needs formatted and derived values,
- add product needs step management and checklist validation,
- purchases need tab filtering,
- settings need local toggle state.

If all of this logic were written directly in SwiftUI views, the screens would become harder to test, harder to read, and harder to maintain.

With MVVM, the flow is:

- models define the domain entities,
- the ViewModel prepares screen state and derived values,
- the View binds to that state and triggers actions,
- updates are reflected reactively through `@Observable`.

This is the architectural value of MVVM in our app.

### Where this pattern is implemented

#### 1) Model layer

`Dinoapp/Models/Product.swift`  
`Dinoapp/Models/User.swift`  
`Dinoapp/Models/Purchase.swift`  
`Dinoapp/Models/Category.swift`  
`Dinoapp/Models/Condition.swift`  
`Dinoapp/Models/AppNotification.swift`

##### What to notice

These files define the app's domain entities and enums.

They model concepts such as:

- users,
- products,
- purchases,
- categories,
- conditions,
- notifications.

This is the Model part of MVVM.

#### 2) ViewModel layer

`Dinoapp/ViewModels/HomeViewModel.swift`  
`Dinoapp/ViewModels/SearchViewModel.swift`  
`Dinoapp/ViewModels/OnboardingViewModel.swift`  
`Dinoapp/ViewModels/ProductDetailViewModel.swift`  
`Dinoapp/ViewModels/ProfileViewModel.swift`  
`Dinoapp/ViewModels/PurchasesViewModel.swift`  
`Dinoapp/ViewModels/AddProductViewModel.swift`  
`Dinoapp/ViewModels/SettingsViewModel.swift`

##### What to notice

These ViewModels are annotated with `@Observable` and hold screen logic outside the View.

Examples of responsibilities:

- `SearchViewModel` stores `searchText`, `selectedCategory`, and computes `filteredProducts`.
- `OnboardingViewModel` stores form state and computes `isProfileValid`.
- `ProductDetailViewModel` exposes `seller`, `priceFormatted`, `copFormatted`, and `timeAgo`.
- `AddProductViewModel` manages step progression, image state, validation, and the review checklist.
- `PurchasesViewModel` filters purchases by active and completed tabs.

This is the ViewModel part of MVVM.

#### 3) View layer

`Dinoapp/Views/Home/HomeScreen.swift`  
`Dinoapp/Views/Search/SearchScreen.swift`  
`Dinoapp/Views/Onboarding/ProfileSetupScreen.swift`  
`Dinoapp/Views/ProductDetail/ProductDetailScreen.swift`  
`Dinoapp/Views/AddProduct/AddProductFlow.swift`

##### What to notice

These views own or receive their ViewModels and bind to their state.

Examples:

- `HomeScreen` owns `HomeViewModel` as `@State`.
- `SearchScreen` binds `DinoSearchBar` to `viewModel.searchText`.
- `ProfileSetupScreen` binds form fields to `OnboardingViewModel`.
- `ProductDetailScreen` stores `ProductDetailViewModel` and reads formatted values for the UI.
- `AddProductFlow` drives a three-step flow with `AddProductViewModel`, while child views such as `AddPhotosStep` and `ItemDetailsStep` receive the ViewModel through `@Bindable`.

This is the View part of MVVM.

#### 4) Example of how MVVM is consumed end to end

`Dinoapp/Views/Search/SearchScreen.swift` + `Dinoapp/ViewModels/SearchViewModel.swift`  
`Dinoapp/Views/Onboarding/ProfileSetupScreen.swift` + `Dinoapp/ViewModels/OnboardingViewModel.swift`  
`Dinoapp/Views/AddProduct/AddProductFlow.swift` + `Dinoapp/ViewModels/AddProductViewModel.swift`

##### What to notice

In Search:

- the View binds the search bar to `viewModel.searchText`,
- the ViewModel computes `filteredProducts`,
- the View renders the filtered result grid.

In Profile Setup:

- the View binds name, major, and course selections to the ViewModel,
- the ViewModel computes `isProfileValid`,
- the View disables or enables the completion button accordingly.

In Add Product:

- the ViewModel manages the current step and validation rules,
- child views read and mutate that state through bindings,
- the final review step renders checklist data derived from the ViewModel.

So the app is not mixing all screen logic into SwiftUI bodies.
It is consistently reusing the View -> ViewModel -> Model separation across the system.
