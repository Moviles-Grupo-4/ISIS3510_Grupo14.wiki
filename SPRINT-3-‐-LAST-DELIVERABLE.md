# Sprint 3 – App Implementation and Definition

---

# 1. Implemented Functionalities

## Flutter (Alejandra Fruto, Daniel Bolívar, Juan David Torres)

### Sprint 2 Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Nearby listings | Retrieves and displays listings based on user location | Juan David Torres |
| Weather advice | Provides contextual recommendations based on weather conditions | Juan David Torres |
| Forgot password | Allows users to reset password via backend flow | Juan David Torres |
| Maps integration | Displays interactive map for selecting pickup points | Juan David Torres |
| Voice messages (chat) | Enables recording, sending, and playing audio messages | Juan David Torres |
| Camara (create listing) | Enables users to capture photos or videos when creating a listing | Alejandra Fruto |
| Register | Allows users to create an account and access platform features  | Alejandra Fruto |
| Describe the listing with AI | Generates listing descriptions automatically using AI based on the image uploaded | Alejandra Fruto |
| Email notifications | Send emails updates through the purchase process | Alejandra Fruto |
| Featured for you section | Displays personalized listings based on the user's academic program (Question type 2) | Alejandra Fruto |
| Adaptive Brightness | Automatically adjusts screen brightness based on ambient lighting conditions | Daniel Bolivar |
| Log In              | Allows existing users to securely access their accounts using their credentials  | Daniel Bolivar |
| Related Listings    | Displays similar or relevant listings based on the item currently being viewed   | Daniel Bolivar |
| Smart Pricing       | Suggests optimal listing prices based on market trends, demand, and similar listings| Daniel Bolivar |


---

### Sprint 3 Newly Implemented Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Adaptive brightness persistence | Stores the user's adaptive brightness preference locally with SharedPreferences so the setting survives app restarts | All sub-team |
| Offline resource browsing cache | Caches resource listing and detail snapshots so recently loaded marketplace data can still be shown during intermittent connectivity | All sub-team |
| Authenticated image caching | Caches protected listing images using authenticated requests and CachedNetworkImage to reduce repeated network downloads | All sub-team |

---

## Swift (Juan Esteban Ríos, José Ovalle, Silvana Echeverry)

### Sprint 2 Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Nearby listings | Retrieves and displays listings based on user location | Juan Esteban Ríos |
| Weather advice | Provides contextual recommendations based on weather conditions | Juan Esteban Ríos |
| Maps integration | Displays interactive map for selecting pickup points | Juan Esteban Ríos |
| Voice messages (chat) | Enables recording, sending, and playing audio messages | Juan Esteban Ríos |
| AI Listing Generator (Smart Feature) | Generates product title, description, and category from an image using AI (Gemini), integrating media upload and inference flow | Silvana Echeverry |
| Camera Integration (Sensor) | Captures product images using the device camera and integrates them into the listing creation and AI pipeline | Silvana Echeverry |
| Featured for You (Business Question T2) | Displays personalized listings based on backend analytics (`isFeatured`) in a horizontal carousel | Silvana Echeverry |
| Chat Authentication (Biometric Gate) | Protects chat access using Face ID or device authentication layered over Firebase authentication | Silvana Echeverry |
| Adaptive Brightness | Automatically adjusts screen brightness based on ambient lighting conditions | José Ovalle |
| Log In              | Allows existing users to securely access their accounts using their credentials  | José Ovalle |
| Related Listings    | Displays similar or relevant listings based on the item currently being viewed   |  José Ovalle |
| Smart Pricing       | Suggests optimal listing prices based on market trends, demand, and similar listings|  José Ovalle |

