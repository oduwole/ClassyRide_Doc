# Nigerian Inter-State & Intra-State Fare Pricing System

## Overview
This implementation enables ClassyRide to handle pricing for Nigerian trips based on whether passengers are traveling within the same state (intra-state) or across different states (inter-state).

## System Architecture

### 1. **Pricing Model** (`Models/Pricing.cs`)
The Pricing model now supports three pricing tiers:

- **General Pricing** (fallback):
  - `BasePrice`: Base fare
  - `PricePerKm`: Cost per kilometer
  - `PricePerHour`: Cost per hour
  - `MinimumCharge`: Minimum fare

- **Intra-State Pricing** (within same state):
  - `IntraStateBasePrice`
  - `IntraStatePricePerKm`
  - `IntraStateMinimumCharge`

- **Inter-State Pricing** (between different states):
  - `InterStateBasePrice`
  - `InterStatePricePerKm`
  - `InterStateMinimumCharge`

### 2. **Booking Model** (`Models/Booking.cs`)
Enhanced to capture state information:
- `State`: Origin state
- `DestinationState`: Destination state
- `EstimatedFare`: Calculated fare amount
- `FareType`: "IntraState" or "InterState"

### 3. **Pricing Service** (`Services/PricingService.cs`)
Contains fare calculation logic:

#### Key Methods:
- `CalculateFare()`: Calculates trip fare based on distance, duration, and trip type
- `IsInterState()`: Determines if trip is inter-state or intra-state

#### Fare Calculation Formula:
```
Total Fare = BasePrice + (Distance × PricePerKm) + (Duration × PricePerHour)
Apply Minimum Charge if Total < MinimumCharge
```

### 4. **Booking Controller** (`Controllers/BookingController.cs`)
Updated with new endpoints:

#### New Endpoints:

**1. Calculate Fare** `POST /api/booking/calculate-fare`
- **Purpose**: Get estimated fare before booking
- **Request Body**:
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

**2. Create Booking** `POST /api/booking`
- **Request Body**:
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

## Usage Flow

### Step 1: Client Application (classyride_react) Flow
```
1. User selects origin address (gets State from address)
2. User selects destination address (gets State from address)
3. User selects vehicle type
4. User enters trip distance (from map or manual entry)
5. Call /api/booking/calculate-fare endpoint
6. Display estimated fare to user
7. User confirms and submits booking with calculated fare
```

### Step 2: Admin Setup (classyride-admin)
```
1. Admin logs into ClassyRide Admin Portal
2. Navigate to Pricing section
3. Create/Update pricing for each vehicle type:
   - Set general pricing (fallback)
   - Set intra-state pricing (if different)
   - Set inter-state pricing (if different)
4. Activate pricing
5. System uses these for fare calculations
```

### Step 3: Backend Processing
```
1. Booking request arrives at /api/booking endpoint
2. Booking is created with provided fare and fare type
3. Admin reviews booking in dashboard
4. Admin approves/rejects booking
5. Email confirmation sent to user
```

## Example Pricing Configuration

### Sedan Vehicle Type (Intra-State - Lagos to Lagos)
```
BasePrice: ₦1,500
PricePerKm: ₦200
PricePerHour: ₦500
MinimumCharge: ₦1,500

IntraStateBasePrice: ₦1,000
IntraStatePricePerKm: ₦150
IntraStateMinimumCharge: ₦1,000
```

### Sedan Vehicle Type (Inter-State - Lagos to Ogun)
```
InterStateBasePrice: ₦2,500
InterStatePricePerKm: ₦250
InterStateMinimumCharge: ₦2,500
```

## State Detection Logic

The system automatically determines fare type based on states:
```csharp
if (OriginState == DestinationState)
    → Intra-State Pricing (if configured)
else
    → Inter-State Pricing (if configured)
```

## Database Changes

### Pricing Table Columns Added:
- `IntraStateBasePrice` (decimal?)
- `IntraStatePricePerKm` (decimal?)
- `IntraStateMinimumCharge` (decimal?)
- `InterStateBasePrice` (decimal?)
- `InterStatePricePerKm` (decimal?)
- `InterStateMinimumCharge` (decimal?)

### Booking Table Columns Added:
- `DestinationState` (string)
- `FareType` (string)
- `EstimatedFare` (decimal?)

**Note**: Ensure database migrations are run to apply these changes.

## Dependency Injection

The `PricingService` has been registered in `Program.cs`:
```csharp
builder.Services.AddScoped<PricingService>();
```

## Error Handling

- Invalid states → 400 Bad Request
- Missing pricing → 404 Not Found
- Invalid distance → 400 Bad Request
- Calculation errors → 500 Internal Server Error

## Integration with React Frontend

### Example API Call:
```javascript
// Calculate fare before booking
const calculateFare = async (originState, destinationState, vehicleType, distance) => {
  const response = await fetch('/api/booking/calculate-fare', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      originState,
      destinationState,
      vehicleType,
      distanceInKm: distance,
      durationInMinutes: 60 // estimated
    })
  });
  return response.json();
};

// Create booking with estimated fare
const createBooking = async (bookingData) => {
  const response = await fetch('/api/booking', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(bookingData)
  });
  return response.json();
};
```

## Testing Checklist

- [ ] Create pricing entries for test vehicle types
- [ ] Set both intra-state and inter-state pricing
- [ ] Test fare calculation for intra-state trip
- [ ] Test fare calculation for inter-state trip
- [ ] Test minimum charge application
- [ ] Test booking creation with calculated fare
- [ ] Verify email confirmation includes fare info
- [ ] Check database tables have correct columns

## Nigerian States Reference

Common states to configure pricing for:
- Lagos, Ogun, Osun, Oyo (Southwest)
- Abia, Ebonyi, Enugu, Imo, Anambra (Southeast)
- Borno, Yobe, Adamawa, Taraba (Northeast)
- Bauchi, Gombe, Plateau, Kaduna, Katsina, Kano, Kebbi, Sokoto, Zamfara, Jigawa, Niger (North/Northwest)
- Kwara, Kogi (North-Central)
- Edo, Delta, Rivers, Bayelsa, Cross River, Akwa Ibom (South-South)
- FCT (Federal Capital Territory)

## Future Enhancements

1. Distance matrix integration (Google Maps API, OpenRouteService)
2. Peak hour surcharges
3. Discount codes and promotions
4. Dynamic pricing based on demand
5. Surge pricing during high-demand periods
6. Multi-passenger discounts
7. Loyalty program integration
8. Trip history and analytics
