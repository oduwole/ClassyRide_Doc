# Nigerian Inter-State & Intra-State Pricing - Quick Reference

## What's Been Implemented

### ✅ Backend (ClassyRideApi)

1. **PricingService.cs** - Fare calculation service
   - `CalculateFare()`: Computes trip fare based on distance, duration, and trip type
   - `IsInterState()`: Determines if trip crosses state boundaries

2. **BookingController.cs** - Enhanced with pricing integration
   - `POST /api/booking/calculate-fare`: Calculate estimated fare before booking
   - `POST /api/booking`: Create booking with calculated fare
   - Updated DTOs with state fields

3. **PricingController.cs** - Admin pricing management (already implemented)
   - Create/update pricing for each vehicle type
   - Support for general, intra-state, and inter-state pricing tiers

4. **Pricing Model** - Database model with state-specific rates
   - IntraStateBasePrice, IntraStatePricePerKm, IntraStateMinimumCharge
   - InterStateBasePrice, InterStatePricePerKm, InterStateMinimumCharge
   - Falls back to general pricing if specific rates not set

5. **Booking Model** - Enhanced to track trip type
   - State field for origin
   - DestinationState for destination
   - EstimatedFare for calculated price
   - FareType to indicate "IntraState" or "InterState"

6. **Database Migration** - 20260207_AddStateFares.cs
   - Adds state fare columns to Pricings table
   - Adds state/fare fields to Bookings table

7. **Program.cs** - Dependency injection
   - PricingService registered as scoped service

### ✅ Frontend (classyride_react)

1. **API Service (api.js)** - New method
   - `bookingAPI.calculateFare()`: Call fare calculation endpoint

2. **BookingModal Component** - Enhanced with complete pricing flow
   - **Origin Details:**
     - Origin state dropdown (all 37 Nigerian states)
     - City input
     - Street address input
   
   - **Destination Details:**
     - Destination address input
     - Destination state dropdown (all 37 Nigerian states)
     - Destination city input
     - Distance in kilometers input
   
   - **Fare Calculation:**
     - "Calculate Fare" button
     - Real-time fare breakdown display
     - Shows fare type (IntraState/InterState)
     - Shows base price, distance fare, time fare, total fare
   
   - **Booking Submission:**
     - Only enabled after fare is calculated
     - Submits booking with all trip details + calculated fare

### ✅ Supporting Infrastructure

1. **Pricing Management** (classyride-admin)
   - Existing system can create pricing entries with state-specific rates
   - Set different rates for intra-state and inter-state trips

2. **Email Notifications** (existing EmailService)
   - Confirmation emails include trip details and fare information

## How It Works

### User Journey
```
1. User fills in personal details
2. User enters origin city and selects origin state
3. User enters destination address and selects destination state  
4. User enters distance in kilometers
5. User clicks "Calculate Fare"
   → System checks if states are same (intra-state) or different (inter-state)
   → System fetches pricing configuration for vehicle type
   → System applies appropriate pricing tier
   → System displays detailed fare breakdown
6. User reviews fare and clicks "Confirm Booking"
7. Booking created with:
   - All trip details
   - Calculated fare
   - Fare type (IntraState/InterState)
8. Admin reviews in dashboard
9. User receives confirmation email with fare details
```

## Key Files Modified/Created

### Backend
- ✅ `ClassyRideApi/Services/PricingService.cs` - Fare calculation logic
- ✅ `ClassyRideApi/Controllers/BookingController.cs` - New endpoints + DTOs
- ✅ `ClassyRideApi/Models/Pricing.cs` - State-specific pricing fields
- ✅ `ClassyRideApi/Models/Booking.cs` - State + fare fields
- ✅ `ClassyRideApi/Migrations/20260207_AddStateFares.cs` - Database changes
- ✅ `ClassyRideApi/Program.cs` - Service registration

### Frontend
- ✅ `classyride_react/src/services/api.js` - Fare calculation API method
- ✅ `classyride_react/src/components/BookingModal.jsx` - Complete pricing UI

### Documentation
- ✅ `INTEGRATION_GUIDE.md` - Comprehensive integration guide
- ✅ `PRICING_IMPLEMENTATION_GUIDE.md` - Detailed implementation guide

## Testing Guide

