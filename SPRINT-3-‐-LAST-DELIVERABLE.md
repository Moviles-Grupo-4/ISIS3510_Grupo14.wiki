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
| | | |

---

### Sprint 3 Newly Implemented Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Chat between users | Enables real-time communication between buyers and sellers | All the Flutter team |

---

## Swift (Juan Esteban Ríos, Jose Ovalle, Silvana Echeverry)

### Sprint 2 Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
| Nearby listings | Retrieves and displays listings based on user location | Juan Esteban Ríos |
| Weather advice | Provides contextual recommendations based on weather conditions | Juan Esteban Ríos |
| Forgot password | Allows users to reset password via backend flow | Juan Esteban Ríos |
| Maps integration | Displays interactive map for selecting pickup points | Juan Esteban Ríos |
| Voice messages (chat) | Enables recording, sending, and playing audio messages | Juan Esteban Ríos |
| | | |

---

### Sprint 3 Newly Implemented Features

| Feature | Description | Implemented by |
|--------|------------|----------------|
|Pending | | |

---

# 2. Business Questions

| Business Question | Type | Description | Data Source | Pipeline | Visualization | Implemented by | Platform |
|------------------|------|------------|------------|----------|--------------|----------------|----------|
| During which academic periods do users show increased browsing or purchasing activity? | Type 2 | Identifies peaks in activity aligned with academic periods | Browsing logs + transactions + calendar | Time-based aggregation | Timeline / bar chart | Alejandra Fruto | Flutter |
| How can we combine users’ academic semester timeline with their past transaction history to predict high-probability purchasing periods and offer personalized promotional offers? | Type 5 | Increases sales through personalized timing strategies | Pending | Pending | Pending | Daniel Bolívar | Flutter |
| Which payment methods have low adoption rates (<5%)? | Type 3 | Identifies underused payment methods | Transaction records | Aggregation by method | Pie / bar chart | Jose Ovalle | Swift |
| Does the “saved items” feature increase the likelihood of completing a purchase within 7 days? | Type 3 | Evaluates effectiveness of saved items feature | Saved items + transactions | Cohort comparison | Conversion chart | Silvana Echeverry | Swift |
| What categories generate the highest number of successful transactions? | Type 4 | Identifies top-performing categories | Transactions + categories | Aggregation by category | Ranked bar chart | Juan David Torres | Flutter |
| What is the lifetime value from repeat buyers? | Type 4 | Measures revenue from repeat users | Transaction history | Aggregation per user | Distribution chart | Juan Esteban Ríos | Swift |

---

# 3. Sprint 3 – Technical Strategies

## Flutter (Alejandra Fruto, Daniel Bolívar, Juan David Torres)

### Eventual Connectivity

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Implemented by | Showcase |
|---------|-----------------|--------------|--------------------|----------------|----------|
| Offline listing creation and intermittent connectivity | Local drafts, cached listings, no UI blocking | Queue-first + background sync + write-through refresh | Backend as source of truth, retry with stored errors | Juan David Torres | Insert images here |

---

### Multi-threading / Concurrency

| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
| Futures + async/await + handlers | Prevent UI blocking and enable background operations | Non-blocking publish flow, background sync, sequential async execution | resource_editor_page.dart, offline_listing_sync_service.dart, di.dart, app.dart | Juan David Torres |

---

### Caching

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Implemented by |
|------|----------------|------------------|----------------------|----------------|
| LRU (memory) + SQLite (disk) | My Listings data and recent accesses | Custom LRU + SQLite | Invalidate after sync + write-through updates | Juan David Torres |

---

### Local Storage

| Type | What is Stored | Why | Implementation | Implemented by |
|------|----------------|-----|----------------|----------------|
| SQLite relational database | Drafts, photos, pickup points, cached listings | Offline support, persistence, performance | Normalized schema, foreign keys, CRUD operations, migrations | Juan David Torres |

---

## Swift (Juan Esteban Ríos, Jose Ovalle, Silvana Echeverry)

### Eventual Connectivity

| Scenario | Offline Behavior | Sync Strategy | Conflict Resolution | Implemented by | Showcase |
|---------|-----------------|--------------|--------------------|----------------|----------|
| Pending | | | | | |

---

### Multi-threading / Concurrency

| Strategy | Why | Implementation | Code Reference | Implemented by |
|---------|-----|---------------|---------------|----------------|
| Pending | | | | |

---

### Caching

| Type | What is Cached | Tools / Libraries | Invalidation Strategy | Implemented by |
|------|----------------|------------------|----------------------|----------------|
| Pending | | | | |

---

### Local Storage

| Type | What is Stored | Why | Implementation | Implemented by |
|------|----------------|-----|----------------|----------------|
| Pending | | | | |