---
### Sprint 3 Newly Implemented Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Saved Items (Wishlist) | Implemented a complete end-to-end Saved Items feature that allows users to favorite/unfavorite listings from both product detail and listing cards. The feature follows a local-first architecture on the frontend (SQLite + repository pattern with optimistic updates) and is fully integrated with the backend through new `/me/saved-items` endpoints. The backend persists a user-to-listing relationship, enforces idempotency, and emits analytics events (`listing_favorited`, `listing_unfavorited`) to BigQuery. Additionally, the feature was designed to support behavioral analysis by enabling tracking of post-save purchase conversions within a 7-day window. | Silvana Echeverry |
| Buyer–Seller Chat | Implemented a full listing-scoped chat feature that lets a buyer message the seller about a specific listing with a "Chat" icon button on the listing detail screen, and lets sellers reply from within an existing thread accessible via the dedicated Chat tab. Conversations are uniquely keyed by the `(buyer_id, seller_id, listing_id)` tuple with idempotent find-or-create on start, message pagination via cursor (`before=<msg_id>`), per-user unread counts, mark-as-read with `read_at` timestamping, and access enforced to participants only. The frontend follows MVVM with `@Observable` view models and adds a `ConversationsListScreen` (with unread badges, listing context, and pull-to-refresh) plus a `ChatThreadScreen` (composer, polling-based refresh every 5 s, locale-aware time labels, and read receipts). The backend exposes 6 REST endpoints under `/conversations` backed by a new `ChatService` mirroring the existing purchase service pattern, with chat persistence implemented in both the in-memory store and the SQL (PostgreSQL via SQLAlchemy) store using two new tables — `conversations` (indexed on `listing_id`, `buyer_id`, `seller_id`) and `messages` (indexed on `conversation_id` and `created_at`). Each new message also creates an in-app `message_received` notification with a deeplink to the conversation, reusing the existing notification infrastructure, and the entire surface is gated behind the standard authenticated user session. The backend is covered by 8 pytest cases (idempotent start, seller-cannot-start guard, two-way messaging with unread counts, mark-read, paginated history with cursor, non-participant access denial, and notification creation) — all passing alongside the existing 27-test suite. | Jose Ovalle |
---

<br>
<br>

# 2. Business Questions

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|------------|------------|----------|--------------|----------------|
| During which academic periods do users show increased browsing or purchasing activity? | Type 2 | Identifies peaks in activity aligned with academic periods | Browsing logs + transactions + calendar | Time-based aggregation | Timeline / bar chart | Alejandra Fruto |
| How can we combine users’ academic semester timeline with their past transaction history to predict high-probability purchasing periods and offer personalized promotional offers? | Type 5 | Increases sales through personalized timing strategies | User academic profile data, academic semester calendar, successful transaction history, product categories, prices, transaction timestamps, and promotion response events.| Join users with semester phases, aggregate historical purchases by academic program, semester phase, product category, and user segment, then score each segment with a purchase-probability model| ranked offer/transaction bars, and a promotional calendar with timing, category, offer, probability, expected transactions, and segment size. | Daniel Bolívar |
| Which payment methods have low adoption rates (<5%)? | Type 3 | Identifies underused payment methods | Transaction records | Aggregation by method | Pie / bar chart | Jose Ovalle |
| Does the “saved items” feature increase the likelihood of initiating a purchase request? | Type 3 | Evaluates effectiveness of saved items feature as an intent signal | Saved items + purchase requests | Cohort comparison | Conversion chart | Silvana Echeverry |
| What categories generate the highest number of successful transactions? | Type 4 | Identifies top-performing categories | Transactions + categories | Aggregation by category | Ranked bar chart | Juan David Torres |
| What is the lifetime value from repeat buyers? | Type 4 | Measures revenue from repeat users | Transaction history | Aggregation per user | Distribution chart | Juan Esteban Ríos |

---

<br>
<br>


# 3. Sprint 3 – Technical Strategies

## Flutter (Alejandra Fruto, Daniel Bolívar, Juan David Torres)

