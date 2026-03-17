# 1. Business Questions (BQs)


### **Type 1 - App’s telemetry**

| **Business Question** | **Purpose** | **Why Type 1** |
| --- | --- | --- |
| **How many active users are there in the marketplace per day?** | To understand the overall adoption and usage level of the marketplace. | This is a Type 1 question because it relies exclusively on system-generated behavioral logs that measure system usage. Using automatically collected event data such as login events, session timestamps, user IDs, and interaction records, we calculate daily active users. |
| **What is the average session duration per user?** | To understand the overall usage level of the marketplace and patterns in behavior. | This is a Type 1 question because it relies exclusively on system-generated behavioral logs that measure what users do inside the app without interpreting motivations or experience. |

### **Type 2 - Direct user experience improvement**

| **Business Question** | **Purpose** | **Why Type 2** |
| --- | --- | --- |
| **Which categories generate the highest engagement time per session?** | To identify high-interest or friction areas that may require UX optimization or redesign. | This is a Type 2 question because it focuses on improving the in-app user experience through behavioral analysis. Using internal event logs (screen views, timestamps, navigation paths, session duration), we calculate engagement time per category to optimize flows and enable personalized recommendations. |
| **During which academic periods do users show increased browsing or purchasing activity, and how can this trigger contextual push notifications?** | To activate timely, context-aware notifications that align with user demand patterns. | This is a Type 2 question because it aims to enhance user experience through contextual in-app interventions. By analyzing internal activity logs over time and mapping activity peaks to academic calendar periods, we can trigger automated push notifications during high-demand moments. |
| **How is the behavior in terms of purchase frequency of users who receive personalized push notifications (based on career or enrolled courses) and how can this be leveraged for serving customers more relevant products?** | To evaluate the effectiveness of personalized notifications in increasing transaction frequency and improving user experience relevance. | This is a Type 2 question because it directly aims to improve user experience by showing more relevant products, as a way to do it the impact of personalized in-app communication on user behavior is evaluated. |
| **Which product categories are most frequently viewed or purchased by  users from each academic program?** | To enable segmentation-based personalization and tailored product recommendations. | This is a Type 2 question because it supports customized in-app experiences based on user segmentation. By combining user academic program data with internal viewing and transaction logs, we can identify category preferences and dynamically personalize the home screen and recommendations.  |

### Type 3 - **New or deprecated / updated features**

| **Business Question** | **Purpose** | **Why Type 3** |
| --- | --- | --- |
| **Which core marketplace functionalities are rarely used or frequently abandoned by users?** | To support decisions about which features should be improved, redesigned, deprecated, or replaced. | This is a Type 3 question because it evaluates the performance and relevance of existing features at a functional level. By analyzing internal telemetry data such as feature usage frequency, completion rates, and abandonment events, we can identify underperforming functionalities and make data-driven product decisions. |
| **What percentage of successful transactions involve the “chat with seller” feature?** | To determine whether the chat functionality adds measurable value to the transaction process. | This is a Type 3 question because it assesses the impact of a specific feature on successful outcomes within the app. By linking chat interaction logs with transaction records, we can calculate the proportion of completed purchases that involved chat usage and evaluate its strategic importance. |
| **Which payment methods have low adoption rates (<5%) and may require redesign or removal?** | To optimize the payment experience by identifying underused or inefficient payment options. | This is a Type 3 question because it focuses on evaluating and potentially redesigning a core transactional feature. By analyzing internal transaction data and calculating the percentage distribution of payment method usage, we can detect low-adoption methods and decide whether to improve or remove them. |
| **Does the recently introduced “saved items” feature increase the likelihood of completing a purchase within 7 days?** | To optimize the buying flow and increase revenue. | This is a Type 3 question because it focuses on evaluating the effectiveness of a feature designed to increase the company's revenue. By using this data alongside number of sales and average ticket we can get insights into revenue trends in the company. |

### Type 4 - Benefits from data

