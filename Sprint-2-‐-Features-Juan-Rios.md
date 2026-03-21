# Context-Aware Functionality: Closest to you (Nearby Listings)

<img width="750" height="1584" alt="image" src="https://github.com/user-attachments/assets/5168452e-b834-4f8d-865e-fbf1a8c6251e" />

## What makes it context-aware

This functionality adapts output based on the user's **current physical location**.

Context signals used:
- current latitude/longitude from device geolocation,
- pickup location of each listing.

Because the result changes depending on where the user is, this is clearly a context-aware feature.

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

# SMART Functionality: What's the weather? (Changing meeting point)

<img width="772" height="1578" alt="image" src="https://github.com/user-attachments/assets/15d8a1bc-5956-42fe-9fa2-5bcd52c3b735" />

## What makes it SMART

This functionality uses data via the Apple WeatherKit to change user behavior.

## Why this satisfies the requirement

This feature indicates to the user clearly the state of the weather to help them decide if they should change the meeting point based on it. 
- user sees weather report to take his own conclusions,
- user is given a recommendation,

That is a direct implementation of a SMART functionality powered by a local API letting iOS take care of the out-of-device communication.