### Eventual Connectivity

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Code Reference | Implemented by |
|---------|-----------------|--------------|--------------------|---------------|----------------|
| Offline listing creation and intermittent connectivity | Local drafts, cached listings, no UI blocking | Queue-first + background sync + write-through refresh | Backend as source of truth, retry with stored errors | lib/core/offline/offline_listing_store.dart; lib/core/offline/offline_listing_store_io.dart; lib/core/offline/offline_listing_sync_service.dart; lib/features/resources/presentation/resource_editor_page.dart; lib/core/cache/listings_cache_service.dart; lib/app/di.dart | Juan David Torres |
| Offline / intermittent purchase flow (`request`, `accept`, `cancel`, `mark ready`) | Purchase actions are saved locally, user sees explicit English status messages, purchase lists/details can render from local cached data | Queue-first outbox + reconnect sync + local projection of purchase state + cached fallback reads | Backend remains source of truth; queued actions that fail with business-state errors are marked as `needs attention`; sensitive steps (`show pickup code`, `confirm order`) remain online-only | lib/features/purchases/data/services/purchase_sync_service.dart; lib/features/purchases/data/datasources/purchases_local_data_source.dart; lib/features/purchases/data/models/offline_purchase_models.dart; lib/features/purchases/presentation/purchases_controller.dart; lib/features/purchases/presentation/purchase_detail_page.dart; lib/features/purchases/presentation/purchase_flow_sheet.dart; lib/features/purchases/presentation/purchase_sync_widgets.dart; lib/app/app.dart; lib/app/di.dart | Alejandra Fruto |
| Offline marketplace browsing and resource details | Recently loaded resource lists, resource details, and authenticated images can be rendered from local snapshots/cache when the backend request fails | Cache-then-network + write-through refresh: successful remote reads and mutations update in-memory, Hive, SQLite/offline-store, and image caches | Backend remains source of truth; cached snapshots are replaced after successful remote calls, while stale in-memory entries expire through the resource snapshot cache TTL | lib/features/resources/data/repositories_impl/resource_repository_impl.dart; lib/core/cache/resource_snapshot_cache_service.dart; lib/features/resources/data/datasources/resources_cache_data_source.dart; lib/core/offline/offline_listing_store.dart; lib/core/offline/offline_listing_store_io.dart; lib/core/cache/authenticated_image_cache_manager.dart; lib/features/resources/presentation/authenticated_network_image.dart | Daniel Bolívar |

### Eventual Connectivity Showcase

#### Scenario 1: Offline listing creation and intermittent connectivity

In this scenario, the user creates a listing while the app does not have internet access. Instead of blocking the action or forcing the user to retry everything later, the app saves the listing locally and keeps it visible as pending. This allows the user to continue using the app naturally, with the confidence that their work was not lost.

The rationale behind this decision was to reduce frustration in a high-friction flow. Creating a listing requires effort: writing a title, description, price, and often attaching media. Losing that information because of a temporary connectivity issue would create a very poor experience. By saving the listing offline first and syncing it automatically later, the app prioritizes continuity and trust.

In the following image, the app shows the listing as pending and explicitly communicates that it will sync when internet connectivity returns.

<p align="center">
  <img src="https://github.com/user-attachments/assets/019fe047-f91f-42a0-bb8d-87e1ad181ad1" alt="Offline listing pending sync" width="320"/>
</p>

Finally, once connectivity is restored, the product uploads correctly.
<p align="center">
  <img src="https://github.com/user-attachments/assets/019fe047-f91f-42a0-bb8d-87e1ad181ad1" alt="Online listing pending sync" width="320"/>
</p>

<br>

#### Scenario 2: Offline / intermittent purchase flow (`request`, `accept`, `cancel`, `mark ready`)

In this scenario, the app supports temporary offline behavior during the purchase and sale flow. If the user loses connectivity, the app still allows them to view saved purchase activity and, for selected actions, save updates locally instead of failing immediately. The user is informed clearly about what is happening, for example whether they are seeing saved data, whether an action is waiting to sync, or whether they need to reconnect to complete a sensitive step.

