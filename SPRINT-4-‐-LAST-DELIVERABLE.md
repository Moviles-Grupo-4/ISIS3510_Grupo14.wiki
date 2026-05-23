# Sprint 4 Wiki Documentation

# 1. Value Proposition
DINO is a trusted, intelligent, and context-aware marketplace designed specifically for the Universidad de los Andes community. Unlike generic platforms such as Facebook Marketplace or WhatsApp groups, DINO combines verified university identities, personalized recommendations, integrated communication, AI-assisted listing creation, and offline resilience to simplify and improve student-to-student transactions.

The platform creates value mainly through five key areas:

- **Trust and Safety:**  
  Verified university accounts, seller ratings, listing-scoped chat, and secure purchase flows reduce uncertainty and improve confidence during transactions.

- **Smart and Personalized Experience:**  
  Features such as AI-generated listing descriptions, smart pricing, nearby listings, weather-aware recommendations, and the “Featured for You” section provide a personalized and efficient marketplace experience.

- **Data-Driven Personalization:**  
  Through implemented business questions and BigQuery analytics, the app identifies behavioral patterns and academic preferences to recommend more relevant products and improve user engagement.

- **Reliability Under Connectivity Problems:**  
  Offline browsing, cached listings, local-first synchronization, and queued purchase actions allow users to continue interacting with the marketplace even during intermittent connectivity.

- **Marketplace Efficiency and Sustainability:**  
  DINO helps students quickly buy and sell second-hand products, reducing waste, lowering costs, and encouraging the reuse of academic and personal items within the university ecosystem.

The implemented business questions directly support this value proposition by enabling:
- Personalized recommendations
- Behavioral analysis
- Feature evaluation
- Purchase prediction
- Transaction optimization

The proposed revenue model aligns with the value delivered:
- **Sales commissions** on successful transactions,
- and **Contextual advertising** targeted to student needs and academic behavior.

Overall, DINO transforms fragmented and low-trust student exchanges into a secure, personalized, and intelligent marketplace experience tailored specifically to university life.

---
<br>
<br>

# 2. Implemented Functionalities and Design Details

This section lists all the functionalities implemented in the project, clearly differentiating which features correspond to Sprint 2, Sprint 3, and Sprint 4.

## Flutter (Alejandra Fruto, Daniel Bolívar, Juan David Torres)

### Functionalities Implemented in Sprint 2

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
| Log In              | Allows existing users to access their accounts using their credentials securely | Daniel Bolivar |
| Related Listings    | Displays similar or relevant listings based on the item currently being viewed   | Daniel Bolivar |
| Smart Pricing       | Suggests optimal listing prices based on market trends, demand, and similar listings| Daniel Bolivar |


### Functionalities Implemented in Sprint 3

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Adaptive brightness persistence | Stores the user’s adaptive brightness preference locally with SharedPreferences so the setting survives app restarts. | Daniel Bolívar |
| Offline resource browsing cache | Caches resource listing and detail snapshots so recently loaded marketplace data can still be shown during intermittent connectivity. | Daniel Bolívar |
| Authenticated image caching | Caches protected listing images using authenticated requests and CachedNetworkImage to reduce repeated network downloads. | Daniel Bolívar  |
| Chat offline cache & pending queue | Persists recent conversation snapshots and outgoing messages locally; outgoing messages are queued with delivery status and automatically retried when connectivity is restored. | Juan David Torres |
| `My listings` — pending uploads view & sync status | `My listings` shows locally-created or edited listings that are pending upload, with per-item sync status, edit/delete actions, and automatic upload-on-connectivity with conflict hints. | Juan David Torres |
| Create-listing eventual connectivity strategy | The create-listing flow stores media and metadata locally when offline, uploads assets and metadata in background on reconnect, and surfaces progress, errors, and manual retry controls to the user. | Juan David Torres |
| Edit profile name and major | Allows users to update their display name and academic program from Edit Profile. If the user is offline, the app stores the pending profile update locally, applies it optimistically to the session, and syncs it when internet returns. | Alejandra Fruto  |
| Saved items / liked listings | Allows users to save or unsave listings. When offline, the app stores pending save/unsave actions locally and later syncs them with the backend, keeping the saved listings view usable with cached data. | Alejandra Fruto |
| Peak week push notification settings | Allows users to configure peak week alert preferences, including enabling/disabling alerts and choosing the notification time. If changes are made offline, preferences are saved locally and synced when connectivity returns. | Alejandra Fruto |

### Functionalities Implemented in Sprint 4

| Feature | Description | Implemented by |
|--------|-------------|----------------|
| Add comments to post | Implemented a dedicated view allowing users to submit and view comments on a post. The data persistence is handled via a local storage strategy utilizing SQLite to ensure reliable data management and a seamless user flow. | Daniel Bolivar |
| Personal Analytics Dashboard | Implemented a personalized analytics dashboard inside the Profile section that provides users with historical insights about their marketplace activity, listings, and interactions. The feature uses advanced multithreading with nested IO coroutines for parallel data retrieval, along with NSCache/LRU caching and eventual connectivity strategies to support offline-first behavior, progressive loading, stale-while-revalidate updates, and optimized rendering performance. | Juan D. Torres |
| Edit profile picture | Implemented profile picture editing from the Profile section. Users can select a new image, preview it immediately, and save it even when offline. The app stores the pending avatar locally and syncs it later by uploading the image first and then updating the remote profile URL once connectivity returns. | Alejandra Fruto |
| Compare listings | Implemented a comparison view from Search where users can select two marketplace listings and compare price, condition, category, seller, status, favorites, views, photos, pickup location, update date, and description. The feature supports eventual connectivity by using cached listings offline and refreshing automatically when the connection returns. | Alejandra Fruto |

***

## Swift (Juan Esteban Ríos, José Ovalle, Silvana Echeverry)

### Functionalities Implemented in Sprint 2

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


### Functionalities Implemented in Sprint 3

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Saved Items (Wishlist) | Implemented a complete end-to-end Saved Items feature that allows users to favorite/unfavorite listings from both product detail and listing cards. The feature follows a local-first architecture on the frontend (SQLite + repository pattern with optimistic updates) and is fully integrated with the backend through new `/me/saved-items` endpoints. The backend persists a user-to-listing relationship, enforces idempotency, and emits analytics events (`listing_favorited`, `listing_unfavorited`) to BigQuery. Additionally, the feature was designed to support behavioral analysis by enabling tracking of post-save purchase conversions within a 7-day window. | Silvana Echeverry |
| Buyer–Seller Chat | Implemented a full listing-scoped chat feature that lets a buyer message the seller about a specific listing with a "Chat" icon button on the listing detail screen, and lets sellers reply from within an existing thread accessible via the dedicated Chat tab. Conversations are uniquely keyed by the `(buyer_id, seller_id, listing_id)` tuple with idempotent find-or-create on start, message pagination via cursor (`before=<msg_id>`), per-user unread counts, mark-as-read with `read_at` timestamping, and access enforced to participants only. The frontend follows MVVM with `@Observable` view models and adds a `ConversationsListScreen` (with unread badges, listing context, and pull-to-refresh) plus a `ChatThreadScreen` (composer, polling-based refresh every 5 s, locale-aware time labels, and read receipts). The backend exposes 6 REST endpoints under `/conversations` backed by a new `ChatService` mirroring the existing purchase service pattern, with chat persistence implemented in both the in-memory store and the SQL (PostgreSQL via SQLAlchemy) store using two new tables — `conversations` (indexed on `listing_id`, `buyer_id`, `seller_id`) and `messages` (indexed on `conversation_id` and `created_at`). Each new message also creates an in-app `message_received` notification with a deeplink to the conversation, reusing the existing notification infrastructure, and the entire surface is gated behind the standard authenticated user session. The backend is covered by 8 pytest cases (idempotent start, seller-cannot-start guard, two-way messaging with unread counts, mark-read, paginated history with cursor, non-participant access denial, and notification creation) — all passing alongside the existing 27-test suite. | Jose Ovalle |
---

### Functionalities Implemented in Sprint 4

| Feature | Description | Implemented by |
|--------|------------|----------------|
| **Profile Avatar Upload & Caching** | Allows users to upload and update a personal profile picture. Profile images are asynchronously downloaded and cached locally using KingFisher memory and disk caching, reducing repeated network requests and improving loading performance across the app. | Silvana Echeverry |
| **Personal Analytics Dashboard** | Implemented a personalized analytics dashboard inside the Profile section that provides users with historical insights about their marketplace activity, listings, and interactions. The feature uses advanced multithreading with nested IO coroutines for parallel data retrieval, along with NSCache/LRU caching and eventual connectivity strategies to support offline-first behavior, progressive loading, stale-while-revalidate updates, and optimized rendering performance. | Silvana Echeverry |
| **User Profile Screen** | Implemented a complete public user profile screen that allows users to view seller information, marketplace statistics, ratings, and active listings. The feature uses a local relational database for offline persistence and fast profile restoration, improving navigation performance and reducing repeated backend fetches. | Silvana Echeverry |
| **Recently Viewed Listings** | Tracks and stores recently viewed marketplace listings locally, allowing users to quickly revisit products they explored previously. The feature asynchronously persists listing metadata using lightweight local key-value storage while the UI updates on the main thread, preventing interface blocking during navigation and state restoration. | Silvana Echeverry |
| **Pending Offline Media File Store** | Implements a persistent local media storage system for offline listing creation and deferred uploads. Images and media files are physically stored on disk using FileManager, allowing the app to preserve pending uploads across app restarts and unstable connectivity conditions. The feature supports retry flows, offline persistence, and asynchronous media restoration during synchronization. | Silvana Echeverry |
| **Post Comments** | Implemented a dedicated comments flow for marketplace posts/listings, allowing users to preview the latest comments from the post detail screen and open a full comments view with the complete thread and a text input for adding new comments. The feature uses SQLite as a local relational storage strategy to cache comments per listing, render previously loaded comments while offline, and store newly created comments as pending sync records when connectivity is unavailable or the backend request fails. Pending comments are shown immediately in the UI with a sync state and are later uploaded through the existing synchronization coordinator when connectivity returns, replacing the local pending record with the backend-confirmed comment. This provides eventual connectivity, offline persistence, fast restoration, and a seamless user flow for post discussions. | Jose Alejandro Ovalle Villamil |
---


# 3. Business Questions

This section describes the Business Questions implemented in each sprint. Each Business Question is connected to the app’s purpose, collected data, and expected value for the user or business.

## Business Questions from Sprint 2

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|-------------|-------------|----------|---------------|----------------|
| BQ1 — Daily Active Users (DAU) | Metric (time series) | Counts unique active users per day to monitor adoption and retention trends. | `vw_daily_active_users` (BigQuery view over `events` table) | Server-side SQL against `vw_daily_active_users`, time-series aggregation and rolling windows | Line chart + metric card with date range selector | Juan David Torres |
| BQ2 — Average Session Duration by User | Metric / Distribution | Measures average session length per user to evaluate engagement quality. | `vw_avg_session_duration_by_user` (derived from `session_started`/`session_ended`) | SQL aggregation of `duration_seconds` per user, percentile summaries | Bar chart (avg) + distribution histogram and tabular summary | Silvana Echeverry |
| BQ3 — Engagement Time by Category | Breakdown / Comparison | Shows total engagement time broken down by content/category to surface high-value categories. | `vw_engagement_time_by_category` (BigQuery view) | Group-by category, sum durations, optional normalization per active user | Stacked/clustered bar chart and sortable table | José Ovalle |
| BQ4 — Program Category Views → Purchases | Conversion funnel / Ratio | Compares category-level view counts to purchase counts to measure conversion effectiveness. | `vw_program_category_views_purchases` (views joining view and purchase events) | Join & aggregate views vs purchases, compute conversion rates and confidence intervals | Grouped bar chart (views vs purchases) + conversion rate table | Alejandra Fruto |
| BQ5 — Feature Usage & Abandonment | Funnel / Retention | Analyzes feature entry vs drop-off points to identify abandonment hotspots. | `vw_feature_usage_abandonment` (stepwise event counts) | Funnel-stage aggregations, cohort retention queries, and drop-off rate calculations | Funnel visualization + stepwise table with percentages | Daniel Bolívar |
| BQ6 — Chat Impact on Transactions | Cohort / Attribution | Evaluates whether chat interactions increase transaction completion and average order value. | `vw_chat_impact_on_transactions` (cohorted view derived from chat and transaction events) | Cohort analysis (chat vs no-chat), conversion rate and AOV comparisons, regression controls | Comparative bar chart + cohort table with statistical summary | Juan Esteban Ríos |

## Business Questions from Sprint 3

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|------------|------------|----------|--------------|----------------|
| During which academic periods do users show increased browsing or purchasing activity? | Type 2 | Identifies peaks in activity aligned with academic periods | Browsing logs + transactions + calendar | Time-based aggregation | Timeline / bar chart | Alejandra Fruto |
| How can we combine users’ academic semester timeline with their past transaction history to predict high-probability purchasing periods and offer personalized promotional offers? | Type 5 | Increases sales through personalized timing strategies | User academic profile data, academic semester calendar, successful transaction history, product categories, prices, transaction timestamps, and promotion response events.| Join users with semester phases, aggregate historical purchases by academic program, semester phase, product category, and user segment, then score each segment with a purchase-probability model| ranked offer/transaction bars, and a promotional calendar with timing, category, offer, probability, expected transactions, and segment size. | Daniel Bolívar |
| Which payment methods have low adoption rates (<5%)? | Type 3 | Identifies underused payment methods | Transaction records | Aggregation by method | Pie / bar chart | Jose Ovalle |
| Does the “saved items” feature increase the likelihood of initiating a purchase request? | Type 3 | Evaluates effectiveness of saved items feature as an intent signal | Saved items + purchase requests | Cohort comparison | Conversion chart | Silvana Echeverry |
| What categories generate the highest number of successful transactions? | Type 4 | Identifies top-performing categories | Transactions + categories | Aggregation by category | Ranked bar chart | Juan David Torres |
| What is the lifetime value from repeat buyers? | Type 4 | Measures revenue from repeat users | Transaction history | Aggregation per user | Distribution chart | Juan Esteban Ríos |

