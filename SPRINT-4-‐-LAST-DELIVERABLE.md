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
| Adaptive brightness persistence | Stores the user's adaptive brightness preference locally with SharedPreferences so the setting survives app restarts | All sub-team |
| Offline resource browsing cache | Caches resource listing and detail snapshots so recently loaded marketplace data can still be shown during intermittent connectivity | All sub-team |
| Authenticated image caching | Caches protected listing images using authenticated requests and CachedNetworkImage to reduce repeated network downloads | All sub-team |

### Functionalities Implemented in Sprint 4

| Feature | Description | Implemented by |
|--------|-------------|----------------|
| Add comments to post | Implemented a dedicated view allowing users to submit and view comments on a post. The data persistence is handled via a local storage strategy utilizing SQLite to ensure reliable data management and a seamless user flow. | Daniel Bolivar |
| Feature 2 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 3 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |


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
|--------|-------------|----------------|
| Feature 1 | Describe the functionality implemented in Sprint 3. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 2 | Describe the functionality implemented in Sprint 3. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 3 | Describe the functionality implemented in Sprint 3. Include relevant design details, UI decisions, or user flow information. | Team member name |

### Functionalities Implemented in Sprint 4

| Feature | Description | Implemented by |
|--------|-------------|----------------|
| Feature 1 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 2 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 3 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |

---
<br>
<br>

# 3. Business Questions

This section describes the Business Questions implemented in each sprint. Each Business Question is connected to the app’s purpose, collected data, and expected value for the user or business.

## Business Questions from Sprint 2

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|-------------|-------------|----------|---------------|----------------|
| BQ1 |  | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ2 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ3 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |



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
|------------------|------|-------------|-------------|----------|---------------|----------------|
| Which product categories should be recommended to students from each academic program based on purchase behavior and engagement signals? | Type 5 | The purpose is to personalize marketplace recommendations by identifying category affinity per academic program, using confirmed purchases plus earlier intent signals. | BigQuery `dino_analytics.events` table. Uses collected app events such as `purchase_completed`, `purchase_requested`, `purchase_cancelled`, `listing_viewed`, `item_saved`, `listing_favorited`, chat events, `purchase_method_selected`, listing creation/publishing events, academic program, category, listing ID, conversation ID, session duration, and price when available. | Normalize event fields, resolve category from direct event data, listing IDs, and conversation-linked listings, remove Unknown programs/categories, deduplicate purchase events, aggregate purchase and engagement signals by academic program and category, calculate a weighted `recommendation_score`, calculate confidence share within each program, rank categories, and assign recommendation tiers. Higher score means stronger recommendation. | A page in the dashboard for Q12 with KPI cards, bar chart for top recommendation score by program, bar chart for recommendation confidence by program, and a detailed table showing program, rank, category, score, confidence, purchases, requests, views, saves, chats, and tier. | Daniel Bolivar |
| BQ2 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ3 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |


---
<br>
<br>

# 4. Technical Strategies

This section explains the main technical strategies used in the app, including connectivity, local storage, multi-threading, and caching.

## Flutter (Alejandra Fruto, Daniel Bolívar, Juan David Torres)

### Eventual Connectivity Strategies

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Code Reference | Implemented by |
|---------|-----------------|--------------|--------------------|---------------|----------------|
|||||||

### Eventual Connectivity Showcase


### Local Storage Strategies
| Type | What is Stored | Why | Implementation | Code Reference | Implemented by |
|------|----------------|-----|----------------|---------------|----------------|
|||||||



### Multi-threading /Concurrency Strategies
| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
||||||



### Caching Strategies

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Code Reference | Implemented by |
|------|----------------|------------------|----------------------|---------------|----------------|
|||||||



***


## Swift (Juan Esteban Ríos, José Ovalle, Silvana Echeverry)

### Eventual Connectivity Strategies

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Code Reference | Implemented by |
|---------|-----------------|--------------|--------------------|---------------|----------------|
|||||||

### Eventual Connectivity Showcase


### Local Storage Strategies
| Type | What is Stored | Why | Implementation | Code Reference | Implemented by |
|------|----------------|-----|----------------|---------------|----------------|
|||||||



### Multi-threading /Concurrency Strategies
| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
||||||



### Caching Strategies

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Code Reference | Implemented by |
|------|----------------|------------------|----------------------|---------------|----------------|
|||||||


---
<br>
<br>

# 5. Performance Evaluation Before Micro-Optimization - Flutter

## Feature or Component Analyzed

Describe the feature, screen, or component selected for optimization.

Example:

The selected component for optimization was [insert component or screen], because it presented performance issues such as unnecessary rebuilds, high rendering time, memory usage, slow loading, or inefficient data processing.

## Profiling Tool Used

Specify the profiling tool used to evaluate the app before the optimization.

Example:

The profiling analysis was performed using [Flutter DevTools / Android Studio Profiler / Chrome DevTools / Xcode Instruments / other tool].

## Initial Profiling Results

Add screenshots, tables, or exported results from the profiling tool before implementing the optimization.

| Metric | Result Before Optimization | Observation |
|--------|----------------------------|-------------|
| CPU usage | Insert result | Explain the behavior observed. |
| Memory usage | Insert result | Explain the behavior observed. |
| Rendering time | Insert result | Explain the behavior observed. |
| Frame rate / Jank | Insert result | Explain the behavior observed. |
| Network requests | Insert result | Explain the behavior observed. |

## Evidence Before Optimization

Add screenshots or links to the profiling evidence.

