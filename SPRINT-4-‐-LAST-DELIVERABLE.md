# Sprint 4 Wiki Documentation

## 1. Value Proposition

### 1.1 Proposed Value Proposition

Our app provides value by helping users solve a specific problem through an accessible, data-driven, and efficient digital solution. The implemented features allow users to interact with the system in a practical way, while the business questions transform collected data into useful insights for decision-making.

The value proposition of the app is based on:

- The features implemented across Sprint 2, Sprint 3, and Sprint 4.
- The business questions implemented during the development process.
- The proposed revenue model.
- The collected data and how it supports decision-making.
- The app’s technical strategies, including connectivity, local storage, multi-threading, caching, and performance optimization.

### 1.2 Justification Based on Implemented Features

| Implemented Feature | How It Supports the Value Proposition |
|--------------------|----------------------------------------|
| Feature 1 | Explain how this feature creates value for the users or the business. |
| Feature 2 | Explain how this feature improves the user experience or solves a relevant problem. |
| Feature 3 | Explain how this feature supports the main purpose of the app. |

### 1.3 Justification Based on Business Questions

| Business Question | Value Generated |
|------------------|----------------|
| BQ1 | Explain how this question supports analysis, decision-making, or business understanding. |
| BQ2 | Explain how this question helps transform collected data into useful insights. |

### 1.4 Justification Based on the Proposed Revenue Model

The proposed revenue model is based on [insert revenue model]. This model is appropriate because it aligns with the target users, the value provided by the app, and the scalability of the product.

Possible revenue models:

- Freemium model.
- Subscription model.
- One-time payment.
- Advertising-based model.
- Commission-based model.
- Business-to-business model.

This revenue model allows the app to generate income while maintaining accessibility and usefulness for its intended users.

### 1.5 Justification Based on Collected Data

The collected data supports the value proposition because it allows the app to answer the implemented Business Questions and generate useful insights.

Include:

- What data is collected.
- Why this data is useful.
- How the data is used to answer the Business Questions.
- How the data improves the product, the user experience, or the business strategy.

---

## 2. Implemented Functionalities and Design Details

This section lists all the functionalities implemented in the project, clearly differentiating which features correspond to Sprint 2, Sprint 3, and Sprint 4.

### 2.1 Functionalities Implemented in Sprint 2

| Feature | Description | Implemented by |
|--------|-------------|----------------|
| Feature 1 | Describe the functionality implemented in Sprint 2. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 2 | Describe the functionality implemented in Sprint 2. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 3 | Describe the functionality implemented in Sprint 2. Include relevant design details, UI decisions, or user flow information. | Team member name |

### 2.2 Functionalities Implemented in Sprint 3

| Feature | Description | Implemented by |
|--------|-------------|----------------|
| Feature 1 | Describe the functionality implemented in Sprint 3. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 2 | Describe the functionality implemented in Sprint 3. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 3 | Describe the functionality implemented in Sprint 3. Include relevant design details, UI decisions, or user flow information. | Team member name |

### 2.3 Functionalities Implemented in Sprint 4

| Feature | Description | Implemented by |
|--------|-------------|----------------|
| Feature 1 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 2 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |
| Feature 3 | Describe the functionality implemented in Sprint 4. Include relevant design details, UI decisions, or user flow information. | Team member name |

---

## 3. Business Questions

This section describes the Business Questions implemented in each sprint. Each Business Question is connected to the app’s purpose, collected data, and expected value for the user or business.

### 3.1 Business Questions from Sprint 2

| Business Question | Type | Rationale | Implemented by |
|------------------|------|-----------|----------------|
| BQ1 | Descriptive / Predictive / Prescriptive / Diagnostic | Explain why this question is relevant for the app and how it creates value. | Team member name |
| BQ2 | Descriptive / Predictive / Prescriptive / Diagnostic | Explain why this question is relevant for the app and how it creates value. | Team member name |

### 3.2 Business Questions from Sprint 3

| Business Question | Type | Rationale | Implemented by |
|------------------|------|-----------|----------------|
| BQ1 | Descriptive / Predictive / Prescriptive / Diagnostic | Explain why this question is relevant for the app and how it creates value. | Team member name |
| BQ2 | Descriptive / Predictive / Prescriptive / Diagnostic | Explain why this question is relevant for the app and how it creates value. | Team member name |

### 3.3 Business Questions from Sprint 4

| Business Question | Type | Rationale | Implemented by |
|------------------|------|-----------|----------------|
| BQ1 | Descriptive / Predictive / Prescriptive / Diagnostic | Explain why this question is relevant for the app and how it creates value. | Team member name |
| BQ2 | Descriptive / Predictive / Prescriptive / Diagnostic | Explain why this question is relevant for the app and how it creates value. | Team member name |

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