| **Business Question** | **Purpose** | **Why Type 4** |
| --- | --- | --- |
| **What categories or types of products generate the highest number of successful transactions in the marketplace?** | To understand where the marketplace delivers the most value and to prioritize categories that strengthen the platform’s impact and relevance. | This question focuses on value generation and outcomes (successful transactions), not just usage or interaction, helping quantify the benefits produced by the data.  |
| **What is the lifetime value from repeat buyers?** | To understand how the marketplace is delivering value along our customers' journey and to understand if the marketplace is truly adding value. | This question focuses on value generation helping quantify the benefits produced by our role as marketplace.  |

### Type 5 - Mix

| **Business Question** | **Purpose** | **Why Type 5** |
|-----------------------|------------|---------------|
| **How can we use academic program information to deliver personalized in-app product recommendations that increase purchase conversion among different student segments?**| To increase transaction rates through segmentation-based personalization aligned with academic context. | This is a Type 5 question because it combines contextual academic information (Type 4) with personalized in-app recommendations and notifications (Type 2) to influence user behavior strategically. By integrating official academic program data with internal browsing and transaction logs, we can segment users by career and dynamically adjust recommendations to measure conversion uplift across segments. |
| **How can we combine users’ academic semester timeline with their past transaction history to predict high-probability purchasing periods and offer personalized promotional offers?**| To increase number of sales and give a better customer-centered experience. | This is a Type 5 question because it combines contextual academic information (Type 4) with personalized in-app recommendations and notifications (Type 2) to influence user behavior strategically. |


---

# 2. Analytics Pipeline

Describe the analytics pipeline used to support the business questions.

## 2.1 Pipeline Overview

Explain the stages of the analytics pipeline.

Example stages:

1. Data collection  
2. Data processing  
3. Data storage  
4. Analytics processing  
5. Visualization or app consumption  

---

## 2.2 Pipeline Diagram

Insert the analytics pipeline diagram.


---

## 2.3 Technologies Used

| Layer | Technology | Purpose |
|------|------------|--------|
| Data collection | | |
| Backend | | |
| Storage | | |
| Analytics | | |

---

# 3. Architectural Design

Describe the architecture of the application.

---

## 3.1 Architectural Style

Example styles:

- MVC
- MVVM
- Clean Architecture
- Layered Architecture
- Microservices

**Selected style:**  

Explain why this architecture was selected.

---

## 3.2 Architecture Diagram

Insert the architecture diagram.


![Architecture Diagram](images/architecture.png)

---

## 3.3 Design Patterns Used

| Pattern | Where it is Used | Rationale |
|--------|-----------------|-----------|
| MVC | | |
| Repository | | |
| Observer | | |
| Singleton | | |

---

## 3.4 Architectural Tactics

Explain the tactics used to address quality attributes.

### Scalability

Explanation

### Maintainability

Explanation

### Performance

Explanation

---

# 4. Implemented Features

List all the features implemented in this sprint.

| Feature | Description | Platform | Implemented By |
|--------|-------------|----------|---------------|
| Feature 1 | | Android / iOS | |
| Feature 2 | | | |
| Feature 3 | | | |

---

# 5. Implemented Views (GUI)

Each team member should implement at least one view.

| View | Description | Platform | Implemented By |
|------|------------|----------|---------------|
| View 1 | | | |
| View 2 | | | |

### Screenshots

Insert screenshots of the implemented views.

---

# 6. Required Functionalities

The application must include the following functionalities.

---

## 6.1 Sensor-Based Functionality

**Sensor used:**  

Examples:
- GPS
- Accelerometer
- Camera

**Description:**

Explain how the sensor is used.

---

## 6.2 Type 2 Business Question Functionality

**Related BQ:**

Explain how the feature answers a Type 2 business question.

---

## 6.3 Context-Aware Feature

Explain how the application adapts to user context.

Examples:

- Location
- Time
- Activity
- Environment

---

## 6.4 Smart Feature

Describe the intelligent feature implemented.

Examples:

- Recommendations
- Predictions
- Personalized suggestions

---

## 6.5 User Authentication

Authentication method used:

- Email / Password
- OAuth
- Firebase Auth
- Supabase Auth

Explain the authentication flow.

---

## 6.6 External Service Integration

External service used:

Examples:

- Google Maps API
- Weather API
- Payment API

Explain how the application connects with the external service and the backend.

---