```text
Insert screenshots, links, or profiling results here.


## Code Before Optimization

Add the relevant code snippet before the optimization.

```dart
// Insert the code before optimization here
```

## Problem Identified

Explain the performance problem identified through profiling.

Example:

The profiling results showed that the component was rebuilding more times than necessary, which increased rendering time and affected the smoothness of the user interface. This behavior was caused by [explain the cause].

---

# 6. Design of the Micro-Optimization - Flutter

## Optimization Strategy Selected

Describe the selected micro-optimization strategy.

Possible examples:

- Reducing unnecessary widget rebuilds.
- Using `const` widgets.
- Moving expensive computations outside the build method.
- Implementing lazy loading.
- Optimizing list rendering.
- Caching repeated results.
- Reducing unnecessary API calls.
- Optimizing image loading.
- Using asynchronous processing.
- Improving state management.

## Justification of the Strategy

Explain why this optimization was selected and how it addresses the identified problem.

Example:

This strategy was selected because the profiling results showed that the main issue was related to unnecessary rebuilds and repeated calculations. By reducing these operations, the app can render the screen more efficiently and improve the user experience.

---

# 7. Implementation of the Micro-Optimization - Flutter

## Code Changes Implemented

Explain the changes made in the code.

Example:

The optimization consisted of [describe the code change]. This reduced the amount of work performed during rendering and improved the efficiency of the selected feature.

## Code After Optimization

Add the relevant code snippet after the optimization.

```dart
// Insert the code after optimization here
```

## Explanation of the Implementation

Explain how the new code improves performance.

Example:

The optimized version avoids repeated execution of expensive operations and reduces unnecessary UI updates. As a result, the component performs fewer computations and the app becomes more responsive.

---

# 8. Performance Evaluation After Micro-Optimization - Flutter

## Profiling Results After Optimization

Add screenshots, tables, or exported results from the profiling tool after implementing the optimization.

| Metric | Result Before Optimization | Result After Optimization | Improvement |
|--------|----------------------------|---------------------------|-------------|
| CPU usage | Insert result | Insert result | Explain improvement. |
| Memory usage | Insert result | Insert result | Explain improvement. |
| Rendering time | Insert result | Insert result | Explain improvement. |
| Frame rate / Jank | Insert result | Insert result | Explain improvement. |
| Network requests | Insert result | Insert result | Explain improvement. |

## Evidence After Optimization

Add screenshots or links to the profiling evidence after the optimization.

```text
Insert screenshots, links, or profiling results here.
```

## Comparison Before vs After

Explain the difference between the profiling results before and after the optimization.

Example:

After implementing the micro-optimization, the profiling results showed a reduction in [CPU usage / memory usage / rendering time / frame jank / network requests]. This indicates that the optimization improved the performance of the selected feature and reduced unnecessary resource consumption.

---

# 9. Final Justification of the Micro-Optimization - Flutter

Explain why the implemented optimization is valuable for the app.

Include:

- What performance issue was solved.
- How the optimization improves the user experience.
- What evidence from the profiling tool supports the improvement.
- Why this optimization is relevant for the app’s scalability or usability.

Example:

The implemented micro-optimization improved the app by reducing unnecessary processing and making the selected feature more efficient. The profiling comparison before and after the optimization provides evidence that the app now performs better in terms of [insert metric]. This contributes to a smoother user experience and supports the scalability of the application.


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
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/6ea11f2a-6aae-4197-bccb-68a8c9e04a9a" />
<img width="1962" height="1025" alt="image" src="https://github.com/user-attachments/assets/60d0dd21-6f7c-4360-b35e-dfac61d3c142" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/fc2d2a5d-9139-4a68-a381-f3169c429c4b" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/19443ab8-4e7f-43e2-b26b-352ed234e9d0" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/270bd6fd-f250-4c8e-adbe-deaedd86f1ab" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/109fc6af-e75b-47c1-aeb0-beb1b2b92bbb" />
<img width="2145" height="1061" alt="image" src="https://github.com/user-attachments/assets/8b012621-c6e2-4fe3-b26a-d054a9c9f917" />
<img width="2143" height="1205" alt="image" src="https://github.com/user-attachments/assets/08890787-4bf0-43d9-a37a-129548105f17" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/91929cc3-ce67-4ee3-8ee5-596fe80c07d6" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/0d6dae4f-e310-4440-9704-7c28d7df716b" />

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
<img width="1962" height="1025" alt="image" src="https://github.com/user-attachments/assets/4897151e-a00a-44e8-99be-c845ee37782a" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/efc07cb2-79b2-47e2-8013-41eb51d2e7ce" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/8f242a8d-745f-454d-96f7-c897a86f20cc" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/47c18f75-4655-46ab-b8cc-356757160372" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/b462040a-c6e4-469b-8fcf-a3473b060f3d" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/846950d0-f259-4456-b654-ee5a4b55936f" />
<img width="2145" height="1061" alt="image" src="https://github.com/user-attachments/assets/99a817bb-a7aa-41f9-8393-48fe62e58c68" />
<img width="2143" height="1205" alt="image" src="https://github.com/user-attachments/assets/3d86a2c2-b6c0-4fa6-b546-7bf7f6cf03d7" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/078beb0c-d1f4-4225-9195-be4641a6bb1e" />
<img width="1965" height="1025" alt="image" src="https://github.com/user-attachments/assets/dad57cbe-8ed6-45f6-a88b-457571d237b8" />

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
Link:
