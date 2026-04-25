# ClassyRide Nigerian Inter-State & Intra-State Fare Pricing - Integration Guide

## Overview
This guide explains how the pricing system works end-to-end in ClassyRide with Nigerian inter-state and intra-state fare handling.

## Architecture Flow

```
User (classyride_react)
    ↓
1. User enters origin & destination addresses
2. Selects vehicle type
3. Enters distance in kilometers
    ↓
BookingModal Component
    ↓
4. Calls /api/booking/calculate-fare endpoint
5. Backend determines if trip is inter-state or intra-state
6. Retrieves pricing configuration from classyride-admin setup
7. Calculates fare based on trip type and distance
    ↓
8. Display calculated fare to user
9. User confirms booking
    ↓
10. Calls /api/booking endpoint with calculated fare
    ↓
Admin (classyride-admin)
    ↓
11. Receives booking in dashboard
12. Reviews and approves/rejects
    ↓
User receives confirmation email with trip details and fare
```

## System Components

### 1. Backend API (ClassyRideApi)

#### PricingService.cs
Located: `ClassyRideApi/Services/PricingService.cs`

**Key Methods:**
- `CalculateFare()`: Calculates trip fare based on:
  - Vehicle pricing configuration
  - Trip distance in kilometers
  - Trip duration in minutes
  - Whether trip is inter-state or intra-state

- `IsInterState()`: Determines trip type by comparing origin and destination states

**Pricing Logic:**
```
Total Fare = BasePrice + (Distance × PricePerKm) + (Duration × PricePerHour)
If Total Fare < MinimumCharge → Apply MinimumCharge
```

#### BookingController.cs
Located: `ClassyRideApi/Controllers/BookingController.cs`

**New Endpoints:**

**POST /api/booking/calculate-fare**
- **Purpose**: Calculate estimated fare before booking
- **Request**:
```json
{
  "originState": "Lagos",
  "destinationState": "Ogun",
  "vehicleType": "Sedan",
  "distanceInKm": 45.5,
  "durationInMinutes": 60
}
```
- **Response**:
```json
{
  "totalFare": 15750.00,
  "basePrice": 2500.00,
  "distanceFare": 12150.00,
  "timeFare": 1100.00,
  "minimumCharge": 2500.00,
  "fareType": "InterState",
  "distanceInKm": 45.5,
  "durationInMinutes": 60
}
```

**POST /api/booking**
- **Purpose**: Create booking with calculated fare
- **Request** (now includes state fields):
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "08012345678",
  "street": "123 Main Street",
  "pinCode": "100001",
  "city": "Lagos",
  "state": "Lagos",
  "country": "Nigeria",
  "destination": "Abeokuta",
  "destinationState": "Ogun",
  "destinationCity": "Abeokuta",
  "dateTime": "2026-02-15T10:00:00",
  "serviceType": "Sedan",
  "passengers": 2,
  "estimatedFare": 15750.00,
  "fareType": "InterState"
}
```

#### PricingController.cs
Located: `ClassyRideApi/Controllers/PricingController.cs`

**Existing Endpoints (Enhanced for State Fares):**
- `POST /api/pricing`: Create pricing with state-specific rates
- `PUT /api/pricing/{id}`: Update pricing configuration
- `GET /api/pricing`: Retrieve all active pricing configs

### 2. Database Models

#### Pricing Model
```csharp
public class Pricing
{
    // General pricing (fallback)
    public decimal BasePrice { get; set; }
    public decimal PricePerKm { get; set; }
    public decimal PricePerHour { get; set; }
    public decimal MinimumCharge { get; set; }
    
    // Intra-state pricing
    public decimal? IntraStateBasePrice { get; set; }
    public decimal? IntraStatePricePerKm { get; set; }
    public decimal? IntraStateMinimumCharge { get; set; }
    
    // Inter-state pricing
    public decimal? InterStateBasePrice { get; set; }
    public decimal? InterStatePricePerKm { get; set; }
    public decimal? InterStateMinimumCharge { get; set; }
}
```

#### Booking Model
```csharp
public class Booking
{
    // Origin address
    public string State { get; set; }      // Origin state
    public string City { get; set; }       // Origin city
    public string Street { get; set; }     // Origin street
    
    // Destination address
    public string Destination { get; set; }        // Destination address
    public string DestinationState { get; set; }   // Destination state
    public string DestinationCity { get; set; }    // Destination city
    
    // Pricing info
    public decimal? EstimatedFare { get; set; }    // Calculated fare
    public string? FareType { get; set; }          // "IntraState" or "InterState"
    
