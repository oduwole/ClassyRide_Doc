# ClassyRide Pricing Implementation - Excel Model Integration

## Overview
The pricing system has been updated to match the ClassyRide Pricing Model-3.xlsx specifications with zone-based pricing for Lagos and route-based pricing for inter-state travel.

## Database Schema Changes

### New Tables

1. **ZonePricing** - Lagos zone-based pricing
   - Id (PK)
   - PricingId (FK to Pricing)
   - Zone (string): "Ajah-Epe", "Lagos Island-Lekki", "Mainland", "Beyond Mile 2", "Agbara-Badagary"
   - Price (decimal)

2. **RoutePricing** - Inter-state route pricing
   - Id (PK)
   - PricingId (FK to Pricing)
   - Destination (string): "Ibadan", "Akure", "Benin", "Onitsha", etc.
   - Price (decimal)
   - Nights (int): Number of nights included in the trip

### Updated Models
- **Pricing.cs**: Added navigation properties for ZonePricings and RoutePricings collections

## Pricing Structure (from Excel)

### Within Lagos (12 hours/day) - Zone-based

**Mainland (Base Pricing):**
- Sedan: ₦66,500
- SUV: ₦78,000
- Sienna: ₦73,500
- Hiace Bus: ₦94,500
- Coaster Bus: ₦140,000

**Zone Multipliers:**
- Ajah-Epe Axis: Base price (highest)
- Lagos Island-Lekki: 80% of Ajah-Epe
- Mainland: 70% of Ajah-Epe (lowest)
- Beyond Mile 2: 80% of Ajah-Epe
- Agbara-Badagary: 125% of Ajah-Epe

### Inter-State Travel - Route-based

**Coaster Bus Routes:**
- Ibadan: ₦325,000 (1 night)
- Akure: ₦375,000 (2 nights)
- Benin: ₦450,000 (3 nights)
- Onitsha: ₦525,000 (4 nights)
- Aba: ₦575,000 (5 nights)
- Port Harcourt: ₦575,000 (6 nights)
- Uyo: ₦650,000 (7 nights)
- Calabar: ₦700,000 (8 nights)
- Abuja: ₦750,000 (9 nights)
- Kaduna: ₦850,000 (10 nights)
- Kano: ₦1,100,000 (11 nights)

**Hiace Bus Routes:**
- Ibadan: ₦250,000
- Akure: ₦300,000
- Benin: ₦350,000
- Onitsha: ₦450,000
- Aba: ₦500,000
- Port Harcourt: ₦500,000
- Uyo: ₦550,000

**Sienna & Sedan Routes:**
- See Sheet1(3) in Excel for complete pricing

## API Changes

### New Endpoint
**GET /api/pricing/quote**
- Query params: `zone` (for Lagos zones) OR `destination` (for inter-state)
- Returns pricing with zone/route-specific prices

Example:
```
GET /api/pricing/quote?zone=Ajah-Epe
GET /api/pricing/quote?destination=Ibadan
```

### Updated Endpoints
- **GET /api/pricing**: Now includes ZonePricings and RoutePricings in response
- **GET /api/pricing/{id}**: Now includes ZonePricings and RoutePricings

## Frontend Changes

### Quote.jsx
- Automatically detects if trip is inter-state based on destination
- Fetches appropriate pricing (zone or route-based)
- Displays correct pricing:
  - **Within Lagos**: Price per day × number of days
  - **Inter-state**: Fixed route price (includes nights)

## Data Seeding

**PricingSeeder.cs** seeds:
1. 5 base vehicle types (Sedan, SUV, Sienna, Hiace, Coaster)
2. 25 zone pricing records (5 zones × 5 vehicle types)
3. 40+ route pricing records for inter-state destinations

## Migration Steps

1. Run migration to create new tables:
   ```bash
   dotnet ef migrations add AddZoneAndRoutePricing
   dotnet ef database update
   ```

2. Seeder runs automatically on app startup via Program.cs

## Cost Components (from Excel)

### Within Lagos
- Rental Charge: 30-40%
- Fuel: 25-30%
- Driver Fee: 7-10%
- Depreciation: 5-15%
- Insurance/Other: 2-3%
- Profit Margin: 17%

### Inter-State
- Rental Charge: 30%
- Fuel: 40-42%
- Driver Fee: ₦20,000-₦30,000
- Driver Accommodation: ₦10,000-₦15,000
- Depreciation: ₦7,500-₦15,000
- Insurance/Permits: ₦5,000-₦15,000
- Road Expenses: ₦10,000
- Profit Margin: 15-25%

## Competitive Positioning

ClassyRide pricing is positioned competitively based on market survey:
- BUS360: ₦120,000-₦320,000
- Trip-A-treat: ₦70,000-₦160,000
- AutoDrive: ₦200,000-₦600,000
- Ride on Nigeria: ₦180,000-₦750,000

ClassyRide uses median/average competitor pricing as baseline.

## Notes

- Multi-day inter-state trips: Additional nights calculated at 50% of base price
- Fuel calculation: ₦1,000/liter, 15 km/L efficiency
- Depreciation: Based on ₦8M asset value over 4-year lifespan
- All prices are for 12 hours/day service