The rationale here was to balance usability with transactional safety. Some actions such as requesting, accepting, cancelling, or marking a delivery as ready can be safely queued and synchronized later. However, highly sensitive steps such as revealing the pickup verification code or confirming the final order must remain online-only, because those actions depend on the latest backend state and must avoid inconsistencies. This design gives the user flexibility during unstable connectivity without compromising critical transaction integrity.

In the first image below, the app shows an offline view banner, making it clear that the user is currently seeing saved purchase information rather than fresh server data.

<p align="center">
  <img src="https://github.com/user-attachments/assets/65da74af-7cd2-49b7-9e17-b7f2cb1e1cd1" alt="Offline purchase activity view" width="320"/>
</p>

In the next image, a sale update is saved locally while offline. The screen and snackbar both explain that the action is waiting to sync and that the buyer will receive the pickup code only after synchronization succeeds.

<p align="center">
  <img src="https://github.com/user-attachments/assets/15fc089d-808e-464d-8b17-df71b7fe5131" alt="Sale update waiting to sync" width="320"/>
</p>

Finally, in the last image, once connectivity is restored, the queued update is synchronized automatically and the app confirms this to the user. At that point, the transaction moves forward to the next valid step in the purchase flow.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c118f0ad-04fd-4c35-976f-6fc161c400d1" alt="Synced purchase update" width="320"/>
</p>

<br>

#### Scenario 3: Offline Marketplace Browsing From Cached Listings

In this scenario, the user browses the marketplace or opens a resource detail page after the app has lost internet access. Instead of showing an empty screen or forcing the user to wait for the backend, the app uses previously cached resource listings and detail snapshots. This allows the user to keep exploring recently loaded marketplace content even during intermittent connectivity.

The rationale behind this decision was to make browsing feel reliable in a network-dependent flow. Users often compare listings, check prices, revisit details, and inspect product images before deciding whether to contact a seller or buy. Losing access to already viewed information because of a temporary connection issue would interrupt that process. By caching marketplace results, resource details, and authenticated images after successful online loads, the app prioritizes continuity, faster access, and user confidence when connectivity is unstable.

The listings appeared even though it lost connectivity and it was reloaded. It also can survive restarts. 
<p align="center">
  <img src="https://github.com/user-attachments/assets/ba14ff26-9efb-4817-8fe3-f96935908061" alt="Name ..." width="320"/>
</p>

The details of every item are cached so it can be viewed even if the connection is lost.
<p align="center">
  <img src="https://github.com/user-attachments/assets/283cb97c-c1f3-462e-9993-aa7da3f82395" alt="Name ..." width="320"/>
</p>


---

### Multi-threading / Concurrency

| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
| Futures + async/await + handlers | Prevent UI blocking and enable background operations | Non-blocking publish flow, background sync, sequential async execution | lib/features/resources/presentation/resource_editor_page.dart; lib/core/offline/offline_listing_sync_service.dart; lib/app/di.dart; lib/app/app.dart | Juan David Torres |
| Async cache and preference IO | Prevent UI blocking while restoring adaptive brightness settings and reading/writing resource caches during network fallback | Repository methods, cache data sources, and SharedPreferences access use `Future` + `async/await` to coordinate network requests, local reads, and write-through cache updates off the UI flow | lib/core/brightness/adaptive_brightness_local_data_source.dart; lib/core/brightness/adaptive_brightness_controller.dart; lib/features/resources/data/repositories_impl/resource_repository_impl.dart; lib/features/resources/data/datasources/resources_cache_data_source.dart; lib/core/offline/offline_listing_store_io.dart | Daniel Bolívar |

---