## Business Questions from Sprint 4

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|---|---|---|---|---|---|---|
| Which product categories should be recommended to students from each academic program based on purchase behavior and engagement signals? | Type 5 | Helps personalize recommendations based on academic program and purchase behavior. | Marketplace analytics events, purchases, saved items, user academic program data | BigQuery analytics pipeline with aggregation and recommendation scoring | Recommendation dashboard with category ranking by academic program | Daniel Bolivar |
| Do users who receive personalized notifications open listings more frequently? | Type 2 | Measures whether personalized notifications improve engagement with marketplace products. | Notification events, listing open events, user interaction analytics | Event-driven analytics pipeline with engagement correlation analysis | Engagement comparison charts before and after notifications | Juan Esteban Rios |
| Which product categories and conditions have the highest smart pricing acceptance rate? | Type 3 | Helps evaluate where Smart Pricing is most useful by measuring how often users apply generated price suggestions during listing creation. | `smart_pricing_suggested` and `smart_pricing_accepted` analytics events, listing creation flow metadata, category, condition, suggested price, comparable counts | BigQuery analytics pipeline that matches accepted suggestions to generated suggestions through `suggestion_id`, groups outcomes by category and condition, and calculates acceptance and rejection rates | Smart Pricing acceptance dashboard with overall acceptance, rejected suggestions, best-performing category/condition segment, acceptance-rate charts, and segment detail metrics | José Alejandro Ovalle Villamil |
| What percentage of listings created with AI are successfully published? | Type 3 | Measures whether the AI Listing Generator reduces abandonment during listing creation. | AI-generated listing events, draft listings, published listing events | Funnel analytics pipeline tracking listing completion stages | Funnel conversion visualization for AI-generated listings | Alejandra Fruto |
| Which categories receive the highest number of saved items? | Type 4 | Helps identify products with high purchase interest and potential demand. | Saved items events, listing categories, user interaction analytics | Aggregation pipeline using saved-item engagement metrics | Category popularity charts based on saved-item counts | Silvana Echeverry |
| Which listings generate the highest number of chat conversations? | Type 4 | Helps identify products that create the most buyer engagement and interaction. | Chat conversation events, listing interaction analytics | Messaging analytics pipeline with listing engagement aggregation | Top-engagement listings dashboard with conversation metrics | Juan David Torres |

---
<br>
<br>

# 4. Technical Strategies

This section explains the main technical strategies used in the app, including connectivity, local storage, multi-threading, and caching.

## Flutter (Alejandra Fruto, Daniel Bolívar, Juan David Torres)

### Eventual Connectivity Strategies

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Code Reference | Implemented by |
|---|---|---|---|---|---|
| Compare two listings from Search | If there is no internet, the comparison view loads cached listings. If the scoped search/category cache is empty, it falls back to all cached marketplace listings and filters locally. | Listens to connectivity; when internet comes back, it silently refreshes listings. | Read-only feature, so there is no write conflict. Remote data replaces/refreshes cached data when available. | `compare_listings_page.dart`, `offline_listing_store_io.dart`, `resources_cache_data_source.dart` | Alejandra Fruto |
| Edit profile photo offline | The user can pick a new profile photo without internet. The image is previewed immediately and saved as a pending local profile update. | When internet returns, `ProfileSyncService` uploads the pending avatar first, gets the remote `downloadUrl`, then updates the profile with that URL. It also tries to sync on app startup if internet is already available. | Last pending profile update wins because the pending profile update is stored under one local key. Once sync succeeds, the pending update is cleared. | `edit_profile_page.dart`, `profile_pending_update_store.dart`, `user_repository_impl.dart`, `profile_sync_service.dart`, `authenticated_network_image.dart` | Alejandra Fruto |
| Add comments to a post/listing while offline or with an unstable backend. | The comment is saved locally in SQLite as pending and shown from the local store with the rest of the post comments. | `ResourceCommentsSyncService` listens to connectivity changes and also retries periodically. When the app is online, it posts pending comments to the backend and replaces the local pending row with the remote comment. | Comments are create-only in this flow, so conflicts are handled by replacing the temporary local comment id with the backend id. Failed sync attempts keep the pending row and store `last_error` for retry. | `resource_comment_repository_impl.dart:83`, `resource_comment_repository_impl.dart:147`, `resource_comments_local_data_source_io.dart:70`, `resource_comments_local_data_source_io.dart:153`, `resource_comments_sync_service.dart:34`, `resource_comments_sync_service.dart:56`, `resource_comments_sync_service.dart:71`, `app.dart:48`, `app.dart:179` | Daniel Bolívar |

### Eventual Connectivity Showcase

#### Scenario: Compare two listings from Search
In this scenario, the user wants to compare two listings while the app does not have internet access. Instead of blocking the comparison view, the app loads the listings that were previously cached on the device. This allows the user to keep browsing and evaluating products even when connectivity is temporarily unavailable.

The rationale behind this decision is that comparing listings is a read-only action. The user is not modifying remote data, so there is no need to stop the flow just because the network is down. By using cached marketplace data, the app keeps the experience useful and continuous during intermittent connectivity.

In the image, the app clearly communicates that it is in offline mode and that the user can choose from cached listings. The selected products are still displayed with their main attributes, such as price, condition, and category, so the user can continue making a decision. Once the connection returns, the view refreshes automatically to use the latest marketplace data.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5e395463-2772-4ad3-9946-3e7a696e3f96" alt="Compare two listings from Search" width="320"/>
</p>

#### Scenario: Add a comment offline

In this scenario, the user opens a marketplace listing, enters the comments screen, and writes a comment while the app has no internet connection. The app does not block the action or force the user to wait until the connection returns. Instead, it saves the comment locally in SQLite as a pending comment and shows it immediately in the comments list, creating an optimistic experience where the user can continue interacting with the listing normally.

The rationale behind this decision is that writing a comment is a low-risk action from the user’s perspective, but it is important for the app to preserve the message even if the network is unstable. If the user posts a comment offline, the app stores both the visible comment and a pending create action. When connectivity returns, the background sync service sends the pending comment to the backend, receives the remote comment, and replaces the temporary local comment with the synchronized version.

In the interface, the pending comment remains visible while the app waits for a stable connection. Once synchronization succeeds, the app refreshes the comments for that listing, updates the local cache, and shows a notification confirming that the comment was synced successfully. This gives the user confidence that their comment was not lost, while still being transparent about the delayed synchronization process.

First the user enters a listing and enters the comment section

<img width="320" alt="Screenshot_2026-05-22-23-25-29-981_com example dinoapp" src="https://github.com/user-attachments/assets/2e165c54-615f-48f4-9dc5-df2f8ff5a2cc" />

<img width="320" alt="Screenshot_2026-05-22-23-26-05-710_com example dinoapp" src="https://github.com/user-attachments/assets/e89beb4f-7e67-485c-9bd2-9ddbf3bc4218" />

Then we turn off the internet and data to simulate an event where the user losses connection.
<img width="320" alt="Screenshot_2026-05-22-23-26-10-882_com example dinoapp" src="https://github.com/user-attachments/assets/f82d832a-4821-4800-8339-5bb9d6174a39" />

Now the user makes a comment

<img width="320" alt="Screenshot_2026-05-22-23-26-30-882_com example dinoapp" src="https://github.com/user-attachments/assets/8263ad69-8eff-4a8b-9c9e-ffd8d45739c5" />

Then we turn on the internet to simulate when the connection gets back

<img width="320" alt="Screenshot_2026-05-22-23-26-45-296_com example dinoapp" src="https://github.com/user-attachments/assets/c3f2abb6-3e1b-4911-a92d-b049a795e245" />

Then the app notifies us that it synced succesfully

<img width="320" alt="Screenshot_2026-05-22-23-26-46-980_com example dinoapp" src="https://github.com/user-attachments/assets/1f557533-3d73-4e09-a996-ce0504765e3d" />

#### Scenario: Edit profile photo offline 
In this scenario, the user edits their profile while the app is offline. The user can change their name, academic program, and profile picture without being forced to wait for internet access. The app saves those changes locally and shows them immediately in the interface, creating an optimistic experience where the user sees the update right away.

The rationale behind this decision is that profile editing is a low-risk action from the user’s perspective, but it is important for the app to preserve the change. If the user selects a new profile picture offline, the app stores the image locally as a pending update. When connectivity returns, the app uploads the image first, receives the remote image URL, and then updates the user profile in the backend.

In the image, the app shows a clear offline banner explaining that profile changes will be saved and synced once the user is back online. This gives the user confidence that their changes are not lost, while still being transparent about the delayed synchronization process.
<p align="center">
  <img src="https://github.com/user-attachments/assets/e6f449df-44e6-42f8-874d-b4bc95785b15" alt="Edit profile photo" width="320"/>
</p>



### Local Storage Strategies
| Type | What is Stored | Why | Implementation | Code Reference | Implemented by |
|------|----------------|-----|----------------|---------------|----------------|
| BD local storage | Cached marketplace listings by query/category.| Lets Compare Listings work offline with previously loaded listings. | SQLite table `resource_query_cache`; listings are saved as JSON payloads and loaded by `cache_key`. | `offline_listing_store_io.dart:91`, `offline_listing_store_io.dart:623`, `offline_listing_store_io.dart:653`| Alejandra Fruto|
|BD llave/valor, Hive | Cached listings payloads and current user session, including `avatarUrl`| Keeps user/profile data available after closing and reopening the app. | Hive boxes are opened at startup; `ResourcesCacheDataSource` stores resource JSON and `AuthLocalDataSource` stores the current session. | `di.dart:163`, `di.dart:166`, `resources_cache_data_source.dart:24`, `auth_local_data_source.dart:14`, `auth_local_data_source.dart:17` | Alejandra Fruto |
| Preferences / DataStore | Pending profile update JSON: `name`, `major`, `avatar_url`, `updated_at`. | Allows profile changes to survive while offline and sync later. | `SharedPreferences` stores one pending profile update under `pendingProfileUpdate`.| `profile_pending_update_store.dart:91`, `profile_pending_update_store.dart:99`, `profile_pending_update_store.dart:111` | Alejandra Fruto |
| BD local storage, SQLite | Post comments and pending comment-create actions. | Allows users to read cached comments and add comments while offline. | SQLite database `post_comments.db` stores comments in `post_comments` and the offline queue in `pending_comment_creates`. Pending comments use `is_pending` until sync completes. | `resource_comments_local_data_source_io.dart:24`, `resource_comments_local_data_source_io.dart:38`, `resource_comments_local_data_source_io.dart:70`, `resource_comments_local_data_source_io.dart:84`, `resource_comments_local_data_source_io.dart:153`, `resource_comments_local_data_source_io.dart:196` | Daniel Bolívar |


### Multi-threading /Concurrency Strategies

| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
| Parallel async coroutines (parallel fetch) | Reduce end-to-end latency by fetching multiple data sources concurrently (summary, cohorts, charts). | Use Future-based async functions and `Future.wait` to run multiple HTTP/DB calls in parallel, then merge results. UI awaits combined result or renders partial data as it arrives. | profile_statistics_repository_impl.dart, profile_statistics_repository_impl.dart | Juan David Torres |
| Isolates for CPU-bound aggregation | Offload heavy JSON parsing and aggregation to avoid UI jank on the main thread. | Use `compute()` (or explicit `Isolate`) to run aggregation/rollups and return summarized payloads to the main isolate. | profile_statistics_repository_impl.dart | Juan David Torres |
| Future con async/await | Keeps UI responsive while loading listings, checking connection, picking image, uploading image, and updating profile. (This is implemented for editing the profile picture and comparing listings) | `_loadListings()`, `_pickAvatar()`, `_save()`, and `_uploadAvatarIfNeeded()` use `async / await`. | `compare_listings_page.dart:214`, `compare_listings_page.dart:223`, `edit_profile_page.dart:235`, `edit_profile_page.dart:271`, `edit_profile_page.dart:322` | Alejandra Fruto |
| Future con handler | Runs profile sync in the background and handles success, error, and cleanup.  (This is implemented for editing the profile picture) | Uses `.then(...)`, `.catchError(...)`, and `.whenComplete(...)` after `syncPendingUpdate()`. | `profile_sync_service.dart:182`, `profile_sync_service.dart:184`, `profile_sync_service.dart:187`, `profile_sync_service.dart:194` | Alejandra Fruto |
| Background async handler for comment sync | Keeps the UI responsive while pending post comments are uploaded after reconnecting. | The sync service listens to `watchOnline()`, retries with `Timer.periodic`, and runs `syncPendingCreates()` through `unawaited(...).then(...).catchError(...).whenComplete(...)`. | `resource_comments_sync_service.dart:39`, `resource_comments_sync_service.dart:44`, `resource_comments_sync_service.dart:56`, `resource_comments_sync_service.dart:103`, `resource_comments_sync_service.dart:104`, `resource_comments_sync_service.dart:109`, `resource_comments_sync_service.dart:116` | Daniel Bolívar |
| Async controller for post comments | Avoids blocking the comments screen while loading or adding comments. | `ResourceCommentsController` starts loading comments asynchronously and uses `async / await` for load and add operations. | `resource_comments_controller.dart:19`, `resource_comments_controller.dart:26`, `resource_comments_controller.dart:37`, `post_comments_page.dart:99`, `post_comments_page.dart:115` | Daniel Bolívar |


