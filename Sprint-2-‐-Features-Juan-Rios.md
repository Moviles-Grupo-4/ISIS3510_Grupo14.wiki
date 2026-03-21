# Context-Aware Functionality: Closest to you (Nearby Listings)

<img width="750" height="1584" alt="image" src="https://github.com/user-attachments/assets/5168452e-b834-4f8d-865e-fbf1a8c6251e" />

## What makes it context-aware

This functionality adapts output based on the user's **current physical location**.

Context signals used:
- current latitude/longitude from device geolocation,
- pickup location of each listing.

Because the result changes depending on where the user is, this is clearly a context-aware feature.

---

## End-to-end flow

---

## Backend API endpoint used

### File
- `ISIS3510_G14_BACKEND/app/api/routes.py`

### Endpoint
- `GET /v1/listings/nearby`

### Inputs
- `latitude`
- `longitude`
- `radius_km`
- `limit`
- `offset`

This endpoint makes context explicit in API design.

---

## Backend service logic (context filtering)

### File
- `ISIS3510_G14_BACKEND/app/services/marketplace.py`

### Method
- `list_nearby_listings(...)`

### Logic
1. Load active listings from store.
2. Skip listings without pickup location.
3. Compute distance from user coordinates to listing pickup coordinates.
4. Keep only listings where distance <= radius window.
5. Sort by nearest first.
6. Return paginated nearby list.

This is the core context-aware computation.

---

## Why this satisfies the requirement

This feature uses runtime context (location) to produce different behavior and results:
- user in one area sees one set of products,
- user elsewhere sees a different set,

That is a direct implementation of context-aware functionality.