### Caching

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Code Reference | Implemented by |
|------|----------------|------------------|----------------------|---------------|----------------|
| LRU (memory) + SQLite (disk) | My Listings data and recent accesses | Custom LRU + SQLite | Invalidate after sync + write-through updates | lib/core/cache/lru_cache.dart; lib/core/cache/listings_cache_service.dart; lib/core/offline/offline_listing_store_io.dart; lib/app/di.dart | Juan David Torres |
| Persistent local purchase cache | Purchase list snapshots and purchase detail snapshots used when the device is offline or the request cannot reach the backend | Hive `Box<String>` + JSON serialization | Remote reads refresh cache when successful; queued local mutations update cache immediately; synced actions overwrite local projections with backend state | lib/features/purchases/data/datasources/purchases_local_data_source.dart; lib/features/purchases/data/services/purchase_sync_service.dart; lib/core/cache/hive_keys.dart; lib/app/di.dart | Alejandra Fruto |
| LRU memory + persistent resource snapshots | Resource listing query results and resource detail snapshots | Custom `LRUCache`, Hive resource cache, and SQLite/offline listing store | In-memory entries expire after 10 minutes; successful remote reads and resource mutations refresh both memory and disk snapshots | lib/core/cache/resource_snapshot_cache_service.dart; lib/core/cache/lru_cache.dart; lib/features/resources/data/repositories_impl/resource_repository_impl.dart; lib/features/resources/data/datasources/resources_cache_data_source.dart; lib/core/offline/offline_listing_store.dart; lib/core/offline/offline_listing_store_io.dart | Daniel Bolívar |
| Authenticated image disk cache | Protected resource images loaded with bearer-token headers | `cached_network_image` + `flutter_cache_manager` through `AuthenticatedImageCacheManager` | Cache manager keeps images for 14 days with a maximum of 250 cached objects; failed loads fall back to the existing image error UI | lib/core/cache/authenticated_image_cache_manager.dart; lib/features/resources/presentation/authenticated_network_image.dart; pubspec.yaml | Daniel Bolívar |


---

### Local Storage

| Type | What is Stored | Why | Implementation | Code Reference | Implemented by |
|------|----------------|-----|----------------|---------------|----------------|
| SQLite relational database | Drafts, photos, pickup points, cached listings | Offline support, persistence, performance | Normalized schema, foreign keys, CRUD operations, migrations | lib/core/offline/offline_listing_store.dart; lib/core/offline/offline_listing_store_io.dart; lib/core/offline/offline_listing_models.dart | Juan David Torres |
| Hive key-value storage | Cached purchases and pending purchase actions (`request`, `accept`, `cancel`, `mark ready`) | Persist purchase-flow state across app restarts and support eventual connectivity | Serialized JSON payloads stored in a dedicated purchases box; queue records include action type, payload, sync state, attempts, timestamps, and error metadata | lib/features/purchases/data/datasources/purchases_local_data_source.dart; lib/features/purchases/data/models/offline_purchase_models.dart; lib/core/cache/hive_keys.dart; lib/app/di.dart | Alejandra Fruto |
| SharedPreferences key-value storage | Adaptive brightness enabled/disabled preference | Persist a lightweight user setting across app restarts without requiring Hive initialization | `AdaptiveBrightnessLocalDataSource` reads and writes the `adaptive_brightness_enabled` boolean through SharedPreferences | lib/core/brightness/adaptive_brightness_local_data_source.dart; lib/core/brightness/adaptive_brightness_controller.dart; pubspec.yaml | Daniel Bolívar |
| SQLite/Hive resource snapshot storage | Cached resource listings by query key and cached resource detail snapshots | Support offline/intermittent browsing and detail screens after data has been loaded once | Offline listing store persists resource snapshots; resources cache data source stores query/detail payloads with dedicated cache keys | lib/core/offline/offline_listing_store.dart; lib/core/offline/offline_listing_store_io.dart; lib/features/resources/data/datasources/resources_cache_data_source.dart; lib/features/resources/data/repositories_impl/resource_repository_impl.dart; lib/core/cache/hive_keys.dart | Daniel Bolívar |

---

<br>

## Swift (Juan Esteban Ríos, Jose Ovalle, Silvana Echeverry)