### Caching Strategies

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Code Reference | Implemented by |
|------|----------------|------------------|----------------------|---------------|----------------|
| In-memory LRU | Profile statistics snapshots (most-recent queries) | Custom `LRUCache` implementation | Capacity-based eviction (LRU) + explicit TTL check in service | lru_cache.dart, profile_statistics_cache_service.dart | Juan David Torres |
| NetworkCachedImage | Listing images in comparison and profile avatars. This is used for the comparing listings feature.  | `CachedNetworkImage`, wrapped by `AuthenticatedNetworkImage`, with `AuthenticatedImageCacheManager`. | Cache key is based on image URL. New uploaded avatar URL causes a new cache entry. Cache manager also uses stale period of 14 days and max 250 objects. | `compare_listings_page.dart:1057`, `edit_profile_page.dart:491`, `authenticated_network_image.dart:6`, `authenticated_network_image.dart:36`, `authenticated_image_cache_manager.dart:6` | Alejandra Fruto |
| LRU | Recent resource/listing query results in memory.  This is used for the comparing listings feature.| Custom `LRUCache`, no external library. Used by `ResourceSnapshotCacheService`. | TTL of 10 minutes; query cache capacity 12 and detail cache capacity 60. Least recently used entries are evicted when capacity is exceeded. | `resource_snapshot_cache_service.dart:5`, `resource_snapshot_cache_service.dart:9`, `resource_snapshot_cache_service.dart:16`, `resource_snapshot_cache_service.dart:25`, `lru_cache.dart:19`, `lru_cache.dart:46`, `lru_cache.dart:60` | Alejandra Fruto |
| Persistent SQLite cache | Last loaded comments per post/listing. | SQLite through `sqflite_common_ffi`. | When remote comments load successfully, non-pending local comments for that post are replaced. Pending comments are preserved until the sync service replaces them with the remote comment. | `resource_comment_repository_impl.dart:26`, `resource_comment_repository_impl.dart:31`, `resource_comments_local_data_source_io.dart:96`, `resource_comments_local_data_source_io.dart:104`, `resource_comments_local_data_source_io.dart:196`, `resource_comments_sync_service.dart:71` | Daniel Bolívar |

***


## Swift (Juan Esteban Ríos, José Ovalle, Silvana Echeverry)

### Eventual Connectivity Strategies

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Code Reference | Implemented by |
|--------|-----------------|--------------|--------------------|---------------|----------------|
| **Profile Avatar Upload & Caching** | Allows users to continue viewing and updating their profile avatar while offline using locally cached and persisted images. Pending avatar changes remain visible after app restarts. | Uses deferred synchronization with background retry queues and automatic upload restoration once connectivity is recovered. | Avatar revision protection ensures newer avatar updates always replace stale pending uploads and prevents outdated overwrites. | `ProfileAvatarView.swift`, `AvatarImageProcessor.swift`, `ProfileRepository.swift` | Silvana Echeverry |
| **Personal Analytics Dashboard** | Displays previously cached analytics metrics and historical dashboard data when the device is offline, avoiding empty loading states. | Uses stale-while-revalidate behavior with background refresh tasks and nested IO coroutines for progressive synchronization when connectivity returns. | Cached analytics snapshots are replaced only when newer server responses are successfully retrieved. | `DashboardRepository.swift`, `AnalyticsDashboardViewModel.swift`, `AnalyticsCache.swift` | Silvana Echeverry |
| **User Profile Screen** | Restores previously visited seller profiles and listing information from the local relational database while offline. | Synchronizes profile data asynchronously in the background whenever connectivity becomes available. | Local database entries are updated using last-write-wins replacement from the newest backend profile snapshot. | `UserProfileRepository.swift`, `SellerProfileDao.swift`, `UserProfileScreen.swift` | Silvana Echeverry |
| **Recently Viewed Listings** | Recently viewed products remain accessible offline using persistent local UserDefaults storage. | Local listing history synchronizes automatically with the UI on app relaunch and during navigation restoration. | The most recent view timestamp always takes priority, avoiding duplicate listing entries. | `RecentlyViewedStore.swift`, `RecentlyViewedViewModel.swift`, `HomeView.swift` | Silvana Echeverry |
| **Offline-First Post Comments** | Previously loaded comments remain visible from the SQLite cache when the device is offline. New comments are inserted locally with a pending-sync state so the user can see their comment immediately even without connectivity. | `ListingCommentsRepository` writes pending comments to the local store when requests fail or the device is offline. `SyncCoordinator` later calls `syncPendingComments()` to upload pending rows and refresh the local thread when connectivity returns. | Pending comments use temporary local IDs and `isPendingSync`. After the backend accepts the comment, the local pending row is replaced with the backend-confirmed comment ID and timestamp. If a pending comment is manually removed before sync, it is deleted locally and is not uploaded. | `ListingCommentsLocalStore.swift`, `ListingCommentsRepository.swift`, `SyncCoordinator.swift`, `ListingCommentsSection.swift`, `ProductDetailViewModel.swift` | José Alejandro Ovalle Villamil |


### Eventual Connectivity Showcase

#### Scenario 1: Profile Avatar Upload & Caching
<img width="585" height="1266" alt="IMG_1402" src="https://github.com/user-attachments/assets/eda8b295-7ffa-45f0-9340-001d29b497eb" />
<img width="585" height="1266" alt="IMG_1403" src="https://github.com/user-attachments/assets/b5e7e8cd-e4e4-405b-bee5-37f505a54a48" />
<img width="585" height="1266" alt="IMG_1404" src="https://github.com/user-attachments/assets/3e5a5267-3196-4917-9aaf-1f8088e2b672" />

#### Scenario 2: Personal Analytics Dashboard
<img width="585" height="s 1266" alt="IMG_1405" src="https://github.com/user-attachments/assets/96f03ec3-7505-4756-971e-3402635febd0" />
mark all notifications as seen
<img width="585" height="1266" alt="IMG_1407" src="https://github.com/user-attachments/assets/0eb2b672-9eb5-44f6-9180-0ab4529b50f8" />
and then when we go back to the dashboard and refresh  it shows the 0 notificatios
<img width="585" height="1266" alt="IMG_1408" src="https://github.com/user-attachments/assets/a17c4650-5baa-4554-9ec4-811e4bb2b940" />

#### Scenario 3: User Profile Screen
<img width="585" height="1266" alt="IMG_1409" src="https://github.com/user-attachments/assets/4b0602a7-c58c-4bd9-9301-a5e915d9485f" />
<img width="585" height="1266" alt="IMG_1410" src="https://github.com/user-attachments/assets/4c1ce849-6926-4425-ada0-f983442e2b8a" />

#### Scenario 4 : Recently viewed Listings
home page:
<img width="585" height="1266" alt="IMG_1411" src="https://github.com/user-attachments/assets/7e9749bc-4351-409d-ae1d-accbe4fc57bc" />
view an item:
<img width="585" height="1266" alt="IMG_1413" src="https://github.com/user-attachments/assets/f3474eab-d7bb-49a6-82d8-b3fa46aa32d6" />
the item is the first in recently viewed: 
<img width="585" height="1266" alt="IMG_1414" src="https://github.com/user-attachments/assets/de4dff3b-0269-4925-8d63-089b5861d7e3" />

#### Scenario 5: Offline-First Post Comments
<img width="335" height="692" alt="Screenshot 2026-05-22 at 9 00 12 PM" src="https://github.com/user-attachments/assets/563a47e5-ee5b-4ff3-b65c-a9346ca36c81" />
<img width="341" height="688" alt="Screenshot 2026-05-22 at 9 00 40 PM" src="https://github.com/user-attachments/assets/52f15c98-78ec-4e59-9be5-ee469a9febd5" />
<img width="331" height="690" alt="Screenshot 2026-05-22 at 9 01 15 PM" src="https://github.com/user-attachments/assets/10112449-7c60-4036-8e50-eca59f18e52f" />
<img width="341" height="677" alt="Screenshot 2026-05-22 at 9 01 49 PM" src="https://github.com/user-attachments/assets/d52ce63a-64fa-4b62-8654-8746e2a8a501" />
<img width="352" height="698" alt="Screenshot 2026-05-22 at 9 04 45 PM" src="https://github.com/user-attachments/assets/ebe87442-e08e-44aa-94f6-d0f52c4aec6a" />




### Local Storage Strategies

| Type | What is Stored | Why | Implementation | Code Reference | Implemented by |
|------|----------------|-----|----------------|---------------|----------------|
| **Relational Local Database** | Seller profiles, marketplace statistics, and previously visited user profile data. | Enables offline profile visualization, fast restoration, and reduced backend requests. | Local relational persistence using SQLite/DAO repositories for offline-first profile retrieval. | `UserProfileRepository.swift`, `SellerProfileDao.swift`, `UserProfileScreen.swift` | Silvana Echeverry |
| **UserDefaults / Key-Value Storage** | Recently viewed listings metadata and navigation history. | Allows users to quickly revisit previously explored products while preserving lightweight local persistence. | UserDefaults-based local storage with asynchronous persistence and restoration flows. | `RecentlyViewedStore.swift`, `RecentlyViewedViewModel.swift` | Silvana Echeverry |
| **Local File Storage** | Pending listing media files and offline image uploads. | Preserves media across app restarts and unstable connectivity conditions for deferred uploads. | FileManager-based persistent local media storage and retry queue restoration. | `PendingMediaStore.swift`, `OfflineUploadManager.swift` | Silvana Echeverry |
| **SQLite Comments Cache & Pending Queue** | Listing comments, author metadata, creation timestamps, and pending offline comments for each post/listing. | Enables offline comment viewing, immediate local feedback after writing a comment, persistence across app restarts, and eventual synchronization with the backend. | Dedicated SQLite database table managed by `ListingCommentsLocalStore`, with repository-level cache-first reads, backend refreshes, pending comment insertion, and replacement of pending local records after successful sync. | `ListingCommentsLocalStore.swift`, `ListingCommentsRepository.swift`, `ListingComment.swift`, `ProductDetailViewModel.swift` | José Alejandro Ovalle Villamil |

### Multi-threading / Concurrency Strategies

| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
| **Nested IO Coroutines** | Improves dashboard loading performance by retrieving multiple analytics sources in parallel without blocking the UI thread. | Uses nested asynchronous IO coroutines for concurrent analytics fetching and progressive rendering updates. | `DashboardRepository.swift`, `AnalyticsDashboardViewModel.swift` | Silvana Echeverry |
| **Background IO + Main Thread UI Updates** | Prevents interface blocking while saving and restoring recently viewed listings. | Listing persistence occurs on background IO threads while SwiftUI state updates execute on the main thread. | `RecentlyViewedStore.swift`, `RecentlyViewedViewModel.swift` | Silvana Echeverry |
| **Background IO + Main Thread UI Updates** | Prevents interface blocking while loading chat status. | Status for chats occurs on background IO threads while SwiftUI state updates execute on the main thread. | `ChatThreadViewModel.swift` | Juan Ríos |


### Caching Strategies

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Code Reference | Implemented by |
|------|----------------|------------------|----------------------|---------------|----------------|
| **Image Memory + Disk Cache** | User profile avatars and remote profile images. | KingFisher memory cache and disk cache. | Cached images are refreshed when avatar URLs or avatar revisions change. | `ProfileAvatarView.swift`, `AvatarImageProcessor.swift` | Silvana Echeverry |
| **LRU / NSCache** | Analytics dashboard metrics, aggregated statistics, and historical insights. | NSCache with LRU-style eviction strategy. | Cache entries are replaced during stale-while-revalidate refresh cycles when newer analytics data becomes available. | `AnalyticsCache.swift`, `DashboardRepository.swift` | Silvana Echeverry |

---
<br>
<br>

# 5. Performance Evaluation Before Micro-Optimization - Flutter

## Scenario A: Create and visualize Listing
### Feature or Component Analyzed

The selected component for optimization was the create listing and listing visualization flow. This scenario includes creating a new marketplace listing, attaching or displaying media, publishing the listing, and then viewing the created listing in the marketplace.

This flow was selected because it involves several potentially expensive operations: image handling, form rendering, network communication, local state updates, listing refresh, and UI rendering after the listing is created.

### Profiling Tool Used

The profiling analysis was performed using Flutter DevTools and Android Developer Mode. The evaluation included memory profiling, CPU/GPU performance, threading behavior, and overdraw visualization before implementing any micro-optimization.

### Profiling Results

