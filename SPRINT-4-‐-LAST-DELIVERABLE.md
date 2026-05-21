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

# 11. Design of the Micro-Optimization - Swift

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

# 12. Implementation of the Micro-Optimization - Swift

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

# 13. Performance Evaluation After Micro-Optimization - Swift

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

# 14. Final Justification of the Micro-Optimization - Swift

Explain why the implemented optimization is valuable for the app.

Include:

- What performance issue was solved.
- How the optimization improves the user experience.
- What evidence from the profiling tool supports the improvement.
- Why this optimization is relevant for the app’s scalability or usability.

Example:

The implemented micro-optimization improved the app by reducing unnecessary processing and making the selected feature more efficient. The profiling comparison before and after the optimization provides evidence that the app now performs better in terms of [insert metric]. This contributes to a smoother user experience and supports the scalability of the application.


***

<br>
<br>

# 15. Ethics Video
Link:
