# Analytics Functionality: Type 2 Question Q4  
## Which product categories are most viewed or purchased by users from each academic program?

## What makes it a Type 2 analytics functionality
This functionality answers a **descriptive/aggregated analytics question** by combining behavioral events with user academic program information. With the answer of this question we are gonna give recomendations to the user.

### Context/data signals used
- `listing_viewed` events
- `purchase_completed` events
- user academic program (`major`) from user profile
- listing category from the listing involved in the event


---

## End-to-end flow

### A) Where data is captured
**File**  
`ISIS3510_G14_BACKEND/app/services/marketplace.py`

### Key flow in that file
Backend emits analytics events during real business operations, especially:
- when a user opens a listing:
  - `listing_viewed`
- when a purchase is completed:
  - `purchase_completed`

These events are emitted from backend service methods, not only from the client.

### Why this matters
This makes the capture more reliable because it happens in transactional backend flows:
- listing detail read
- purchase confirmation/completion

The backend also enriches each event with:
- the current user’s `major`
- the listing `category`

So the event already carries the dimensions needed to answer Q4.

---

### B) Event ingestion and enrichment
**Files**
- `ISIS3510_G14_BACKEND/app/api/routes.py`
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

### Key flow
- Client analytics can also be posted to:
  - `POST /v1/events`
- Inside backend service logic, `_track_analytics_event(...)` and `ingest_analytics_events(...)` send telemetry to analytics storage.
- Before writing the event, backend resolves:
  - current user profile
  - current role
  - current academic program (`major`)
  - current category

This means Q4 does not depend only on raw frontend telemetry.  
The backend is responsible for attaching the important academic context.

---

### C) Analytics writer / persistence layer
**File**  
`ISIS3510_G14_BACKEND/app/analytics/bigquery_writer.py`

### What happens
`BigQueryAnalyticsWriter.track(...)` writes each event into the BigQuery events table with fields such as:
- `event_name`
- `user_id`
- `major`
- `category`
- `listing_id`
- `purchase_id`
- `event_timestamp`

This creates the raw event stream used later for analytics views.

### Relevant event names for Q4
- `listing_viewed`
- `resources_viewed`
- `purchase_completed`

---

### D) BigQuery transformation layer
**File**  
`ISIS3510_G14_BACKEND/app/analytics/bigquery_writer.py`

### View used
`vw_program_category_views_purchases`

### What the view does
The view:
- groups events by academic program and category
- counts how many times a category was viewed
- counts how many purchases were completed
- normalizes labels so output is cleaner

### Logic
- `major` becomes `academic_program`
- `category` is normalized for reporting
- `COUNTIF(...)` computes:
  - `views`
  - `purchases`

This is the core analytics computation for Q4.

---

### E) Backend bootstrap of analytics resources
**File**  
`ISIS3510_G14_BACKEND/app/analytics/bigquery_writer.py`

### What happens
When analytics bootstrap is enabled, backend automatically:
- creates dataset if needed
- creates/ensures the events table
- recreates analytics views including:
  - `vw_program_category_views_purchases`

This ensures the analytical question can be answered without manual SQL execution every time.

---

### F) Dashboard visualization
**File**  
`ISIS_3510_G14_AnalyticsEngine/app/questions/[slug]/page.tsx`

### Route
`/questions/q4-category-preference-by-program`

### What happens
The dashboard runs a query against:
- `vw_program_category_views_purchases`

Then it renders a table with:
- Program
- Category
- Views
- Purchases

The UI also explains that legacy activity without saved academic program may still appear as `Unknown`.

---

### G) Source of academic program data
**Files**
- `dinoapp/dinoapp/lib/features/auth/presentation/register_page.dart`
- `dinoapp/dinoapp/lib/features/auth/data/repositories_impl/auth_repository_impl.dart`
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

### What happens
- During registration, the app now asks for academic program.
- That value is sent through bootstrap/profile creation.
- Backend stores it in the user profile as `major`.
- Later, when the user views or buys listings, backend includes that `major` in analytics events.

This is what makes the Q4 grouping by academic program possible.

---

## Where data is captured
Backend event hooks emit:
- `listing_viewed`
- `purchase_completed`

Backend enriches each event with:
- user profile `major`
- listing `category`

---

## When it is sent
During backend business operations, in server-side transactional context:
- when a listing is viewed
- when a purchase is completed
- optionally through `POST /v1/events` for client telemetry

---

## How it is processed
BigQuery view:
- `vw_program_category_views_purchases`

This view:
- groups by `academic_program + category`
- counts views
- counts purchases

---

## Where it is visualized
**Dashboard route:**
- `/questions/q4-category-preference-by-program`

It is shown as a table with:
- Program
- Category
- Views
- Purchases

![Dashboard](https://github.com/user-attachments/assets/196600b6-2013-482e-8d55-2cbf21554a0d)


**App:**

It is shown as a recommendation section of listings (section of featured for you):

<img width="497" height="885" alt="image" src="https://github.com/user-attachments/assets/9190722c-286f-433f-b695-6b678c2d54cd" />

---


## Additional note
This same Q4 result is now also usable operationally:
the backend can read the top categories for a user’s academic program and recommend listings accordingly in the app.