| Metric | Result Before Optimization | Observation |
|---|---|---|
| CPU usage | CPU overlay showed around **21% CPU usage** during the Add Photos flow. Flutter CPU profiler captured a **4.4 s** profiling window with **9,286 samples at 2,127 Hz**. | CPU work increased while selecting/uploading a photo and rebuilding the Add Photos UI. The top CPU methods included Flutter frame scheduling, rendering, scene building, painting, and socket/network activity. |
| Memory usage | Flutter DevTools memory snapshot showed approximately **19.5 MB total size** and **19.4 MB Dart heap**. The snapshot included **49 Resource instances**, **62 ResourceMedia instances**, **31 MarketplaceListing instances**, **23 CachedNetworkImage instances**, and **23 AuthenticatedNetworkImage instances**. | Memory usage was not extremely high, but image-related widgets and resource/listing models were present in memory. This suggests the screen keeps media preview data, listing objects, and cached image components active while creating or visualizing the listing. |
| Rendering time | The Performance view showed an average of around **118 FPS**, but one visible slow frame appeared around **frame 4361**, marked as jank. | Most frames were rendered quickly, but the jank frame indicates that at least one rendering operation exceeded the expected frame budget. This likely happened during image preview rendering, layout update, or upload feedback. |
| Frame rate / Jank | FPS overlay showed a current average of around **98 FPS** during the interaction. DevTools showed one red jank bar in the frame chart. | The flow is generally responsive, but there is a noticeable frame spike during the photo interaction. This makes image preview rendering and unnecessary rebuilds good candidates for micro-optimization. |
| GPU / Raster work | GPU overlay showed around **0.7% GPU usage**, but the timeline included long raster events such as `GPURasterizer::Draw`, `Rasterizer::DoDraw`, `SurfaceFrame::Submit`, and `Canvas::saveLayer`. | GPU load percentage was low, but the raster timeline shows that drawing and compositing work still occurred. The presence of `Canvas::saveLayer` suggests potentially expensive layer operations during rendering. |
| Threading behavior | CPU frame chart showed work in `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `BuildOwner.buildScope`, `Element.rebuild`, `PipelineOwner.flushPaint`, and `RenderView.compositeFrame`. | The main thread was actively rebuilding and painting UI during the flow. This indicates that optimization should focus on reducing unnecessary widget rebuilds and expensive paint/layer operations. |
| Overdraw | Overdraw screenshot showed mostly acceptable areas, but the photo preview row and lower UI areas had stronger overdraw colors, including red/pink regions. | The Add Photos screen has layered containers, image previews, buttons, and bottom navigation. Some areas are drawing multiple layers over each other, so simplifying backgrounds or reducing nested decorated containers could improve rendering efficiency. |

### Evidence 
#### Memory
<p align="center">
  <img src="https://github.com/user-attachments/assets/e48fba34-d14a-42f2-90f9-fd3e4f20a036" alt="Memory - Scenario 1" width="900"/>
</p>

#### Concurrency
<p align="center">
  <img src="https://github.com/user-attachments/assets/7b8ba84b-f207-45c1-b2b7-9b84ff8e5970" alt="threading1_S1" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/33879c15-16a1-4645-83b3-c36169be1ff9" alt="threading2_S1" width="900"/>
</p>

#### Performance - CPU - GPU
<p align="center">
  <img src="https://github.com/user-attachments/assets/7f61f408-5095-4dea-ba8f-e538a7327a83" alt="performance1_S1" width="900"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2e91bedf-a096-444a-ade5-9272f0df9486" alt="performance2_S1" width="320"/>
</p>


#### Overdraw
<p align="center">
  <img src="https://github.com/user-attachments/assets/c35f272b-22bf-4cda-b059-015eaeb4cdc4" alt="overdraw1_S1" width="320"/>
</p>


## Scenario B: Filter Listings
### Feature or Component Analyzed
The selected component for optimization was the listing filtering flow. This scenario includes searching or filtering marketplace listings by query/category and updating the visible results in the Search or marketplace listing view.

This flow was selected because filtering can trigger repeated rebuilds, repeated list processing, cache lookups, and potentially new network requests. Since users may filter frequently, even small inefficiencies can affect perceived performance.

### Profiling Tool Used

The profiling analysis was performed using Flutter DevTools and Android Developer Mode. The evaluation included memory profiling, CPU/GPU performance, threading behavior, and overdraw visualization before implementing any micro-optimization.

### Profiling Results
| Metric | Result Before Optimization | Observation |
|---|---|---|
| CPU usage | Android performance overlay showed around **37% CPU usage** while filtering listings. Flutter CPU profiler captured a **2.6 s** profiling window with **6,318 samples at 2,475 Hz**. | CPU usage increased while typing/filtering and rebuilding the listing grid. The CPU profiler shows frame scheduling, widget rebuilds, rendering, painting, and socket read operations, meaning the filter action impacts both UI work and data/network-related work. |
| Memory usage | Flutter DevTools memory snapshot showed approximately **19.1 MB total size** and **19.1 MB Dart heap**. The snapshot included **49 Resource instances**, **62 ResourceMedia instances**, **31 MarketplaceListing instances**, **24 CachedNetworkImageProvider instances**, **10 CachedNetworkImage instances**, and **10 ImageHandler / OctoImage instances**. | Memory usage was stable and slightly lower than Scenario 1. However, image and listing-related objects remain active while the filtered grid is shown, which means filtering still keeps multiple listing cards and image providers in memory. |
| Rendering time | The Performance view showed around **119 FPS** average, but individual frame analysis showed a frame with approximately **15.9 ms UI time** and **3.8 ms raster time**. | Most frames stayed within a good range, but the **15.9 ms** UI frame is close to the **16.67 ms** frame budget for 60 FPS. This indicates that some filter updates can nearly consume the full UI frame budget. |
| Frame rate / Jank | DevTools frame chart showed visible jank bars, including one major spike around **frame 2375** and another around **frame 2404**. Android overlay showed a current average around **71 FPS** during the interaction. | The screen remains usable, but filtering creates frame spikes. This suggests that query updates and result rendering may be rebuilding more UI than necessary, especially the search field, category chips, compare button, and listing grid together. |
| GPU / Raster work | Android overlay showed around **1.0% GPU usage**. The raster frame shown in DevTools was around **3.8 ms**, which is relatively low. | GPU usage was not the main bottleneck. The heavier cost appears to be on the UI thread and widget rebuild side rather than rasterization. |
| Threading behavior | CPU flame chart showed activity in `_drawFrame`, `PlatformDispatcher._drawFrame`, `SchedulerBinding.handleDrawFrame`, `BuildOwner.buildScope`, `BuildScope._flushDirtyElements`, `Element.rebuild`, `PipelineOwner.flushPaint`, and `RenderView.compositeFrame`. | Filtering causes the UI thread to rebuild and repaint several parts of the screen. This makes rebuild reduction, debouncing search input, and isolating listing card rebuilds possible optimization targets. |
| Overdraw | Overdraw screenshot showed large green areas with some blue/purple regions around listing images/cards and the bottom navigation. | Overdraw was mostly acceptable, but listing cards and image containers still create layered rendering. The grid area is the main place to inspect because multiple cards are visible at once and each card contains images, badges, text, and decorated containers. |

### Evidence
#### Memory
<p align="center">
  <img src="https://github.com/user-attachments/assets/d334bbb2-9cd6-4352-a04c-b409acecbc6c" alt="Memory - Scenario 2" width="900"/>
</p>


#### Concurrency
<p align="center">
  <img src="https://github.com/user-attachments/assets/40ab2197-9b85-4cdd-b1a8-dc2e339a3716" alt="threading1_S2" width="900"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/797ccc04-17b3-40d5-a646-b2dde4c67d0c" alt="threading2_S2" width="900"/>
</p>

#### Performance - CPU - GPU
<p align="center">
  <img src="https://github.com/user-attachments/assets/2cf1b0fb-a342-4dca-b8e8-f9e55b7e26b6" alt="performance1_S1" width="900"/>
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/f35ac367-8683-4944-b470-1646f67341a6" alt="performance2_S1" width="320"/>
</p>

#### Overdraw
<p align="center">
  <img src="https://github.com/user-attachments/assets/c78a7386-6385-4257-87ca-02075aed4fe6" alt="overdraw1_S1" width="320"/>
</p>


## Scenario C: Save a Listing
### Feature or Component Analyzed

The selected component for optimization was the Saved Items flow, specifically the screen where users view listings they have saved and where the saved state is represented with the heart icon. This scenario includes loading saved listings, rendering listing rows with thumbnails, prices, conditions, and handling saved-item state updates.

This component was selected because saving and viewing saved listings is a frequent marketplace action. It combines local persistence, possible synchronization with the backend, image loading, and UI updates. Even though the interaction is smaller than creating or filtering listings, it still needs to feel immediate and stable.

### Profiling Tool Used

The profiling analysis was performed using Flutter DevTools and Android Developer Mode. The evaluation included memory profiling, CPU/GPU performance, threading behavior, and overdraw visualization before implementing any micro-optimization.

### Profiling Results
| Metric | Result Before Optimization | Observation |
|---|---|---|
| CPU usage | Android performance overlay showed around **28% CPU usage** while displaying the Saved Items screen. Flutter CPU profiler captured a **795.7 ms** profiling window with **1,881 samples at 2,364 Hz**. | CPU usage was lower than in the filtering scenario, but the screen still triggered UI work while loading/rendering saved listing rows. The profiler showed frame scheduling, rendering, painting, and gesture/event handling. |
| Memory usage | Flutter DevTools memory snapshot showed approximately **25.9 MB total size** and **25.8 MB Dart heap**. The snapshot included **94 Resource instances**, **150 ResourceMedia instances**, **34 MarketplaceListing instances**, **26 CachedNetworkImageProvider instances**, **14 CachedNetworkImage instances**, and **14 ImageHandler instances**. | Memory usage was higher than in the previous scenarios. This is likely because the saved-item flow keeps more listing/media objects in memory, including saved listings and their related media/image providers. |
| Rendering time | Performance timeline showed several jank frames. One highlighted frame showed around **3.2 ms UI time** but **80.7 ms raster time**. | The UI thread was not the main issue in that highlighted frame. The high raster time indicates expensive painting/compositing work, likely related to drawing listing thumbnails, cards, rounded image areas, or layered UI elements. |
| Frame rate / Jank | DevTools showed multiple red jank bars around **frames 890, 894, 895, 903, and 912**. Android overlay showed a current average around **121 FPS**, but the frame chart still contained slow frames. | Even with a high average FPS, the presence of jank means the user can experience occasional visual stutters. The issue appears bursty rather than constant, mainly happening when saved listing rows/images are rendered. |
| GPU / Raster work | Android overlay showed around **0.6% GPU usage**, but the timeline revealed heavy raster work, especially `GPURasterizer::Draw`, `Rasterizer::DoDraw`, `Rasterizer::DrawToSurfaces`, `SurfaceFrame::Submit`, and `Canvas::saveLayer`. | GPU percentage looked low overall, but raster events were expensive in specific frames. The `Canvas::saveLayer` event suggests that some widget composition may be creating costly offscreen layers. |
| Threading behavior | CPU flame chart showed work in `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `GestureBinding.dispatchEvent`, `RendererBinding.drawFrame`, `PipelineOwner.flushPaint`, `PaintingContext.repaintCompositedChild`, and `RenderObject.paintWithContext`. | The saved-items screen spends noticeable time in painting and compositing. Since this flow uses listing rows with images and cards, optimization should focus on reducing repaint cost and limiting unnecessary rebuilds of unchanged saved item rows. |
| Overdraw | Overdraw screenshot showed large purple/blue regions around the saved item list and card containers, with green areas inside individual rows. | The Saved Items screen has significant layered drawing around list rows and the page structure. The repeated card layout, image container, and heart icon areas are candidates for reducing overdraw. |


### Evidence 
#### Memory
<p align="center">
  <img src="https://github.com/user-attachments/assets/fa91c8d2-4f8c-44e8-9fc1-577e784b3225" alt="Memory - Scenario 3" width="900"/>
</p>


#### Concurrency
<p align="center">
  <img src="https://github.com/user-attachments/assets/dc8ee814-a138-4014-a2fd-9de73f2f3564" alt="threading1_S3" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8c6fc1a6-396f-4415-bcad-2053ed8b2c79" alt="threading2_S1" width="900"/>
</p>


#### Performance - CPU - GPU
<p align="center">
  <img src="https://github.com/user-attachments/assets/ca321f5f-ec7f-4609-b26d-392719428984" alt="performance1_S1" width="900"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bb167428-00d5-4e91-872e-de60c488b2fc" alt="performance2_S1" width="320"/>
</p>


#### Overdraw
<p align="center">
  <img src="https://github.com/user-attachments/assets/51a60147-2e5e-49a9-8ce4-9140fabba8a8" alt="overdraw1_S1" width="320"/>
</p>


## Evidence Before Optimization

### Opt A — Create & Visualize Listing

#### Code Before Optimization

File path: `lib/features/resources/presentation/resources_controller.dart`

```dart
// resources_controller.dart (before)
void setSearchQuery(String value) {
  state = state.copyWith(searchQuery: value);
}

Future<Resource?> saveResource({
  String? resourceId,
  required String title,
  required String description,
  required String category,
  required String condition,
  required int priceCop,
  ResourcePickupLocation? pickupLocation,
}) async {
  state = state.copyWith(isSaving: true, errorMessage: null);
  final Result<Resource> result = resourceId == null
      ? await _createResource(CreateResourceInput(...))
      : await _updateResource(UpdateResourceInput(...));

  switch (result) {
    case Success<Resource>(value: final resource):
      state = state.copyWith(
        isSaving: false,
        selectedResource: resource,
        resources: _replace(resource),
      );
      unawaited(loadResources());
      return resource;
    case Failure<Resource>(message: final message):
      state = state.copyWith(isSaving: false, errorMessage: message);
      return null;
  }
}
```

#### Problem Identified

Profiling showed slow perceived responsiveness when creating listings: the UI waited for the network round-trip and for a full reload (`loadResources()`) before showing the newly created listing. This increased user-perceived latency and caused jank when the list reloaded.

---

### Opt B — Filter Listing

#### Code Before Optimization

File path: `lib/features/resources/presentation/resources_controller.dart`

