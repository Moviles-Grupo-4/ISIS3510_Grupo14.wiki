# 1. Revenue Model and Business Description

---

# 2. Ethics Video

---

# 3. FS functional scenarios 

---

# 4. QS quality scenarios

---

# 5. Corrected Empathy Map

---

# 6. Business Questions

## **Type 1 - App’s telemetry**

| **Business Question** | **Purpose** | **Why Type 1** |
| --- | --- | --- |
| How many active users interact with the marketplace per day and how does this evolve over time? | To understand the overall adoption and usage level of the marketplace and detect growth, stagnation, or decline patterns. | This is a Type 1 question because it relies exclusively on system-generated behavioral logs that measure what users do inside the app without interpreting motivations or experience. Using automatically collected event data such as login events, session timestamps, user IDs, and interaction records, we calculate daily active users and analyze usage trends over time. |
| What is the average session duration per user, and how has it changed over the last 3 months? | To understand the overall usage level of the marketplace, patterns in behavior and detect growth. | This is a Type 1 question because it relies exclusively on system-generated behavioral logs that measure what users do inside the app without interpreting motivations or experience. Using automatically collected event data such as login events, session timestamps, user IDs, and interaction records, we calculate daily active users and analyze usage trends over time. |

## **Type 2 - Direct user experience improvement**

| **Business Question** | **Purpose** | **Why Type 2** |
| --- | --- | --- |
| **Which categories generate the highest engagement time per session?** | To identify high-interest or friction areas that may require UX optimization or redesign. | This is a Type 2 question because it focuses on improving the in-app user experience through behavioral analysis. Using internal event logs (screen views, timestamps, navigation paths, session duration), we calculate engagement time per category to optimize flows and enable personalized recommendations. |
| **During which academic periods do users show increased browsing or purchasing activity, and how can this trigger contextual push notifications?** | To activate timely, context-aware notifications that align with user demand patterns. | This is a Type 2 question because it aims to enhance user experience through contextual in-app interventions. By analyzing internal activity logs over time and mapping activity peaks to academic calendar periods, we can trigger automated push notifications during high-demand moments. |
| **Do users who receive personalized push notifications (based on career or enrolled courses) show higher purchase frequency?** | To evaluate the effectiveness of personalized notifications in increasing transaction frequency. | This is a Type 2 question because it directly measures the impact of personalized in-app communication on user behavior. By comparing purchase frequency between users who receive targeted notifications and those who do not, using internal event and transaction data, we can assess conversion uplift. |
| **Which product categories are most frequently viewed or purchased by users from each academic program?** | To enable segmentation-based personalization and tailored product recommendations. | This is a Type 2 question because it supports customized in-app experiences based on user segmentation. By combining user academic program data with internal viewing and transaction logs, we can identify category preferences and dynamically personalize the home screen and recommendations.  |

## Type 3 - **New or deprecated / updated features**

| **Business Question** | **Purpose** | **Why Type 3** |
| --- | --- | --- |
| **Which core marketplace functionalities are rarely used or frequently abandoned by users?** | To support decisions about which features should be improved, redesigned, deprecated, or replaced. | This is a Type 3 question because it evaluates the performance and relevance of existing features at a functional level. By analyzing internal telemetry data such as feature usage frequency, completion rates, and abandonment events, we can identify underperforming functionalities and make data-driven product decisions. |
| **What percentage of successful transactions involve the “chat with seller” feature?** | To determine whether the chat functionality adds measurable value to the transaction process. | This is a Type 3 question because it assesses the impact of a specific feature on successful outcomes within the app. By linking chat interaction logs with transaction records, we can calculate the proportion of completed purchases that involved chat usage and evaluate its strategic importance. |
| **Which payment methods have low adoption rates (<5%) and may require redesign or removal?** | To optimize the payment experience by identifying underused or inefficient payment options. | This is a Type 3 question because it focuses on evaluating and potentially redesigning a core transactional feature. By analyzing internal transaction data and calculating the percentage distribution of payment method usage, we can detect low-adoption methods and decide whether to improve or remove them. |
| **Does the recently introduced “saved items” feature increase the likelihood of completing a purchase within 7 days?** | To optimize the buying flow and increase revenue. | This is a Type 3 question because it focuses on evaluating the effectiveness of a feature designed to increase the company's revenue. By using this data alongside number of sales and average ticket we can get insights into revenue trends in the company. |

## Type 4 - Benefits from data

| **Business Question** | **Purpose** | **Why Type 4** |
| --- | --- | --- |
| **What categories or types of products generate the highest number of successful transactions in the marketplace?** | To understand where the marketplace delivers the most value and to prioritize categories that strengthen the platform’s impact and relevance. | This question focuses on value generation and outcomes (successful transactions), not just usage or interaction, helping quantify the benefits produced by the data.  |
| **What is the lifetime value from repeat buyers?** | To understand how the marketplace is delivering value along our customers' journey and to understand if the marketplace is truly adding value. | This question focuses on value generation helping quantify the benefits produced by our role as marketplace.  |

## Type 5 - Mix

| **Business Question** | **Purpose** | **Why Type 5** |
|-----------------------|------------|---------------|
| **How can we use academic program information to deliver personalized in-app product recommendations that increase purchase conversion among different student segments?**| To increase transaction rates through segmentation-based personalization aligned with academic context. | This is a Type 5 question because it combines contextual academic information (Type 4) with personalized in-app recommendations and notifications (Type 2) to influence user behavior strategically. By integrating official academic program data with internal browsing and transaction logs, we can segment users by career and dynamically adjust recommendations to measure conversion uplift across segments. |
| **How can we combine users’ academic semester timeline with their past transaction history to predict high-probability purchasing periods and offer personalized promotional offers?**| To increase number of sales and give a better customer-centered experience. | This is a Type 5 question because it combines contextual academic information (Type 4) with personalized in-app recommendations and notifications (Type 2) to influence user behavior strategically. |

---

# 7. VD Map
![alt](https://github.com/user-attachments/assets/727d6c2e-6523-499a-a0e8-a7df478d0489)

