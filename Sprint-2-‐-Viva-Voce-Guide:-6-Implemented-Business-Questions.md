# Viva Voce Guide: 6 Implemented Business Questions

This document explains, question by question, how data is captured, when it is sent, how it is processed in BigQuery, and where it is shown in the analytics frontend.

## Q1. How many active users are there in the marketplace per day?

### Where data is captured

- Flutter app lifecycle starts/ends sessions in app root.
- Events: `session_started` (and complementary activity events).

### When it is sent

- Immediately when session starts.
- Sent from Flutter analytics service to backend `POST /v1/events`.

### How it is processed

- Stored in BigQuery table `events`.
- View `vw_daily_active_users` counts distinct `user_id` per day across activity events.

### Where it is visualized

- AnalyticsEngine route: `/questions/q1-daily-active-users`.
- Bar chart of DAU by day.

## Q2. What is the average session duration per user?

### Where data is captured

- Flutter lifecycle closes sessions and computes `duration_seconds`.
- Event: `session_ended`.

### When it is sent

- On pause/inactive/detach and dispose.

### How it is processed

- BigQuery stores `duration_seconds` in raw event.
- View `vw_avg_session_duration_by_user` aggregates by `day` + `user_id`.
- Dashboard query then averages user-level values per day.

### Where it is visualized

- `/questions/q2-average-session-duration`.
- Daily bars in seconds.

## Q3. Which categories generate the highest engagement time per session?

### Where data is captured

- Flutter category interactions and listing views:
  - `category_filter_selected`
  - `listing_viewed`
- Category metadata is attached in event payload.

### When it is sent

- Immediately on category selection and listing detail view.

### How it is processed

- BigQuery view `vw_engagement_time_by_category` computes session-level engagement windows using min/max timestamps by `session_id + category`, then averages.

### Where it is visualized

- `/questions/q3-engagement-time-by-category`.
- Top categories by average engagement seconds.

## Q4. Which product categories are most viewed or purchased by users from each academic program?

### Where data is captured

- Backend event hooks emit:
  - `listing_viewed`
  - `purchase_completed`
- Backend enriches with user profile `major` and listing `category`.

### When it is sent

- During backend business operations (server-side, reliable, transactional context).

### How it is processed

- View `vw_program_category_views_purchases` groups by `major` + `category` and counts views/purchases.

### Where it is visualized

- `/questions/q4-category-preference-by-program`.
- Program/category table with views and purchases.

## Q5. Which core functionalities are rarely used or frequently abandoned?

### Where data is captured

- Start/complete event pairs are emitted:
  - Listing flow: `listing_create_started` -> `listing_published`
  - Purchase flow: `purchase_requested` -> `purchase_completed`
  - Chat flow: `chat_conversation_opened` -> `chat_message_sent`

### When it is sent

- Start events at user action start.
- Completion events at successful completion.

### How it is processed

- View `vw_feature_usage_abandonment` maps starts/completes by feature and computes:
  - `starts`, `completes`, `abandoned`, `abandonment_rate_pct`.

### Where it is visualized

- `/questions/q5-feature-abandonment`.
- Abandonment percentage bars + detail table.

## Q6. What percentage of successful transactions involve chat with seller?

### Where data is captured

- Chat events: `chat_conversation_opened`, `chat_message_sent` (with `listing_id` and `conversation_id`).
- Purchase success: `purchase_completed` (with `purchase_id`, `listing_id`).

### When it is sent

- Chat events from Flutter in real time.
- Purchase completion from backend when verification is confirmed.

### How it is processed

- View `vw_chat_impact_on_transactions`:
  - Takes completed purchases.
  - Finds prior chat evidence for same `user_id + listing_id`.
  - Computes percentage with chat involvement.

### Where it is visualized

- `/questions/q6-chat-impact-on-transactions`.
- KPI cards: total successful, successful with chat, percentage.

## Implementation map (quick reference)

- Flutter telemetry service: `lib/core/analytics/analytics_service.dart`
- Flutter ingestion client: `lib/core/analytics/analytics_remote_data_source.dart`
- Backend ingest endpoint: `app/api/routes.py` (`POST /v1/events`)
- Backend BigQuery writer: `app/analytics/bigquery_writer.py`
- Backend server event hooks: `app/services/marketplace.py`
- Dashboard question routes: `app/questions/[slug]/page.tsx`