```dart
// resources_controller.dart (before)
void setSearchQuery(String value) {
  state = state.copyWith(searchQuery: value);
}

Future<void> applySearch(String value) async {
  state = state.copyWith(searchQuery: value);
  await _analyticsService.trackEvent(...);
  await loadResources();
}
```

File path: `lib/features/resources/data/repositories_impl/resource_repository_impl.dart`

```dart
// resource_repository_impl.dart (before)
Future<List<Resource>> listResources({ String? query, String? category, bool ownerOnly = false }) async {
  final cacheKey = _buildListCacheKey(...);
  if (!ownerOnly) {
    final inMemory = _snapshotCacheService.getCachedList(cacheKey);
    if (inMemory != null && inMemory.isNotEmpty) {
      return inMemory;
    }
  }
  // fetch remote and cache
}
```

#### Problem Identified

Typing in the search bar triggered many consecutive `loadResources()` requests; even with caching, frequent different queries (e.g., partial substrings) generated extra network calls and recomputations, increasing CPU and network load.

---

### Opt C — Save Listing

#### Code Before Optimization

File path: `lib/features/resources/presentation/resources_controller.dart`

```dart
// resources_controller.dart (before)
Future<Resource?> saveResource({ ... }) async {
  state = state.copyWith(isSaving: true, errorMessage: null);
  final Result<Resource> result = resourceId == null
      ? await _createResource(CreateResourceInput(...))
      : await _updateResource(UpdateResourceInput(...));

  switch (result) {
    case Success<Resource>(value: final resource):
      state = state.copyWith(isSaving: false, selectedResource: resource, resources: _replace(resource));
      unawaited(loadResources());
      return resource;
    case Failure<Resource>(message: final message):
      state = state.copyWith(isSaving: false, errorMessage: message);
      return null;
  }
}
```

#### Problem Identified

After saving or publishing a listing the controller triggered a full `loadResources()` to refresh the list. That forces the entire list to reload and re-render, adding CPU, network, and rendering cost for small changes (single item upsert).

---

# 6. Design of the Micro-Optimization - Flutter

---

## Opt A — Create & Visualize Listing

### Optimization Strategy Selected

- Optimistic UI (local draft insertion) for create operations.
- Debounce search input to reduce frequent list reloads while typing.

### Justification of the Strategy

Optimistic local-upsert lets the user see the created listing immediately without waiting for server response, improving perceived latency. Debouncing the search input prevents repetitive API calls while the user types, reducing network and CPU load.

---

## Opt B — Filter Listing

### Optimization Strategy Selected

- Debounce search input to batch user typing.
- Reuse snapshot cache keyed by a normalized cache key to return instant results for repeated identical queries.

### Justification of the Strategy

Debouncing avoids issuing requests for intermediate query states. Snapshot cache reuse returns cached results instantly when the same normalized query/category/ownerOnly combination is requested, reducing latency and network traffic.

---

## Opt C — Save Listing

### Optimization Strategy Selected

- Optimistic updates (local cache upsert) and avoid immediate full list reloads.

### Justification of the Strategy

Replacing a single item in the in-memory list and snapshot cache is much cheaper than re-fetching the whole list. Optimistic updates keep UI responsive while eventual consistency is achieved in the background.

---

# 7. Implementation of the Micro-Optimization - Flutter

---

## Opt A — Create & Visualize Listing

### Code Changes Implemented

- Insert a short debounce (350ms) for `setSearchQuery` to reduce thrashing calls to `loadResources()`.
- When creating a listing, immediately insert a `local-draft-<ts>` Resource into state so the listing appears instantly; replace it with server result once returned.

### Code After Optimization

File path: `lib/features/resources/presentation/resources_controller.dart`

```dart
// resources_controller.dart (after)
Timer? _searchDebounce;
static const _searchDebounceMs = 350;

void setSearchQuery(String value) {
  state = state.copyWith(searchQuery: value);
  _searchDebounce?.cancel();
  _searchDebounce = Timer(
    const Duration(milliseconds: _searchDebounceMs),
    () => loadResources(),
  );
}

Future<Resource?> saveResource({ String? resourceId, required String title, ... }) async {
  state = state.copyWith(isSaving: true, errorMessage: null);

  // Optimistic create: show local draft immediately
  if (resourceId == null) {
    final draftId = 'local-draft-${DateTime.now().microsecondsSinceEpoch}';
    final now = DateTime.now().toUtc();
    final draft = Resource(
      id: draftId,
      sellerId: 'uid_demo_user',
      title: title,
      description: description,
      category: category,
      condition: condition,
      priceCop: priceCop,
      status: ResourceStatus.draft,
      media: const <ResourceMedia>[],
      updatedAt: now,
    );

    state = state.copyWith(selectedResource: draft, resources: _replace(draft));

    final Result<Resource> result = await _createResource(CreateResourceInput(...));
    // on success replace draft with server resource; on failure show error
  }

  // Optimistic update follows similar pattern for existing resource
}
```

### Explanation of the Implementation

The optimistic draft avoids waiting for the remote `createResource()` call to complete before updating the UI. The search debounce reduces the number of `loadResources()` calls while the user types, lowering CPU and network usage and smoothing the UX.

---

## Opt B — Filter Listing

### Code Changes Implemented

- Added `_searchDebounce` (350ms) in `ResourcesController.setSearchQuery` (see Opt A).
- Ensured repository uses `_snapshotCacheService.getCachedList(cacheKey)` before remote call and populates it after remote success (existing behavior preserved and relied upon).

### Code After Optimization

File path: `lib/features/resources/presentation/resources_controller.dart`

```dart
// resources_controller.dart (after) — debounced
void setSearchQuery(String value) {
  state = state.copyWith(searchQuery: value);
  _searchDebounce?.cancel();
  _searchDebounce = Timer(
    const Duration(milliseconds: _searchDebounceMs),
    () => loadResources(),
  );
}
```

File path: `lib/features/resources/data/repositories_impl/resource_repository_impl.dart`

```dart
// resource_repository_impl.dart (after) — snapshot cache reuse
final cacheKey = _buildListCacheKey(query: query, category: category, ownerOnly: ownerOnly);
if (!ownerOnly) {
  final inMemory = _snapshotCacheService.getCachedList(cacheKey);
  if (inMemory != null && inMemory.isNotEmpty) {
    return inMemory; // immediate, cheap return
  }
}
// otherwise fetch remote and then set cache with _snapshotCacheService.setCachedList(cacheKey, resources)
```

### Explanation of the Implementation

Debounce batches user keystrokes so `loadResources()` is invoked only after the user pauses typing. Using the snapshot cache keyed by normalized query/category/ownerOnly returns previous results instantly when the same filter is requested, avoiding repeated remote calls.

---

## Opt C — Save Listing

### Code Changes Implemented

- On create/update/publish: update `state.resources` via `_replace(resource)` and update caches via repository `_upsertCache()` without calling `loadResources()` immediately. Let background `loadResources()` run only when necessary (e.g., network reconnection) or unawaited as a background sync.

### Code After Optimization

File path: `lib/features/resources/presentation/resources_controller.dart`

```dart
// resources_controller.dart (after)
case Success<Resource>(value: final resource):
  state = state.copyWith(
    isSaving: false,
    selectedResource: resource,
    resources: _replace(resource),
  );
  // No immediate full reload; rely on cache and optimistic state
  return resource;
```

### Explanation of the Implementation

By avoiding full list reloads and relying on the snapshot cache and optimistic state mutation, UI updates are localized and far cheaper. This reduces CPU work and network traffic and produces a snappier user experience.

---

### Notes

The code examples above use small excerpts for clarity. The file path is placed immediately above each snippet.

---

# 8. Performance Evaluation After Micro-Optimization - Flutter

## Scenario A: Create and Visualize Listing
### Profiling Results After Optimization
| Metric | Result Before Optimization | Result After Optimization | Improvement |
|---|---|---|---|
| CPU usage | Android overlay showed around **21% CPU usage** during the Add Photos flow. Flutter CPU profiler captured a 4.4 s window with 9,286 samples at 2,127 Hz. | Android overlay showed around **17% CPU usage**. Flutter CPU profiler captured a 4.4 s window with 7,937 samples at 1,808 Hz. | CPU usage decreased by 4 percentage points. The profiler also captured fewer samples in the same duration, suggesting less processing work during the Add Photos flow. |
| GPU usage | Android overlay showed around **0.7% GPU usage**. | Android overlay showed around **0.3% GPU usage**. | GPU usage decreased by around 0.4 percentage points, suggesting lower graphics workload during the captured interaction. |
| Memory usage | DevTools memory snapshot showed **19.5 MB total size** and **19.4 MB Dart heap**. It included 49 Resource, 62 ResourceMedia, 31 MarketplaceListing, 23 CachedNetworkImage, and 23 AuthenticatedNetworkImage instances. | DevTools memory snapshot showed **20.4 MB total size** and **20.3 MB Dart heap**. It included 51 Resource, 69 ResourceMedia, 31 MarketplaceListing, 22 CachedNetworkImage, and 22 AuthenticatedNetworkImage instances. | Memory stayed in a similar range, with a small increase of about 0.9 MB. The optimization mainly improved CPU/rendering behavior, not memory consumption. Image widget instances decreased slightly from 23 to 22. |
| Rendering time | Flutter frame chart showed around **118 FPS** average. One visible slow frame appeared around frame 4361. Timeline included long raster events such as `GPURasterizer::Draw`, `Rasterizer::DoDraw`, `SurfaceFrame::Submit`, and `Canvas::saveLayer`. | Flutter frame chart showed around **119 FPS** average. The selected after-optimization frame range did not show visible red jank bars. Frame bars stayed mostly within the expected budget. | Average FPS increased slightly from 118 to 119 FPS. The selected capture showed fewer visible slow-frame indicators. |
| Frame rate / Jank | Android overlay showed a current average around **98 FPS** during the interaction. DevTools showed at least one red jank bar in the selected capture. | Android overlay showed **41 FPS** at the exact captured moment, while DevTools showed **119 FPS average** and no visible red jank bars in the selected frame range. | The Android overlay moment was lower, but DevTools showed more stable frame behavior. The strongest evidence of improvement is the reduction of visible jank in the Flutter frame chart. |
| Threading behavior | CPU flame chart showed heavy activity in `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `BuildOwner.buildScope`, `Element.rebuild`, `PipelineOwner.flushPaint`, and `RenderView.compositeFrame`. | CPU flame chart still showed Flutter rendering and scheduling work, including `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `BuildOwner.buildScope`, `PipelineOwner.flushPaint`, `RenderView.compositeFrame`, and painting/compositing methods. | The type of work remained similar, but after capture had fewer CPU samples overall. The optimization reduced the amount of work rather than changing the type of work completely. |
| Overdraw | Before optimization, the Add Photos screen showed strong overdraw in the photo preview row and lower UI areas, including red/pink regions. The photo preview area had heavier layered rendering. | After optimization, the Add Photos screen showed less severe overdraw in the photo area. The screen still had blue/purple regions around main containers, bottom navigation, and app structure, but fewer intense red/pink regions in the content area. | Overdraw improved visually. The Add Photos content became lighter to render because heavy overdraw regions were reduced, especially around the photo section. |

### Evidence After Optimization
#### Memory
<p align="center">
  <img src="https://github.com/user-attachments/assets/69aa4fb8-acaa-4bc9-80ab-14b50722cab1" alt="Memory - Scenario 3" width="900"/>
</p>


#### Concurrency
<p align="center">
  <img src="https://github.com/user-attachments/assets/91b2579a-4314-4c05-a02f-038bb83ea62a" alt="threading1_S3" width="900"/>
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/f504dfac-eb51-4292-b211-966942014eec" alt="threading2_S1" width="900"/>
</p>



#### Performance - CPU - GPU
<p align="center">
  <img src="https://github.com/user-attachments/assets/bed0c34b-6372-493c-ad53-59733ce56868" alt="performance1_S1" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/25f27b22-1d21-4d80-8d07-605f0b4eef86" alt="performance2_S1" width="320"/>
</p>


#### Overdraw
<p align="center">
  <img src="https://github.com/user-attachments/assets/c32552b1-9799-49ec-a9d7-89266b2fce79" alt="overdraw1_S1" width="320"/>
</p>



### Comparison Before vs After

After implementing the micro-optimization, the profiling results showed a reduction in CPU usage from 21% to 17% and a reduction in CPU profiler samples from 9,286 to 7,937 during a similar profiling duration. This suggests that the Add Photos flow required less processing work after the changes.

The frame chart also improved slightly, moving from 118 FPS average to 119 FPS average, with fewer visible jank indicators in the selected after-optimization capture. The most relevant improvement is not the average FPS itself, but the more stable frame behavior during the Add Photos screen.

Memory usage remained mostly stable, increasing slightly from 19.5 MB to 20.4 MB, so the optimization should not be presented as a memory improvement. Instead, the main improvement was in CPU usage, frame stability, and reduced rendering pressure.


## Scenario B: Create and Visualize Listing
### Profiling Results After Optimization