### 1. Setup Test Pricing (Admin)
Go to classyride-admin pricing section:
```
Vehicle: Sedan
General Pricing:
  - Base: ₦1,500
  - Per Km: ₦200
  - Per Hour: ₦500
  - Min: ₦1,500

Intra-State (Lower):
  - Base: ₦1,000
  - Per Km: ₦150
  - Min: ₦1,000

Inter-State (Higher):
  - Base: ₦2,500
  - Per Km: ₦250
  - Min: ₦2,500
```

### 2. Test Intra-State Trip (React)
- Origin: Lagos → State: Lagos
- Destination: Surulere → State: Lagos
- Distance: 15 km
- Expected: Uses intra-state pricing (lower rates)
- Fare: ~₦3,250

### 3. Test Inter-State Trip (React)
- Origin: Lagos → State: Lagos
- Destination: Abeokuta → State: Ogun
- Distance: 45 km
- Expected: Uses inter-state pricing (higher rates)
- Fare: ~₦14,750

### 4. Verify Booking Created
- Check admin dashboard for new booking
- Verify EstimatedFare is populated
- Verify FareType shows correct value
- Approve booking and check confirmation email

## API Endpoints Summary

### Fare Calculation
```
POST /api/booking/calculate-fare

Request:
{
  "originState": "Lagos",
  "destinationState": "Ogun",
  "vehicleType": "Sedan",
  "distanceInKm": 45.5,
  "durationInMinutes": 60
}

Response:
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

### Create Booking
```
POST /api/booking

Request:
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "08012345678",
  "street": "123 Main St",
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

## Pricing Tier Logic

```
IF origin.state == destination.state:
    USE intra-state pricing (if configured)
    ELSE USE general pricing
    FARE_TYPE = "IntraState"
ELSE:
    USE inter-state pricing (if configured)
    ELSE USE general pricing
    FARE_TYPE = "InterState"
```

## Database Schema Changes

### Pricings Table (New Columns)
- IntraStateBasePrice (decimal(18,2), nullable)
- IntraStatePricePerKm (decimal(18,2), nullable)
- IntraStateMinimumCharge (decimal(18,2), nullable)
- InterStateBasePrice (decimal(18,2), nullable)
- InterStatePricePerKm (decimal(18,2), nullable)
- InterStateMinimumCharge (decimal(18,2), nullable)

### Bookings Table (Enhanced)
- DestinationState (string)
- FareType (string) - "IntraState" or "InterState"
- EstimatedFare (decimal(18,2), nullable)

## Error Handling

| Error | Cause | Solution |
|-------|-------|----------|
| 400 Bad Request | Missing states or invalid distance | Fill in all required fields |
| 404 Not Found | No pricing for vehicle type | Create pricing in admin dashboard |
| 400 Bad Request | Origin = Destination but user marked as inter-state | System auto-detects based on states |
| 500 Server Error | Calculation error | Check pricing values are valid numbers |

## Next Steps / Future Enhancements

1. **Distance Auto-Calculation**
   - Integrate Google Maps API
   - Calculate distance from addresses automatically
   - Remove manual distance entry

2. **Advanced Features**
   - Scheduled rides
   - Recurring bookings
   - Peak hour surcharges
   - Loyalty program discounts
   - Promo codes

3. **Analytics**
   - Trip history
   - Most popular routes
   - Revenue reports
   - Peak booking times

4. **Multi-Stop Trips**
   - Support multiple destinations
   - Calculate cumulative fares
   - Support way-points

## Quick Troubleshooting

**Q: Fare showing as 0?**
A: Check pricing has BasePrice set and PricePerKm > 0

**Q: Can't calculate fare?**
A: Ensure origin state, destination state, and distance are all filled in

**Q: Getting 404 when calculating?**
A: Create pricing entry in admin dashboard for the vehicle type

**Q: Booking won't submit?**
A: Must calculate fare first before "Confirm Booking" button enables

**Q: Wrong fare type showing?**
A: System auto-determines based on state comparison - check if states are correct

## Support Files

- `INTEGRATION_GUIDE.md` - Complete technical guide
- `PRICING_IMPLEMENTATION_GUIDE.md` - Implementation details
- `BookingController.cs` - All booking endpoints
- `PricingService.cs` - Fare calculation logic
- `BookingModal.jsx` - React UI component