    // Other fields...
    public string ServiceType { get; set; }        // Vehicle type
    public int Passengers { get; set; }
    public DateTime DateTime { get; set; }
}
```

### 3. React Frontend (classyride_react)

#### API Service Update
Located: `classyride_react/src/services/api.js`

New method added:
```javascript
export const bookingAPI = {
  // ... existing methods
  calculateFare: (fareCalculationData) => apiRequest('/booking/calculate-fare', {
    method: 'POST',
    body: JSON.stringify(fareCalculationData),
  }),
};
```

#### BookingModal Component
Located: `classyride_react/src/components/BookingModal.jsx`

**Features:**
1. **State Selection Dropdowns**
   - Origin state selection
   - Destination state selection
   - All 37 Nigerian states available

2. **Trip Information**
   - Destination address input
   - Destination city input
   - Distance in kilometers input

3. **Fare Calculation**
   - Button to calculate fare
   - Real-time fare breakdown display
   - Shows base price, distance fare, time fare, total fare
   - Displays whether trip is inter-state or intra-state

4. **Booking Submission**
   - Only enabled after fare calculation
   - Submits booking with calculated fare
   - Passes `estimatedFare` and `fareType` to backend

### 4. Admin Dashboard (classyride-admin)

**Pricing Management Section:**
- Create new pricing tiers for vehicle types
- Set general pricing (fallback rates)
- Set intra-state specific pricing
- Set inter-state specific pricing
- Activate/deactivate pricing

**Example Configuration:**
```
Vehicle Type: Sedan
General Pricing:
  - Base Price: ₦1,500
  - Price/Km: ₦200
  - Price/Hour: ₦500
  - Minimum: ₦1,500

Intra-State Pricing (Lagos → Lagos):
  - Base Price: ₦1,000
  - Price/Km: ₦150
  - Minimum: ₦1,000

Inter-State Pricing (Lagos → Ogun):
  - Base Price: ₦2,500
  - Price/Km: ₦250
  - Minimum: ₦2,500
```

## Complete User Journey

### Step 1: Browse Vehicles
- User visits pricing/booking page
- Selects vehicle type (Sedan, SUV, etc.)

### Step 2: Enter Trip Details
- Opens BookingModal
- Fills personal information:
  - Name, email, phone
  - Origin address and state
  - Origin city

### Step 3: Specify Destination
- Enters destination address
- Selects destination state (from dropdown)
- Enters destination city
- Enters distance in kilometers

### Step 4: Calculate Fare
- Clicks "Calculate Fare" button
- System queries vehicle pricing from database
- Determines if inter-state or intra-state (Lagos = Lagos → intra-state, Lagos ≠ Ogun → inter-state)
- Applies appropriate pricing tier
- Displays:
  - Fare type
  - Base price
  - Distance fare calculation
  - Time fare calculation
  - Total fare
  - Minimum charge (if applied)

### Step 5: Confirm & Book
- Reviews calculated fare
- Clicks "Confirm Booking"
- Booking submitted with:
  - All trip details
  - Calculated fare
  - Fare type (IntraState/InterState)

### Step 6: Admin Review
- Admin sees booking in dashboard
- Reviews trip details and fare
- Approves or rejects booking

### Step 7: User Confirmation
- User receives email confirmation
- Includes trip details and confirmed fare

## Database Migration

A migration file exists to add state fare columns:
- File: `ClassyRideApi/Migrations/20260207_AddStateFares.cs`
- Adds 6 new columns to Pricings table:
  - IntraStateBasePrice
  - IntraStatePricePerKm
  - IntraStateMinimumCharge
  - InterStateBasePrice
  - InterStatePricePerKm
  - InterStateMinimumCharge

- Adds 3 new columns to Bookings table:
  - DestinationState
  - FareType
  - EstimatedFare (already exists, but confirmed)

**To apply migrations:**
```bash
cd ClassyRideApi
dotnet ef database update
```

## Environment Setup

### API Configuration
Ensure `Program.cs` has:
```csharp
builder.Services.AddScoped<PricingService>();
```
✅ Already configured

### CORS Setup
Ensure React app can call API:
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowReactApp", policy =>
    {
        policy.WithOrigins((Environment.GetEnvironmentVariable("ASPNETCORE_CORSORIGINS") ?? string.Empty).Split(","))
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```
✅ Already configured

### React Environment Variables
Ensure `.env` file has:
```
VITE_API_BASE_URL=http://localhost:5000/api
```

## Testing Checklist

- [ ] Create test pricing entries in admin dashboard:
  - [ ] Sedan with general pricing
  - [ ] Sedan with intra-state pricing (lower rates)
  - [ ] Sedan with inter-state pricing (higher rates)