| Metric | Result Before Optimization | Result After Optimization | Improvement |
|---|---|---|---|
| CPU usage | Android overlay showed around **37% CPU usage** while filtering listings. Flutter CPU profiler captured a 2.6 s window with 6,318 samples at 2,475 Hz. | Android overlay showed around **46% CPU usage** in the captured moment. Flutter CPU profiler captured a much shorter **530.7 ms** window with 1,462 samples at 2,754 Hz. | The Android overlay CPU value increased in the after screenshot, so this metric does not show improvement from the overlay alone. However, the DevTools CPU capture shows the filtered interaction completed in a much shorter profiling window, with fewer total samples. This suggests the measured workload was shorter, even if the instantaneous CPU overlay spiked. |
| GPU usage | Android overlay showed around **1.0% GPU usage**. | Android overlay showed around **1.3% GPU usage**. | GPU usage increased slightly by 0.3 percentage points in the captured moment. This does not indicate a GPU improvement, but the value is still low overall. |
| Memory usage | DevTools memory snapshot showed approximately **19.1 MB total size** and **19.1 MB Dart heap**. It included 49 Resource, 62 ResourceMedia, 31 MarketplaceListing, 24 CachedNetworkImageProvider, 10 CachedNetworkImage, and 10 ImageHandler instances. | DevTools memory snapshot showed approximately **18.0 MB total size** and **18.0 MB Dart heap**. It included 76 Resource, 74 ResourceMedia, 35 MarketplaceListing, 22 CachedNetworkImageProvider, 14 CachedNetworkImage, and 14 ImageHandler instances. | Memory improved from 19.1 MB to 18.0 MB, a reduction of about 1.1 MB. Even though more listing/resource objects were present, the total Dart heap was lower, suggesting better memory behavior in the filtered screen. |
| Rendering time | Before optimization, DevTools showed around **119 FPS** average. A highlighted frame showed ~15.9 ms UI time and 3.8 ms raster time, close to the UI frame budget. | After optimization, DevTools showed around **109 FPS** average. The frame chart still showed one red jank bar at the beginning, followed by mostly stable blue raster bars. | Average FPS decreased from 119 FPS to 109 FPS in this capture, so the frame-rate metric does not show improvement. However, after the initial spike, the remaining frames appear stable and mostly within a reasonable range. |
| Frame rate / Jank | Before optimization, DevTools showed visible jank bars, including a major spike around frames 2375 and 2404. Android overlay showed around **71 FPS** current average. | After optimization, DevTools showed one visible red jank bar near the start of the captured frame range. Android overlay showed a very low **3 FPS** current average at the exact captured moment. | This metric is mixed. The DevTools frame chart shows fewer visible jank spikes in the selected range, but the Android overlay captured a poor instantaneous FPS value. The more reliable comparison should focus on the DevTools timeline; after the initial jank, the frame sequence appears more stable. |
| Threading behavior | Before optimization, the CPU flame chart showed a 2.6 s capture with work in `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `BuildOwner.buildScope`, `BuildScope._flushDirtyElements`, `Element.rebuild`, `PipelineOwner.flushPaint`, and `RenderView.compositeFrame`. | After optimization, the CPU flame chart showed a shorter **530.7 ms** capture. Main work still appeared in `_beginFrame`, `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `BuildOwner.buildScope`, `Element.rebuild`, painting, compositing, and microtask handling. | The type of work stayed similar, but the captured workload duration dropped from 2.6 s to 530.7 ms. This suggests the optimized filter flow reduced how long the UI thread stayed busy during the interaction. |
| Overdraw | Before optimization, overdraw showed mostly green areas with some blue/purple regions around listing cards, images, category chips, and bottom navigation. | After optimization, overdraw still showed blue/purple regions around the search input, category chips, recent searches section, popular listings, and bottom navigation. Listing image/card areas still had layered rendering. | Overdraw did not clearly improve. The after screenshot still shows significant layered UI regions. This means the optimization should not be justified primarily as an overdraw improvement for this scenario. |

### Evidence After Optimization
#### Memory
<p align="center">
  <img src="https://github.com/user-attachments/assets/13846d6c-4291-4dcb-a168-45b84e943cbe" alt="Memory - Scenario 3" width="900"/>
</p>


#### Concurrency
<p align="center">
  <img src="https://github.com/user-attachments/assets/aa7c24ba-4be4-4eb7-b464-1d1b76736ce5" alt="threading1_S3" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/80d1a851-dc7b-4b97-950d-cd42a4f26510" alt="threading2_S1" width="900"/>
</p>



#### Performance - CPU - GPU
<p align="center">
  <img src="https://github.com/user-attachments/assets/bed0c34b-6372-493c-ad53-59733ce56868" alt="performance1_S1" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/b93f9867-8530-4577-a55a-41e8398bc10a" alt="performance2_S1" width="320"/>
</p>

#### Overdraw
<p align="center">
  <img src="https://github.com/user-attachments/assets/14d8bc39-ffdf-428b-b87a-098e7b1d04b6" alt="overdraw1_S1" width="320"/>
</p>


### Comparison Before vs After

After the micro-optimization, the clearest improvement for the filtering scenario was in memory usage and CPU profiling duration. Memory decreased from 19.1 MB to 18.0 MB, which is an improvement of around 1.1 MB. The CPU profiler capture also changed from a 2.6 s workload with 6,318 samples to a much shorter 530.7 ms workload with 1,462 samples, suggesting that the filtering work completed faster in the profiled interaction.

However, not every metric improved. The Android overlay showed higher instantaneous CPU usage after optimization (46% after vs 37% before) and slightly higher GPU usage (1.3% after vs 1.0% before). The after frame chart also showed 109 FPS average, lower than the 119 FPS average observed before. Because of this, the optimization should not be presented as a universal improvement across all metrics.

## Scenario C: Save a Listing
### Profiling Results After Optimization