### Eventual Connectivity

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Code Reference | Implemented by |
|---|---|---|---|---|---|
| Offline listing creation and intermittent connectivity | Listing drafts and media are saved locally, the listing appears in My Listings as Pending sync, and the UI does not block the user when publish fails due to connectivity. | Queue-first pending listing store + disk media storage + background sync on reconnect/app foreground + write-through cache after successful publish. | Backend remains source of truth. Offline/network failures stay pending and retry; 4xx/business failures are marked failed with stored error metadata. | Dinoapp/Persistence/ListingsLocalStore.swift; Dinoapp/Persistence/LocalListingEntities.swift; Dinoapp/Persistence/PendingMediaStore.swift; Dinoapp/Repositories/ListingsRepository.swift; Dinoapp/Services/SyncCoordinator.swift; Dinoapp/ViewModels/AddProductViewModel.swift; Dinoapp/ViewModels/ListingsViewModel.swift; Dinoapp/Views/Listings/ListingCard.swift; Dinoapp/Views/Listings/MyListingsScreen.swift; Dinoapp/DinoappApp.swift | Jose Alejandro Ovalle Villamil |
| Offline / intermittent purchase flow: request, accept, cancel, mark ready | Purchase requests/actions are saved locally, pending buyer requests appear as Pending sync, purchase lists/details can render cached data, and sensitive actions require reconnect. | Queue-first purchase action outbox + reconnect sync + local purchase projection + cache-first purchase repository. | Backend remains source of truth. Network/5xx failures stay queued; 4xx/business-state failures are marked failed. Sensitive steps such as revealing pickup code and final confirmation stay online-only. | Dinoapp/Persistence/ListingsLocalStore.swift; Dinoapp/Persistence/LocalListingEntities.swift; Dinoapp/Repositories/PurchasesRepository.swift; Dinoapp/Services/SyncCoordinator.swift; Dinoapp/ViewModels/PurchasesViewModel.swift; Dinoapp/ViewModels/SaleDetailViewModel.swift; Dinoapp/Views/ProductDetail/BuyFlowSheet.swift; Dinoapp/Views/Purchases/PurchaseCard.swift; Dinoapp/Views/Purchases/MyPurchasesScreen.swift; Dinoapp/Views/SaleDetail/SaleDetailScreen.swift | Jose Alejandro Ovalle Villamil |
| Offline marketplace browsing and product details | Recently loaded listings, product details, and product images are available from SQLite, memory, and disk cache when backend requests fail. UI shows a stale-cache notice when saved listings may not be up to date. | Cache-then-network + write-through refresh. Successful remote listing reads update SQLite and memory cache; images are cached in memory and disk with a 50 MB cap. | Backend remains source of truth. Cached snapshots are replaced after successful remote refresh; unavailable products fall back to cached/in-memory data or placeholder. | Dinoapp/Repositories/ListingsRepository.swift; Dinoapp/Persistence/ListingsLocalStore.swift; Dinoapp/Components/CachedAsyncImage.swift; Dinoapp/Components/DinoProductImage.swift; Dinoapp/Components/DinoProductCard.swift; Dinoapp/Components/OfflineCacheNotice.swift; Dinoapp/ViewModels/HomeViewModel.swift; Dinoapp/ViewModels/SearchViewModel.swift; Dinoapp/Views/Home/HomeScreen.swift; Dinoapp/Views/Search/SearchScreen.swift; Dinoapp/Views/ProductDetail/ProductDetailScreen.swift | Jose Alejandro Ovalle Villamil |

## Eventual Connectivity Showcase

  ### Scenario 1: Offline Listing Creation And Intermittent Connectivity

  In this scenario, the user creates a listing while the app does not have internet access, or while connectivity drops during
  publishing. Instead of losing the listing or forcing the user to restart the form, Dinoapp stores the listing payload and its
  images locally. The listing remains visible in My Listings with a Pending sync badge.

  The rationale behind this decision is that listing creation is a high-effort flow. The user may have already selected photos,
  written a title, added a description, chosen a category, and entered a price. Losing that work because of temporary
  connectivity would create a poor experience. By queueing the listing locally and publishing it later, the app preserves user
  effort and communicates clearly that the item is waiting to sync.

  When internet connectivity returns, the sync coordinator drains the pending listing queue. It creates the draft remotely,
  uploads the stored images, publishes the listing, removes the pending row, and refreshes the local listing cache.