- [ ] Test intra-state trip:
  - [ ] Origin: Lagos
  - [ ] Destination: Lagos
  - [ ] Distance: 15 km
  - [ ] Verify fare uses intra-state pricing
  - [ ] Verify FareType shows "IntraState"

- [ ] Test inter-state trip:
  - [ ] Origin: Lagos
  - [ ] Destination: Ogun
  - [ ] Distance: 45 km
  - [ ] Verify fare uses inter-state pricing
  - [ ] Verify FareType shows "InterState"

- [ ] Test booking flow:
  - [ ] Calculate fare before booking
  - [ ] Verify "Confirm Booking" button only enables after fare calculation
  - [ ] Submit booking with calculated fare
  - [ ] Verify booking appears in admin dashboard
  - [ ] Admin approves booking
  - [ ] User receives confirmation email

- [ ] Test fallback logic:
  - [ ] If intra-state pricing not set, should use general pricing
  - [ ] If inter-state pricing not set, should use general pricing
  - [ ] If general pricing not set, should show error

- [ ] Test error handling:
  - [ ] Missing states → error message
  - [ ] Invalid distance → error message
  - [ ] Unknown vehicle type → error message
  - [ ] No pricing config → 404 error

## API Response Examples

### Intra-State Trip (Lagos to Lagos)
**Request:**
```json
{
  "originState": "Lagos",
  "destinationState": "Lagos",
  "vehicleType": "Sedan",
  "distanceInKm": 15,
  "durationInMinutes": 30
}
```

**Response (with intra-state pricing):**
```json
{
  "totalFare": 3000.00,
  "basePrice": 1000.00,
  "distanceFare": 2250.00,
  "timeFare": -250.00,
  "minimumCharge": 1000.00,
  "fareType": "IntraState",
  "distanceInKm": 15,
  "durationInMinutes": 30
}
```

### Inter-State Trip (Lagos to Ogun)
**Request:**
```json
{
  "originState": "Lagos",
  "destinationState": "Ogun",
  "vehicleType": "Sedan",
  "distanceInKm": 45.5,
  "durationInMinutes": 60
}
```

**Response (with inter-state pricing):**
```json
{
  "totalFare": 15750.00,
  "basePrice": 2500.00,
  "distanceFare": 11375.00,
  "timeFare": 2500.00,
  "minimumCharge": 2500.00,
  "fareType": "InterState",
  "distanceInKm": 45.5,
  "durationInMinutes": 60
}
```

## Nigerian States Available
All 37 Nigerian states are supported in dropdowns:
Abia, Adamawa, Akwa Ibom, Anambra, Bauchi, Bayelsa, Borno, Cross River, Delta, Ebonyi, Edo, Ekiti, Enugu, FCT, Gombe, Imo, Jigawa, Kaduna, Kano, Katsina, Kebbi, Kogi, Kwara, Lagos, Nasarawa, Niger, Ogun, Ondo, Osun, Oyo, Plateau, Rivers, Sokoto, Taraba, Yobe, Zamfara

## Future Enhancements

1. **Distance Matrix Integration**
   - Integrate Google Maps or OpenRouteService API
   - Automatically calculate distance when addresses selected
   - Remove manual distance entry

2. **Dynamic Pricing**
   - Peak hour surcharges
   - Demand-based pricing
   - Surge pricing during high-demand periods

3. **Promotions**
   - Discount codes
   - First-ride discounts
   - Loyalty program integration

4. **Analytics**
   - Trip history and patterns
   - Popular routes
   - Peak booking times
   - Revenue analytics

5. **Advanced Booking**
   - Scheduled rides
   - Recurring bookings
   - Round-trip options
   - Multi-stop bookings

## Troubleshooting

### Fare Calculation Returns 404
- **Issue**: No pricing found for vehicle type
- **Solution**: Create pricing entry in admin dashboard for the selected vehicle type

### Fare Shows as 0 or Incorrect
- **Issue**: Pricing fields are null/not configured
- **Solution**: Check pricing configuration has values for BasePrice, PricePerKm, etc.

### State Dropdown Not Showing States
- **Issue**: NIGERIAN_STATES constant missing or empty
- **Solution**: Verify BookingModal.jsx has state array defined

### Booking Not Saving
- **Issue**: EstimatedFare not being passed
- **Solution**: Ensure fare calculation is completed before submission

## Support & Questions

For questions about:
- **API Integration**: Check BookingController.cs and PricingService.cs
- **React Components**: Check BookingModal.jsx and api.js
- **Admin Setup**: Check classyride-admin pricing management section
- **Database**: Check migrations and models