| Metric | Result Before Optimization | Result After Optimization | Improvement |
|---|---|---|---|
| CPU usage | Android overlay showed around **28% CPU usage** while displaying the Saved Items screen. Flutter CPU profiler captured a **795.7 ms** window with **1,881 samples at 2,364 Hz**. | Android overlay showed around **39% CPU usage** in the captured moment. Flutter CPU profiler captured an **867.7 ms** window with **1,972 samples at 2,272 Hz**. | CPU usage increased in the Android overlay and the CPU capture was slightly longer, so this metric does not show CPU improvement. The after profile still shows the same type of UI/rendering work, meaning CPU remains an area for future optimization. |
| GPU usage | Android overlay showed around **0.6% GPU usage**. | Android overlay showed around **1.1% GPU usage**. | GPU usage increased slightly in the after capture. This means the optimization should not be justified as a GPU reduction for this scenario. |
| Memory usage | DevTools memory snapshot showed approximately **25.9 MB total size** and **25.8 MB Dart heap**. It included **94 Resource**, **150 ResourceMedia**, **34 MarketplaceListing**, **26 CachedNetworkImageProvider**, **14 CachedNetworkImage**, and **14 ImageHandler** instances. | DevTools memory snapshot showed approximately **21.0 MB total size** and **21.0 MB Dart heap**. It included **76 Resource**, **74 ResourceMedia**, **35 MarketplaceListing**, **14 CachedNetworkImage**, **14 ImageHandler**, and **12 MultiImageStreamCompleter** instances. | Memory improved significantly, decreasing from 25.9 MB to 21.0 MB, a reduction of about 4.9 MB. The number of ResourceMedia instances also dropped from 150 to 74, which suggests less duplicated media/listing data being retained. |
| Rendering time | Before optimization, DevTools showed several jank frames. One highlighted frame had around **3.2 ms UI time** but **80.7 ms raster time**, indicating expensive raster work. | After optimization, DevTools showed around **116 FPS average**. The visible frame range showed mostly stable raster bars and no visible red jank bars. | Rendering improved clearly. The after capture no longer shows the extreme 80.7 ms raster frame visible before, and the frame chart appears more stable. |
| Frame rate / Jank | Before optimization, DevTools showed multiple red jank bars around **frames 890, 894, 895, 903, and 912**. Android overlay showed around **121 FPS** current average. | After optimization, DevTools showed **116 FPS average** with no visible red jank bars in the selected frame range. Android overlay showed around **119 FPS** current average. | Average FPS stayed high and stable. Although the overlay average is slightly lower, the important improvement is that visible jank was reduced in the DevTools frame chart. |
| Threading behavior | Before optimization, CPU flame chart showed a **795.7 ms** capture with work in `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `GestureBinding.dispatchEvent`, `RendererBinding.drawFrame`, `PipelineOwner.flushPaint`, `PaintingContext.repaintCompositedChild`, and `RenderObject.paintWithContext`. | After optimization, CPU flame chart showed an **867.7 ms** capture with similar work in `_drawFrame`, `_beginFrame`, `SchedulerBinding.handleDrawFrame`, `GestureBinding`, `RendererBinding.drawFrame`, `PipelineOwner.flushPaint`, `BuildOwner.buildScope`, and compositing/painting methods. | Threading behavior stayed similar, but the after frame chart shows that this work produced fewer visible slow frames. The optimization improved rendering stability more than it changed the type of thread work. |
| Overdraw | Before optimization, overdraw showed large purple/blue regions around the saved item list and repeated card containers, with layered drawing around image thumbnails and heart icons. | After optimization, overdraw still shows colored layers around saved item rows, thumbnails, and the page structure. The rows remain visible as repeated layered containers, but the captured screen appears more consistent and less visually heavy in some row interiors. | Overdraw improvement is limited. The screen still has repeated card rows and image layers, so overdraw remains a future optimization area. The main win for this scenario is memory and frame stability, not overdraw. |

### Evidence After Optimization
#### Memory
<p align="center">
  <img src="https://github.com/user-attachments/assets/7d8ec176-0ef0-446e-aaff-91d34add0ffe" alt="Memory - Scenario 3" width="900"/>
</p>


#### Concurrency
<p align="center">
  <img src="https://github.com/user-attachments/assets/8b085acf-4912-4919-a08d-74c9c141f053" alt="threading1_S3" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/5fd6278f-3bba-4c52-b4cc-d2c1638ed195" alt="threading2_S1" width="900"/>
</p>



#### Performance - CPU - GPU
<p align="center">
  <img src="https://github.com/user-attachments/assets/fe6c0cc3-b942-4d12-93d3-6c2c612365c5" alt="performance1_S1" width="900"/>
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/877538bb-579f-4575-bbfe-22d95864f9ae" alt="performance2_S1" width="320"/>
</p>


#### Overdraw
<p align="center">
  <img src="https://github.com/user-attachments/assets/5e6389a4-acee-4af6-9e5c-909eae4cf160" alt="overdraw1_S1" width="320"/>
</p>

### Comparison Before vs After

After the micro-optimization, the strongest improvement in Scenario C was memory usage and frame stability. Memory decreased from 25.9 MB to 21.0 MB, which is a reduction of about 4.9 MB. The number of ResourceMedia instances also dropped from 150 to 74, suggesting that the optimized version retained less duplicated media/listing data.

Rendering also improved. Before optimization, the performance capture showed multiple jank frames and one very expensive raster frame of around 80.7 ms. After optimization, the DevTools frame chart showed 116 FPS average with no visible red jank bars in the selected range. This indicates that the Saved Items screen became smoother after the optimization.

However, CPU and GPU did not improve in the captured overlay. CPU increased from 28% to 39%, and GPU increased from 0.6% to 1.1%. Therefore, the optimization should be presented mainly as a memory and frame stability improvement, while CPU/GPU and overdraw remain areas for future work.


---

# 9. Final Justification of the Micro-Optimization - Flutter

The implemented micro-optimizations were valuable because they targeted three high-frequency marketplace flows: creating and visualizing a listing, filtering listings, and saving/viewing saved listings. These flows are important because they represent core user actions in the app. If they feel slow, unstable, or visually heavy, the marketplace experience becomes less reliable and less pleasant for users.

The main performance issue identified before optimization was that these flows generated unnecessary rendering and processing work. In the create-listing flow, the Add Photos screen showed CPU and rendering pressure while handling image previews and UI updates. In the filtering flow, the Search screen triggered list processing, rebuilds, image loading, and possible repeated data work while the user searched for listings. In the saved-items flow, the profiling showed higher memory usage and expensive raster work when rendering saved listing rows with images and heart icons.

After optimization, the profiling evidence showed improvements in several key areas. In Scenario 1, CPU usage decreased from 21% to 17%, GPU usage decreased from 0.7% to 0.3%, and the CPU profiler sample count decreased from 9,286 to 7,937 during the same profiling duration. The frame chart also became more stable, showing 119 FPS average after optimization and fewer visible jank indicators. This supports the conclusion that the Add Photos flow required less processing and rendering effort after the changes.

In Scenario 2, the strongest improvement was related to memory and workload duration. Memory usage decreased from 19.1 MB to 18.0 MB, and the CPU profiling window was reduced from 2.6 seconds with 6,318 samples to 530.7 ms with 1,462 samples. Although the Android overlay showed a higher instantaneous CPU value in the after capture, the DevTools profiler suggests that the actual filtering workload completed in a shorter period and retained less memory. This is valuable because filtering is an interaction users may repeat many times while browsing.

In Scenario 3, the most significant improvement was memory usage and frame stability. Memory decreased from 25.9 MB to 21.0 MB, a reduction of about 4.9 MB. The number of ResourceMedia instances also dropped from 150 to 74, suggesting that the optimized version retained less duplicated listing/media data. The frame chart also improved: before optimization, the saved-items flow showed multiple jank frames and one expensive raster frame of around 80.7 ms; after optimization, the selected capture showed 116 FPS average with no visible red jank bars. This indicates a smoother experience when viewing saved listings.

From a user-experience perspective, these optimizations make the app feel more responsive and stable. Users can create listings, browse filtered results, and open saved items with fewer visible frame drops and less unnecessary resource usage. This matters especially in a marketplace app, where users often scroll through image-heavy content, compare items, save products, and repeatedly refine searches.

The optimizations are also relevant for scalability. As the marketplace grows and more listings, images, categories, and saved items are added, inefficient rebuilds, excessive memory retention, and heavy rendering can become more noticeable. Reducing CPU work, stabilizing frame rendering, and lowering memory usage helps the app remain usable as the amount of marketplace data increases.

Overall, the profiling comparison supports that the micro-optimizations improved the app primarily in CPU efficiency for listing creation, memory usage and workload duration for filtering, and memory usage plus frame stability for saved items. While some metrics such as instantaneous CPU/GPU overlay values did not improve in every scenario, the DevTools evidence shows meaningful gains in the areas most relevant to each flow. This makes the optimization valuable because it improves real marketplace interactions and supports a smoother, more scalable Flutter application.


---
<br>
<br>

# 10. Performance Evaluation Before Micro-Optimization - Swift

## Feature or Component Analyzed

The analyzed feature is a marketplace listing creation flow and product detail rendering flow in a SwiftUI marketplace application. This flow allows users to create product listings, attach or preview media, enter product metadata, and render product details for review or browsing.

This feature was selected because marketplace listing and detail screens commonly combine image-heavy UI, dynamic form state, asynchronous data loading, and scrollable product previews. These characteristics make the flow sensitive to excessive UI rendering, expensive image loading, unnecessary recompositions or view rebuilds, memory pressure, main-thread blocking, expensive scrolling, network latency, and large media handling.

Visible performance issues before micro-optimization may include delayed response during listing creation, temporary stalls while product images load, increased memory usage during media preview, and uneven scrolling when product detail cards are rendered repeatedly. The suspected causes are synchronous image decoding, repeated computed filtering or sorting inside SwiftUI body updates, missing lazy containers, insufficient caching, and work being performed on the main thread.

## Profiling Tool Used

Profiling was performed using Xcode Instruments, SwiftUI rendering analysis, Time Profiler, Allocations, Core Animation, and GPU Rendering analysis.

Xcode Instruments provides the profiling environment used to collect runtime samples and inspect application behavior under realistic interaction. SwiftUI rendering analysis evaluates view invalidation, body recomputation, and rendering frequency. Time Profiler identifies CPU-heavy call paths and helps determine whether expensive work is occurring on the main thread. Allocations measures object creation, memory growth, and resident memory pressure. Core Animation evaluates frame delivery, visual smoothness, and dropped or delayed frames. GPU Rendering analysis helps identify compositing cost, overdraw, and graphics pipeline pressure.
## Initial Profiling Results


| Metric                      | Result Before Optimization                                         | Observation                                                                                                          |
| --------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| CPU Percent (`cpu_percent`) | mean 18.77%, median 9.20%, p95 72.50%, max 154.0%                  | CPU exceeds one full core, indicating bursty compute work and likely expensive UI recomposition or image processing. |
| RSS KB (`rss_kb`)           | mean 894.8 MB, median 953.8 MB, p95 1,042.3 MB, max 1,206.8 MB     | Resident memory exceeds 1 GB, suggesting image/media pressure or inefficient caching.                                |
| VSZ KB (`vsz_kb`)           | mean 401,572 MB, median 401,694 MB, p95 401,696 MB, max 401,698 MB | Virtual memory remains very large; this is less direct than RSS but useful for spotting address-space growth.        |
| Threads (`threads`)         | mean 6.85, median 6.00, p95 12.00, max 12.00                       | Thread count spikes suggest background work expansion and possible contention during loading.                        |


## Evidence Before Optimization
### Profiling Graph Explanations

| Name of Graph | Use | Explanation / Analysis of Graph |
| --- | --- | --- |
| CPU Percent Timeline | Shows CPU usage over the sampled profiling period. | This graph identifies when the app performed the most processor-intensive work. In this run, CPU usage contains sharp spikes, including a maximum of 154.0%, which suggests bursty computation, expensive SwiftUI recomposition, synchronous image work, or other processing that may affect responsiveness during listing creation and product detail rendering. |
| CPU Percent Distribution | Shows how CPU samples are distributed across low, medium, and high usage ranges. | The distribution helps determine whether CPU pressure is constant or spike-based. Most samples are lower than the maximum, meaning the performance issue is likely caused by short bursts of expensive work rather than continuous CPU saturation. |
| RSS KB Timeline | Shows resident memory usage over time, converted from KB to MB in the generated report. | RSS represents physical memory actively used by the process. The timeline shows memory rising and remaining high, with a peak of approximately 1,206.8 MB. This supports the hypothesis that large image handling, repeated decoding, or inefficient caching is creating memory pressure. |
| RSS KB Distribution | Shows the spread of resident memory usage samples. | The distribution reveals that many samples sit near a high memory range rather than only one isolated spike. This indicates sustained memory pressure during the profiled interaction, which is important for a media-heavy marketplace flow. |
| VSZ KB Timeline | Shows virtual memory size over the sampled profiling period, converted from KB to MB in the generated report. | VSZ is not the same as physical memory, but it shows the amount of virtual address space reserved by the process. The graph remains very large and relatively stable, which suggests the process maintained a large virtual memory footprint throughout the run. |
| VSZ KB Distribution | Shows how virtual memory values are distributed across all samples. | The narrow distribution indicates that virtual memory did not fluctuate as dramatically as CPU or RSS. This makes RSS more useful for diagnosing real memory pressure, while VSZ is useful as supporting context. |
| Threads Timeline | Shows the number of active process threads over time. | Thread count increases up to 12 during the profiling session. These jumps suggest bursts of asynchronous work, system worker activity, image loading, or background tasks. If these tasks synchronize with the main actor, they can still contribute to UI stalls. |
| Threads Distribution | Shows how frequently different thread counts occurred. | The distribution helps distinguish the normal thread baseline from higher thread-count events. The presence of higher thread counts indicates that the app periodically expands its work during the profiled flow. |
| Top Spikes and Outliers | Highlights the strongest metric spikes across the profiling session. | This graph helps focus attention on the most abnormal samples. In this dataset, the most important outliers are CPU spikes, RSS memory peaks, and thread-count jumps, which are the strongest evidence of pre-optimization bottlenecks. |
| Normalized Timeline Analysis | Plots all detected metrics on a normalized 0-1 scale for comparison. | Because CPU, memory, and thread counts use different units, normalization allows their timing patterns to be compared on the same chart. This helps determine whether CPU spikes, memory growth, and thread increases happen during the same interaction window. |



### Evidence of Graphs 
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/6ea11f2a-6aae-4197-bccb-68a8c9e04a9a" />
<img width="1962" alt="image" src="https://github.com/user-attachments/assets/60d0dd21-6f7c-4360-b35e-dfac61d3c142" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/fc2d2a5d-9139-4a68-a381-f3169c429c4b" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/19443ab8-4e7f-43e2-b26b-352ed234e9d0" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/270bd6fd-f250-4c8e-adbe-deaedd86f1ab" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/109fc6af-e75b-47c1-aeb0-beb1b2b92bbb" />
<img width="2145" alt="image" src="https://github.com/user-attachments/assets/8b012621-c6e2-4fe3-b26a-d054a9c9f917" />
<img width="2143" alt="image" src="https://github.com/user-attachments/assets/08890787-4bf0-43d9-a37a-129548105f17" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/91929cc3-ce67-4ee3-8ee5-596fe80c07d6" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/0d6dae4f-e310-4440-9704-7c28d7df716b" />

## Problem Identified

The profiling data indicates that the pre-optimization implementation has measurable resource pressure during the listing creation and product detail rendering flow. The strongest CPU sample reached 154.0%, while the p95 value was 72.50%. This supports the hypothesis that the UI is performing expensive work during interaction, such as recomputing filtered lists, decoding images, or rebuilding large SwiftUI subtrees. Resident memory peaked at 1,206.8 MB with a mean of 894.8 MB. For a marketplace flow that handles media-rich product listings, this pattern is consistent with large image loading, repeated decoding, and insufficient cache boundaries. Thread usage rose to 12.00, which suggests bursts of asynchronous work or system-created worker activity. If this work coordinates with the main actor, it can still produce visible stalls. The CSV does not contain direct FPS, jank, or frame-duration columns, so rendering smoothness is inferred from CPU, memory, and thread behavior rather than measured directly. Future exports should include Core Animation FPS, frame duration, and hitch data. Together, these measurements validate the need to reduce synchronous media work, limit repeated recomputation, and keep expensive operations off the main thread. Probable root causes include excessive rendering, unnecessary state-driven updates, expensive image decoding, blocking tasks on the main thread, poor scrolling performance from non-lazy containers, memory allocation spikes, and possible GPU overdraw in media-heavy product detail views. The profiling evidence supports these conclusions because the resource spikes occur during the same flow where image loading, product list rendering, and product detail preview composition are expected to be active.

## Snippets of code 

FILE: CachedAsyncImage.swift (line 23)
This is the biggest target. ImageCache.image(for:) downloads and decodes full-size images with UIImage(data:) and caches full decoded UIImages, even when the UI only needs card-sized thumbnails.
<img width="675" height="459" alt="image" src="https://github.com/user-attachments/assets/6a7ad307-a192-4347-b7fb-21924c87a5b2" />

FILE: DinoProductImage.swift (line 11)
Used in listing/purchase/saved rows. It uses Kingfisher with .cacheOriginalImage() for small thumbnails.
<img width="527" height="309" alt="image" src="https://github.com/user-attachments/assets/0fcbced3-e795-4afe-9ef8-3156bae0503c" />

FILE: ProfileAvatarView.swift (line 42)
Same issue for avatars: remote images are cached as originals, while the UI renders tiny circular images.
<img width="578" height="441" alt="image" src="https://github.com/user-attachments/assets/9f8fe225-7236-4e4e-9179-caeaaae4906f" />

FILE: AddProductViewModel.swift (line 139)
The add-product flow stores raw image Data plus decoded SwiftUI Images. This should later be split into upload data plus lightweight preview thumbnails.
<img width="578" height="295" alt="image" src="https://github.com/user-attachments/assets/5721ee53-1ca1-4797-a1f7-f0ebdacf5b7c" />


---

# 11. Design of the Micro-Optimization - Swift

## Optimization Strategy Selected

The selected micro-optimization strategy focused on **image downsampling and cache normalization** in the most media-intensive components of the SwiftUI marketplace application. The optimization targets the image rendering pipeline used in product cards, profile avatars, cached remote images, and add-product photo previews.

The strategy consists of:

- Optimizing image loading by decoding images at the target UI size instead of full resolution.
- Reducing unnecessary memory retention caused by oversized `UIImage` objects.
- Normalizing cache behavior so thumbnail-sized UI components do not store original-size images unnecessarily.
- Generating lightweight preview thumbnails in the add-product flow while preserving original upload data separately.
- Reducing image decoding pressure during scrolling and rendering-heavy interactions.
- Using asynchronous image processing where appropriate to reduce main-thread workload.
- Minimizing duplicated image representations inside the add-product workflow.

The optimization was implemented primarily in:

- `CachedAsyncImage.swift`
- `DinoProductImage.swift`
- `ProfileAvatarView.swift`
- `AddProductViewModel.swift`

These components were identified during profiling as the highest-impact candidates because they are repeatedly used in image-heavy marketplace flows such as product grids, saved items, avatars, listing creation, and product detail rendering.

## Justification of the Strategy

This optimization strategy was selected because the profiling analysis revealed that the application suffered from significant memory pressure and CPU spikes during media-heavy interactions.

The profiling results showed:

- RSS memory peaks of approximately **1.2 GB**
- CPU spikes reaching **154%**
- Increased rendering pressure during scrolling and image rendering
- Performance degradation in marketplace listing creation and product detail flows

The audit of the SwiftUI codebase identified that several components were decoding and caching full-resolution images even when the UI only displayed small thumbnails or avatars. This behavior produced unnecessary memory allocation, large decoded image surfaces, and repeated image decoding operations during scrolling and rendering.

For example:

- `CachedAsyncImage.swift` cached full decoded `UIImage` objects without target-size downsampling.
- `DinoProductImage.swift` used Kingfisher’s `.cacheOriginalImage()` for small product thumbnails.
- `ProfileAvatarView.swift` stored full-size remote avatars for tiny circular views.
- `AddProductViewModel.swift` retained both raw image `Data` and decoded SwiftUI `Image` representations simultaneously.

These patterns directly explain the high RSS memory usage and bursty CPU activity observed in the profiling graphs.

By introducing image downsampling, lightweight preview generation, and normalized cache sizing policies, the application can:

- reduce decoded image memory residency,
- lower image decode CPU cost,
- decrease rendering pressure during scrolling,
- improve interaction smoothness,
- and reduce memory spikes in image-heavy screens.

This strategy was prioritized because it directly targets the clearest real bottlenecks discovered during profiling and is expected to produce measurable improvements in the post-optimization profiling graphs without requiring major architectural changes.

---

# 12. Implementation of the Micro-Optimization - Swift

## Code Changes Implemented

The implemented micro-optimization focused on **image downsampling and cache normalization** in the most media-intensive areas of the SwiftUI marketplace application.

The main objective was to reduce:

- RSS memory usage,

- CPU spikes during image rendering,

- oversized decoded image memory,

- and rendering pressure during scrolling and media-heavy interactions.

The optimization was implemented incrementally without changing the overall caching architecture or modifying the visual behavior of the application.

### `CachedAsyncImage.swift`

The optimization consisted of adding **scale-aware target-size image downsampling** before images are stored in memory cache.

Previously, images were decoded as full-resolution `UIImage`s using APIs such as `UIImage(data:)` and `UIImage(contentsOfFile:)`, even when the UI only displayed small thumbnails.

Now, the image pipeline uses `CGImageSource` to generate a decoded thumbnail that matches the actual UI size and display scale before caching.

This preserves:

- disk cache behavior,

- image loading behavior,

- existing cache architecture,

- and UI rendering behavior.

At the same time, it significantly reduces oversized decoded image memory residency.


### `DinoProductImage.swift`

The optimization consisted of replacing Kingfisher’s original-image caching behavior for small product thumbnails.

Previously, the implementation used:

```swift