<img width="453" height="943" alt="Screenshot 2026-04-25 at 3 15 02 AM" src="https://github.com/user-attachments/assets/7c1b9d16-f4a2-4065-83fb-e26b85709de1" />

<img width="464" height="938" alt="Screenshot 2026-04-25 at 3 16 05 AM" src="https://github.com/user-attachments/assets/e4d1f2f4-ecfb-40b2-b57a-1b268ca5361f" />

<img width="468" height="956" alt="Screenshot 2026-04-25 at 3 33 14 AM" src="https://github.com/user-attachments/assets/1b4fdf8e-7999-4cab-9a6e-96eea086c63a" />

<img width="464" height="951" alt="Screenshot 2026-04-25 at 3 33 32 AM" src="https://github.com/user-attachments/assets/97b6a8c6-c7c6-40da-b5cf-2bc070e13cd2" />



  ### Scenario 2: Offline / Intermittent Purchase Flow

  In this scenario, Dinoapp supports temporary offline behavior during purchase and sale workflows. Buyer purchase requests can
  be saved locally when offline, and the resulting local purchase appears in My Purchases with a Pending sync badge. Seller/
  buyer actions such as accept, reschedule, cancel, and mark ready can also be queued when connectivity is unavailable.

  The rationale is to balance usability with transaction safety. Some actions are safe to queue because they represent intent
  and can be validated by the backend later. However, sensitive actions such as revealing the pickup verification code and
  confirming the final purchase must remain online-only. Those steps depend on the latest backend state and should not be
  completed from stale local data.

  When connectivity returns, the purchase action outbox syncs in FIFO order. Successful actions update the cached purchase state
  and remove the queue row. Business-state failures are marked failed so they do not retry forever.

<img width="474" height="945" alt="Screenshot 2026-04-25 at 3 36 12 AM" src="https://github.com/user-attachments/assets/c1c1fc06-feb6-47d9-94be-b1d4d880f12a" />
<img width="455" height="927" alt="Screenshot 2026-04-25 at 3 36 25 AM" src="https://github.com/user-attachments/assets/d237e588-3875-42e4-b88f-3f0447f18831" />
<img width="469" height="957" alt="Screenshot 2026-04-25 at 3 36 39 AM" src="https://github.com/user-attachments/assets/18ef5297-12fa-4bf9-b483-d780266f0f50" />
<img width="481" height="948" alt="Screenshot 2026-04-25 at 3 36 53 AM" src="https://github.com/user-attachments/assets/20dbac6d-48b4-4939-bb56-449f15c0a305" />

  ### Scenario 3: Offline Marketplace Browsing From Cached Listings

  In this scenario, the user browses the marketplace or opens product details after losing internet access. Instead of showing
  an empty screen, Dinoapp uses previously cached listings from SQLite and cached images from disk. The app also shows a message
  explaining that saved listings are being displayed and may not be up to date.

  The rationale is that marketplace browsing should remain useful during unstable connectivity. Users often compare listings,
  revisit prices, inspect images, and open details before deciding what to buy. If the app has already loaded that information
  successfully, it should remain available during temporary network loss.

  When connectivity returns, the app refreshes listings from the backend and replaces cached snapshots with fresh data. Product
  images also survive relaunch because they are cached under Application Support with a disk size cap.

<img width="476" height="953" alt="Screenshot 2026-04-25 at 3 37 53 AM" src="https://github.com/user-attachments/assets/16725222-fd06-41df-a4cd-030837746162" />
<img width="461" height="939" alt="Screenshot 2026-04-25 at 3 38 12 AM" src="https://github.com/user-attachments/assets/a32c8b96-be86-4ba0-91f1-4c145021089d" />
<img width="458" height="941" alt="Screenshot 2026-04-25 at 3 38 23 AM" src="https://github.com/user-attachments/assets/83487ffb-90a0-496f-8afd-380c1f26baca" />


