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

## 3. Business Questions

This section describes the Business Questions implemented in each sprint. Each Business Question is connected to the app’s purpose, collected data, and expected value for the user or business.

### 3.1 Business Questions from Sprint 2

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|-------------|-------------|----------|---------------|----------------|
| BQ1 |  | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ2 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ3 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |



### 3.2 Business Questions from Sprint 3

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|------------|------------|----------|--------------|----------------|
| During which academic periods do users show increased browsing or purchasing activity? | Type 2 | Identifies peaks in activity aligned with academic periods | Browsing logs + transactions + calendar | Time-based aggregation | Timeline / bar chart | Alejandra Fruto |
| How can we combine users’ academic semester timeline with their past transaction history to predict high-probability purchasing periods and offer personalized promotional offers? | Type 5 | Increases sales through personalized timing strategies | User academic profile data, academic semester calendar, successful transaction history, product categories, prices, transaction timestamps, and promotion response events.| Join users with semester phases, aggregate historical purchases by academic program, semester phase, product category, and user segment, then score each segment with a purchase-probability model| ranked offer/transaction bars, and a promotional calendar with timing, category, offer, probability, expected transactions, and segment size. | Daniel Bolívar |
| Which payment methods have low adoption rates (<5%)? | Type 3 | Identifies underused payment methods | Transaction records | Aggregation by method | Pie / bar chart | Jose Ovalle |
| Does the “saved items” feature increase the likelihood of initiating a purchase request? | Type 3 | Evaluates effectiveness of saved items feature as an intent signal | Saved items + purchase requests | Cohort comparison | Conversion chart | Silvana Echeverry |
| What categories generate the highest number of successful transactions? | Type 4 | Identifies top-performing categories | Transactions + categories | Aggregation by category | Ranked bar chart | Juan David Torres |
| What is the lifetime value from repeat buyers? | Type 4 | Measures revenue from repeat users | Transaction history | Aggregation per user | Distribution chart | Juan Esteban Ríos |

### 3.3 Business Questions from Sprint 4

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by |
|------------------|------|-------------|-------------|----------|---------------|----------------|
| BQ1 |  | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ2 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |
| BQ3 | | Describe the business question and its purpose. | Indicate the dataset, API, local storage, or collected data used. | Explain the data processing steps used to answer the question. | Describe the chart, table, dashboard, or UI component used to show the result. | Team member name |


---

## 4. Technical Strategies

This section explains the main technical strategies used in the app, including connectivity, local storage, multi-threading, and caching.

### 4.1 Connectivity Strategy

Describe the eventual connectivity strategy used or proposed for the app.

Include:

- How the app connects to external services or APIs.
- How the app handles online and offline scenarios.
- How data synchronization is managed.
- What happens when there is no internet connection.
- How the app recovers or updates data when the connection is restored.

Example:

The app follows an offline-first strategy where the user can continue using the main functionalities even without an internet connection. Data is stored locally and synchronized with the remote server when connectivity becomes available. This strategy improves reliability and user experience, especially in contexts where internet access may be unstable.

### 4.2 Local Storage Strategy

Describe how the app stores data locally.

Include:

- What data is stored locally.
- Which local storage technology is used.
- Why this storage strategy was selected.
- How the local data supports offline usage.
- How the app keeps local data consistent.

Example:

The app uses local storage to save essential user data and app information needed for offline access. This allows users to continue interacting with the app even when the device is not connected to the internet. The local storage strategy improves availability and reduces unnecessary network requests.

### 4.3 Multi-threading Strategy

Describe how the app handles tasks that may affect performance.

Include:

- Which tasks are executed outside the main thread.
- How the app avoids blocking the UI.
- How background processing improves responsiveness.
- Any async, isolate, worker, or threading mechanism used.

Example:

The app uses asynchronous processing to avoid blocking the main UI thread during expensive operations such as data loading, processing, or synchronization. This strategy improves responsiveness and ensures that the user interface remains smooth while background tasks are executed.

### 4.4 Caching Strategy

Describe the caching strategy implemented or proposed in the app.

Include:

- What data is cached.
- Where the cached data is stored.
- When cached data is reused.
- How the cache is updated or invalidated.
- How caching improves performance.

Example:

The app uses caching to reduce repeated data loading and avoid unnecessary computations or network requests. Frequently accessed data is temporarily stored and reused when possible. This improves loading times, reduces resource consumption, and creates a smoother user experience.

---

## 5. Micro-Optimization Strategy

This section presents the design, implementation, and justification of the micro-optimization strategy applied within the app. The process includes profiling before the optimization, implementation of the optimization, and profiling after the optimization.

---

## 6. Performance Evaluation Before Micro-Optimization

### 6.1 Feature or Component Analyzed

Describe the feature, screen, or component selected for optimization.

Example:

The selected component for optimization was [insert component or screen], because it presented performance issues such as unnecessary rebuilds, high rendering time, memory usage, slow loading, or inefficient data processing.

### 6.2 Profiling Tool Used

Specify the profiling tool used to evaluate the app before the optimization.

Example:

The profiling analysis was performed using [Flutter DevTools / Android Studio Profiler / Chrome DevTools / Xcode Instruments / other tool].

### 6.3 Initial Profiling Results

Add screenshots, tables, or exported results from the profiling tool before implementing the optimization.

| Metric | Result Before Optimization | Observation |
|--------|----------------------------|-------------|
| CPU usage | Insert result | Explain the behavior observed. |
| Memory usage | Insert result | Explain the behavior observed. |
| Rendering time | Insert result | Explain the behavior observed. |
| Frame rate / Jank | Insert result | Explain the behavior observed. |
| Network requests | Insert result | Explain the behavior observed. |

### 6.4 Evidence Before Optimization

Add screenshots or links to the profiling evidence.

```text
Insert screenshots, links, or profiling results here.