.cacheOriginalImage()

```

This caused full-resolution images to remain cached even though the UI only displayed small `56–72pt` thumbnails.

The optimized version now uses:

- Kingfisher downsampling,

- target-size thumbnail decoding,

- and scale-aware rendering.

This preserves the same UI appearance while reducing memory pressure and image decoding cost during scrolling.


### `ProfileAvatarView.swift`

The optimization consisted of applying avatar-size image downsampling to remote profile images.

Previously, remote avatars were cached as original-size images even though the UI rendered very small circular avatar views.

The new implementation downscales the image before rendering while preserving:

- avatar loading behavior,

- retry behavior,

- placeholders,

- animations,

- and circular rendering.

This reduces unnecessary memory retention and lowers rendering cost for profile-related screens.

### `AddProductViewModel.swift`

The optimization consisted of separating **upload image data** from **preview image rendering**.

Previously, the add-product flow retained:

- raw image `Data`,

- decoded `UIImage`s,

- and SwiftUI `Image` representations simultaneously.

This created duplicated image memory surfaces during product creation.

The optimized implementation now:

- preserves original image data for uploads,

- but generates lightweight downsampled preview thumbnails for the UI.

This significantly reduces memory usage during:

- image selection,

- preview rendering,

- and add-product interactions.

## Code After Optimization

FILE: CachedAsyncImage.swift (line 24): added scale-aware CGImageSource downsampling before memory caching, while keeping the disk cache behavior.
<img width="662" height="297" alt="image" src="https://github.com/user-attachments/assets/c8247565-b881-4aab-b5ad-75c9ebc4f888" />
FILE: DinoProductImage.swift (line 20): replaced original-image caching with Kingfisher downsampling for thumbnail rows.
<img width="635" height="343" alt="image" src="https://github.com/user-attachments/assets/92a06afe-ebf2-421c-9da5-35b622121ab2" />
FILE: ProfileAvatarView.swift (line 56): added Kingfisher avatar-size downsampling and removed original avatar caching.
<img width="535" height="333" alt="image" src="https://github.com/user-attachments/assets/c430722d-6f43-48b0-b5fc-a06cc86ecb78" />
FILE: AddProductViewModel.swift (line 141): kept upload data separate, but now stores lightweight preview thumbnails instead of full decoded preview images
<img width="669" height="309" alt="image" src="https://github.com/user-attachments/assets/88646c83-e400-476e-80a4-5b6bd818fea8" />

## Explanation of the Implementation


The optimized implementation improves performance by avoiding full-resolution image decoding when the UI only requires small thumbnails or avatar-sized images.

In `CachedAsyncImage.swift`, images are now decoded at the target display size before being inserted into memory cache. This reduces decoded pixel memory usage, which is critical because decoded `UIImage`s consume significantly more memory than compressed JPEG or PNG files.

In `DinoProductImage.swift` and `ProfileAvatarView.swift`, Kingfisher now performs image downsampling before rendering instead of caching original-size images for small UI components. This lowers image decoding cost and reduces memory pressure during scrolling and avatar rendering.

In `AddProductViewModel.swift`, the application no longer keeps large decoded preview images in memory unnecessarily. The upload flow still preserves the original image data for publishing, but the UI now uses lightweight preview thumbnails instead of full decoded images.

Overall, the implementation reduces:

- oversized decoded image memory,

- duplicated image representations,

- CPU spikes caused by image decoding,

- rendering pressure during scrolling,

- and RSS memory usage during image-heavy flows.

This directly addresses the profiling evidence collected before optimization, where:

- RSS memory reached approximately **1.2 GB**,

- CPU spikes reached **154%**,

- and image-heavy screens produced significant rendering pressure during scrolling and product creation flows.
---

# 13. Performance Evaluation After Micro-Optimization - Swift

## Profiling Results After Optimization

| Metric | Result After Optimization |
|--------|---------------------------|
| CPU Percent (`cpu_percent`) | mean 18.84%, median 9.25%, p95 86.95%, max 191.6% |
| RSS KB (`rss_kb`) | mean 708.5 MB, median 745.4 MB, p95 822.2 MB, max 829.3 MB |
| VSZ KB (`vsz_kb`) | mean 401,569 MB, median 401,687 MB, p95 401,689 MB, max 401,691 MB |
| Threads (`threads`) | mean 7.12, median 6.00, p95 13.00, max 17.00 |

## Evidence After Optimization

### Profiling Graphs explanations

| Name of Graph | Use | Explanation / Analysis of Graph |
| --- | --- | --- |
| CPU Percent Timeline | Shows CPU usage across the post-optimization profiling samples. | The graph shows that CPU activity remains bursty after the optimization. The average CPU usage is 18.84%, close to the before-optimization mean of 18.77%, but the post-optimization maximum reaches 191.6%. This means the micro-optimization reduced memory pressure, but CPU spikes still appear during some launch, loading, scrolling, or image-processing moments. |
| CPU Percent Distribution | Shows how CPU samples are distributed across low, medium, and high usage ranges. | Most CPU samples remain in lower ranges, while a smaller number of samples create high spikes. This indicates that CPU pressure is not constant; it is concentrated in short bursts. The optimization should therefore be considered successful mainly for memory reduction, not for CPU stabilization. |
| RSS KB Timeline | Shows resident memory usage over time, converted from KB to MB in the generated report. | This is the most important post-optimization graph. RSS peaks at 829.3 MB after optimization, compared with 1,206.8 MB before optimization. The lower memory ceiling supports the effectiveness of image downsampling, thumbnail-sized cache behavior, and lighter preview images. |
| RSS KB Distribution | Shows the spread of resident memory usage samples after optimization. | The distribution confirms that memory usage shifted downward after the optimization. Mean RSS is now 708.5 MB, compared with 894.8 MB before optimization. This shows that the app is not only avoiding a single large peak, but also reducing sustained resident memory usage across the profiling run. |
| VSZ KB Timeline | Shows virtual memory size over the sampled post-optimization period, converted from KB to MB. | VSZ remains very large and mostly stable, with a mean of 401,569 MB. This metric did not materially change compared with the before-optimization result. Because VSZ represents reserved virtual address space rather than physical memory pressure, RSS is the stronger metric for evaluating this image-memory optimization. |
| VSZ KB Distribution | Shows how virtual memory values are distributed across the post-optimization samples. | The narrow distribution shows that virtual memory usage stayed stable throughout the run. This supports the conclusion that the optimization mainly affected resident decoded image memory, not the app's broad virtual address-space footprint. |
| Threads Timeline | Shows the number of active process threads over time after optimization. | Thread count has a median of 6.00 and a maximum of 17.00 after optimization. The increase in peak thread count compared with the before-optimization maximum of 12.00 suggests that background or system work still occurs during some moments of the flow. This does not invalidate the memory improvement, but it shows that concurrency behavior remains worth monitoring. |
| Threads Distribution | Shows how frequently different thread counts occurred after optimization. | Most samples remain near the baseline thread count, but the distribution includes higher thread-count events. These events may correspond to image loading, cache work, app startup, or system-managed background activity. |
| Top Spikes and Outliers | Highlights the strongest abnormal samples in the post-optimization run. | The graph identifies which metrics produced the largest outliers. In the after-optimization dataset, CPU and thread spikes remain visible, while RSS memory no longer reaches the previous 1.2 GB peak. This supports the conclusion that the optimization improved memory behavior more clearly than CPU behavior. |
| Normalized Timeline Analysis | Plots all detected metrics on a normalized 0-1 scale so their timing patterns can be compared. | Because CPU, RSS, VSZ, and threads use different units, this graph allows their relative movement to be compared on the same scale. It helps identify whether CPU bursts, memory changes, and thread-count increases occur in the same interaction windows after optimization. |

#### Main Takeaway

The after-optimization graphs show a clear improvement in resident memory usage. Peak RSS decreased from 1,206.8 MB to 829.3 MB, and mean RSS decreased from 894.8 MB to 708.5 MB. CPU and thread behavior still show bursts, so the strongest validated benefit of this micro-optimization is reduced memory pressure from image downsampling and cache normalization.


### Graphs evidence 
<img width="1962" alt="image" src="https://github.com/user-attachments/assets/4897151e-a00a-44e8-99be-c845ee37782a" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/efc07cb2-79b2-47e2-8013-41eb51d2e7ce" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/8f242a8d-745f-454d-96f7-c897a86f20cc" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/47c18f75-4655-46ab-b8cc-356757160372" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/b462040a-c6e4-469b-8fcf-a3473b060f3d" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/846950d0-f259-4456-b654-ee5a4b55936f" />
<img width="2145" alt="image" src="https://github.com/user-attachments/assets/99a817bb-a7aa-41f9-8393-48fe62e58c68" />
<img width="2143" alt="image" src="https://github.com/user-attachments/assets/3d86a2c2-b6c0-4fa6-b546-7bf7f6cf03d7" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/078beb0c-d1f4-4225-9195-be4641a6bb1e" />
<img width="1965" alt="image" src="https://github.com/user-attachments/assets/dad57cbe-8ed6-45f6-a88b-457571d237b8" />

## Comparison Before vs After

After implementing the image downsampling and cache-normalization micro-optimization, the profiling results showed a significant reduction in resident memory usage during the marketplace listing creation and product detail rendering flows.

Before optimization, RSS memory usage reached a maximum of approximately **1,206.8 MB**, with a p95 value of **1,042.3 MB** and a mean of **894.8 MB**. After optimization, the maximum RSS memory usage decreased to approximately **829.3 MB**, the p95 RSS decreased to **822.2 MB**, and the mean RSS decreased to **708.5 MB**.

These results represent:

- a **31.3% reduction** in peak resident memory usage,
- a **21.1% reduction** in p95 resident memory usage,
- and a **20.8% reduction** in average resident memory usage.

The profiling evidence strongly suggests that the implemented optimization successfully reduced oversized decoded image memory and improved cache efficiency in image-heavy marketplace screens.

The optimization achieved this by:

- decoding images closer to their actual display size,
- avoiding full-resolution image caching for thumbnails and avatars,
- reducing duplicated image representations,
- and generating lightweight preview thumbnails during the add-product flow.

CPU usage did not improve as clearly as memory usage. Average CPU usage remained nearly unchanged, while p95 and maximum CPU values increased in the post-optimization aggregate dataset. This indicates that bursty CPU activity still occurs during launch, scrolling, image loading, or asynchronous rendering work. However, the optimization was primarily designed to reduce memory pressure rather than eliminate all CPU spikes.

The exported profiling CSV does not contain direct rendering-time, FPS, frame hitch, dropped-frame, or network request metrics. Therefore, improvements in rendering smoothness or network efficiency cannot be claimed as directly measured outcomes. They can only be inferred indirectly from the reduced decoded-image memory pressure and lower resident memory usage.

Overall, the profiling comparison confirms that the micro-optimization improved the efficiency of the selected marketplace feature by significantly reducing unnecessary memory consumption during media-heavy interactions.

---

# 14. Final Justification of the Micro-Optimization - Swift

The implemented micro-optimization is valuable because it directly addresses one of the largest performance bottlenecks identified during profiling: excessive resident memory usage caused by oversized decoded images and inefficient image caching behavior.

Before optimization, the application frequently retained full-resolution decoded images in memory even when the interface only displayed small thumbnails, avatars, or preview components. This behavior caused resident memory usage to exceed **1.2 GB**, creating unnecessary memory pressure during marketplace listing creation, product browsing, and product detail rendering.

The optimization solved this issue by introducing:

- scale-aware image downsampling,
- thumbnail-sized image decoding,
- cache normalization for small UI components,
- and lightweight preview image generation.

The optimization improves the user experience because image-heavy screens now consume significantly less resident memory while preserving the same visual behavior and UI structure. Lower memory pressure reduces the risk of memory-related slowdowns, improves scrolling stability, and helps maintain smoother interactions during listing creation, image preview, and product browsing.

The profiling evidence strongly supports the effectiveness of the optimization:

| RSS Metric | Before Optimization | After Optimization | Improvement |
|------------|---------------------|--------------------|-------------|
| Mean RSS | 894.8 MB | 708.5 MB | 20.8% lower |
| Median RSS | 953.8 MB | 745.4 MB | 21.9% lower |
| P95 RSS | 1,042.3 MB | 822.2 MB | 21.1% lower |
| Max RSS | 1,206.8 MB | 829.3 MB | 31.3% lower |

These results validate that the optimization successfully reduced decoded image memory residency and improved memory efficiency across the profiled marketplace flows.

This optimization is especially important for the scalability and usability of the application because marketplace apps naturally become more media-heavy over time as product catalogs, user-uploaded photos, avatars, and listing previews increase. Without optimization, memory pressure would continue growing as the application scales.

By normalizing image cache behavior and reducing unnecessary decoded image surfaces early in the architecture, the application becomes more capable of handling larger product catalogs and more image-intensive workflows while maintaining stable performance.

Although CPU spikes and thread bursts still appear in some profiling samples, the strongest verified improvement is the substantial reduction in resident memory usage. Future profiling work should extend the analysis with Core Animation FPS metrics, frame-duration analysis, rendering diagnostics, and network instrumentation to validate additional performance improvements beyond memory optimization.

# 15. Ethics Video
Link: https://youtu.be/lbj6A1JG9pg?si=Bbh6242yrduDVfM2