### Multi-threading / Concurrency

| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
| IO + Main Thread Separation | To prevent UI blocking and ensure smooth user experience while performing network operations | The ViewModel is annotated with `@MainActor` so all UI state updates happen on the main thread, while network requests (`URLSession`) run asynchronously on a background IO thread via `async/await` | `HomeViewModel.load()` and `APIClient.request()` | Silvana Echeverry |
| Multiple coroutines, one inside the other and using Input/Output | To handle a multi-step AI pipeline where image upload, processing, and AI generation depend on each other without blocking execution | Implemented as a chain of async operations: first coroutine uploads the image (`uploadListingSuggestionMedia` → multiple network I/O calls), then a second coroutine triggers AI generation (`generateListingWithAI` → POST `/ai/generate-listing`). On the backend, this triggers additional nested async operations: image retrieval (disk/cloud I/O) + Gemini API call (network I/O) + response parsing | `AddProductViewModel.generateListingWithAI()`, `APIClient.uploadListingSuggestionMedia()`, `APIClient.generateListing()`, `AIListingService.generate_listing()` | Silvana Echeverry |
| Multiple coroutines, one inside the other and using Input/Output | Given that a change in location/weather, will probably generate new notifications. After changes, notifications are checked. | It is implemented as a task inside a task inside a .onChange() | Inside the body from the HomeScreenView.swift | Juan Ríos |
| One input/output and one in main | To prevent the rendering of the map overtaking and slowing the overall UI loading, a secondary thread is built. | It is implemented as a thread with a boolean (showMap), which is created onAppear(). | Inside ProductDetailScreen.swift | Juan Ríos |
---

### Caching


| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Code Reference | Implemented by |
|------|----------------|------------------|----------------------|---------------|----------------|
| In-memory LRU Cache | Listings (`[Product]`) based on query parameters (search, category, limit, offset) | `NSCache<NSString, NSArray>` | Cache-then-network: returns cached data immediately (if available) and refreshes in background; eviction handled automatically by NSCache under memory pressure | `APIClient.fetchListings()` and cache helpers | Silvana Echeverry |
| KingFisher Images | All Images in the App | KingFisher | Eviction with LRU or after 7 days. | Present in DinoProductImage.swift and KingFisherImageView.swift | Juan Ríos |
| LRU Caching | Get API Requests and responses | Custom implementation | Least Recently Used, if cache exceeds 50MB | Present in APIClient.swift | Juan Ríos |
---


### Local Storage

| Type | What is Stored | Why | Implementation | Code Reference | Implemented by |
|------|----------------|-----|----------------|---------------|----------------|
| Relational Local Database (SQLite) | Listings and Users with a many-to-one relationship (listings → seller), including sync metadata (`cached_at`, `last_synced_at`) | Enable offline access, reduce redundant API calls, improve load performance, and centralize data across Home, Search, and My Listings | Native SQLite3 database with `listings` and `users` tables, foreign key constraints, indexes, TTL (24h), max 200 records, and a `ListingsRepository` implementing a local-first strategy with conditional backend sync | Dinoapp/Persistence/ListingsLocalStore.swift, Dinoapp/Repositories/ListingsRepository.swift | Silvana Echeverry |
| Relational Local Database (SQLite) | API Frequent Requests | This reduces latency by getting fast responses for frequent queries. | Native SQLite3 database. | Present in SQLiteCacheManager.swift | Juan Ríos |
| UserDefaults | Whether on-boarding has been done previously. | It helps redirect between login and signup, in-lieu of the user doing it manually. | Native UserDefaults. | Present in AppState.swift | Juan Ríos |

<br>
<br>

# 4. Ethics Video
https://youtu.be/6qNnw039cfY
