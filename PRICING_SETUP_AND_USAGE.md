# ClassyRide Pricing Setup & Usage Flow

This document provides a comprehensive guide on how the dual-engine pricing model (Lagos Intra-State vs. Inter-State) works, how to configure it, and how it is used actively within the application flow.

---

## 1. System Architecture Overview

The ClassyRide pricing engine operates on a hybrid model to accurately reflect real-world vehicle rental economics:

1. **Intra-State (Zone-Based Pricing):** Trips where Origin and Destination are in the same state (primarily Lagos). Uses base fares multiplied by localized zone factors to cover traffic, distance, and localized wear.
2. **Inter-State (Route-Based Pricing):** Trips where Origin and Destination are in different states. Uses flat, predefined route pricing based on distance, nights included, driver accommodation, and road risk.

---

## 2. Configuration & Setup 

### Database Schema
Pricing requires setting up the `Pricing` parent table alongside its dependent tables:
- **`ZonePricing`**: Defines specific intra-state zones (e.g., *Ajah-Epe*, *Mainland*) linked to the parent vehicle.
- **`RoutePricing`**: Defines inter-state endpoints (e.g., *Ibadan*, *Abuja*) with associated overnight inclusion values tied to the parent vehicle.

### Setting Up Base Values (via Admin / Seeding)
When rolling out the backend, base values are orchestrated via the `PricingSeeder.cs`.

**Lagos Multiplier Setup:**
If you need to adjust intra-city scaling, remember the multiplier economics:
* Mainland = Baseline (70% of peak).
* Lagos Island-Lekki = 80%
* Ajah-Epe Axis = Peak (100%)
* Agbara-Badagry = Premium (125%)

**Adding New Inter-State Routes:**
To add a new route (e.g., *Portharcourt*), you must:
1. Define the `Destination` string.
2. Define the `Price` (Base cost including fuel, accommodation, risk).
3. Defines the `Nights` (How many nights the driver stays before incurring multi-day penalties).

---

## 3. Usage Flow: End-to-End Interaction

### Step A: Location Input & Geocoding
1. The user launches the **Booking** or **Quote** page.
2. The UI uses the unified `LocationAutocomplete` component.
3. As the user selects an Origin and Destination, the system resolves real-time coordinates (`lat`, `lng`) and strictly identifies the `administrative_area_level_1` (State) using Google Maps/OSM.

### Step B: Route Classification
Once both locations are selected, the system compares the resolved states:
* If `originState === destinationState` ➔ Flow routed to **Intra-State Logic**.
* If `originState !== destinationState` ➔ Flow routed to **Inter-State Logic**.

### Step C: Parameter Extraction
The frontend waits for the user metric dependencies to stabilize:
* **Distance**: Automatically calculated via Haversine formula locally (and confirmed by Google Directions API).
* **Duration**: Automatically calculated based on traffic conditions and routing.
* **Vehicle Class**: The type of car selected (`Sedan`, `SUV`, `Coaster`).

### Step D: Fare Calculation API 
After an 800ms debounce of stabilized input, the frontend fires a request to `/api/pricing/quote` or `calculateFare`:

```json
{
  "originState": "Lagos",
  "destinationState": "Oyo",
  "distanceInKm": 125.4,
  "durationInMinutes": 95,
  "vehicleType": "sedan",
  "numberOfDays": 2
}
```

### Step E: Backend Execution
1. **Intra-State Resolution:** If it's a local trip, the backend checks the distance/zone. The engine cross-references the requested vehicle against `ZonePricing`.
2. **Inter-State Resolution:** The backend searches `RoutePricing` for a Destination matching the user's input. 
   - *Example:* If traveling to Ibadan, it applies the ₦250,000 flat rate for a Hiace.
   - If the user selects a 3-day trip, but the route only includes 1 `Night`, an overage penalty is symmetrically applied for the extra 2 days.

### Step F: Checkout & Finalization
The calculated `totalFare` and `fareType` are returned to the frontend. This value is locked geographically. When the user submits the final booking checkout, the literal `fareBreakdown` JSON is attached directly to the `Booking` entity to ensure billing immutability if prices fluctuate later.

---

## 4. Administrative Modifiers & Maintenance

### Updating Prices Daily/Weekly
To dynamically keep prices updated against volatility (e.g., fuel price spikes):
1. **Via Database:** Update the specific multiplier rows in `ZonePricing` for localized inflation.
2. **Via Backend AppSettings:** (Planned) Provide administrative endpoints to apply a universal multiplier `e.g., x 1.15` to all underlying values.

### Handling Unmapped Routes
If a user selects an Inter-state route not mapped in `RoutePricing` (e.g., *Sokoto*):
- The system gracefully defaults to a dynamic per-km penalty fall-back algorithm (Base Base-Asset Depreciation + Per-Km Fuel Estimation + Flat Inter-State Premium). 
- *Recommendation:* Always ensure your most frequent high-value routes exist explicitly in `RoutePricing` to maximize margins.
