# API Testing Examples - Nigerian State Pricing

## Using cURL or Postman

### 1. Calculate Fare - Intra-State Trip (Lagos to Lagos)

```bash
curl -X POST http://localhost:5000/api/booking/calculate-fare \
  -H "Content-Type: application/json" \
  -d '{
    "originState": "Lagos",
    "destinationState": "Lagos",
    "vehicleType": "Sedan",
    "distanceInKm": 15,
    "durationInMinutes": 30
  }'
```

**Expected Response (with Intra-State Pricing):**
```json
{
  "totalFare": 3000.00,
  "basePrice": 1000.00,
  "distanceFare": 2250.00,
  "timeFare": 250.00,
  "minimumCharge": 1000.00,
  "fareType": "IntraState",
  "distanceInKm": 15.0,
  "durationInMinutes": 30
}
```

---

### 2. Calculate Fare - Inter-State Trip (Lagos to Ogun)

```bash
curl -X POST http://localhost:5000/api/booking/calculate-fare \
  -H "Content-Type: application/json" \
  -d '{
    "originState": "Lagos",
    "destinationState": "Ogun",
    "vehicleType": "Sedan",
    "distanceInKm": 45.5,
    "durationInMinutes": 60
  }'
```

**Expected Response (with Inter-State Pricing):**
```json
{
  "totalFare": 15750.00,
  "basePrice": 2500.00,
  "distanceFare": 11375.00,
  "timeFare": 1875.00,
  "minimumCharge": 2500.00,
  "fareType": "InterState",
  "distanceInKm": 45.5,
  "durationInMinutes": 60
}
```

---

### 3. Calculate Fare - Different Inter-State Route (Lagos to Kaduna)

```bash
curl -X POST http://localhost:5000/api/booking/calculate-fare \
  -H "Content-Type: application/json" \
  -d '{
    "originState": "Lagos",
    "destinationState": "Kaduna",
    "vehicleType": "Sedan",
    "distanceInKm": 120,
    "durationInMinutes": 180
  }'
```

**Expected Response:**
```json
{
  "totalFare": 33000.00,
  "basePrice": 2500.00,
  "distanceFare": 30000.00,
  "timeFare": 9375.00,
  "minimumCharge": 2500.00,
  "fareType": "InterState",
  "distanceInKm": 120.0,
  "durationInMinutes": 180
}
```

---

### 4. Create Booking - Intra-State

```bash
curl -X POST http://localhost:5000/api/booking \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Chioma",
    "lastName": "Okafor",
    "email": "chioma@example.com",
    "phone": "08012345678",
    "street": "Plot 2A, Lekki Phase 1",
    "city": "Lagos",
    "state": "Lagos",
    "pinCode": "100001",
    "country": "Nigeria",
    "destination": "Surulere, Lagos Island",
    "destinationState": "Lagos",
    "destinationCity": "Surulere",
    "dateTime": "2026-02-20T14:30:00",
    "serviceType": "Sedan",
    "passengers": 2,
    "estimatedFare": 3000.00,
    "fareType": "IntraState"
  }'
```

**Expected Response:**
```json
{
  "message": "Booking created successfully",
  "bookingId": 1
}
```

---

### 5. Create Booking - Inter-State

```bash
curl -X POST http://localhost:5000/api/booking \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Ahmed",
    "lastName": "Ibrahim",
    "email": "ahmed@example.com",
    "phone": "08098765432",
    "street": "123 Allen Avenue",
    "city": "Lagos",
    "state": "Lagos",
    "pinCode": "100001",
    "country": "Nigeria",
    "destination": "Abeokuta City Center",
    "destinationState": "Ogun",
    "destinationCity": "Abeokuta",
    "dateTime": "2026-02-22T09:00:00",
    "serviceType": "Sedan",
    "passengers": 3,
    "estimatedFare": 15750.00,
    "fareType": "InterState"
  }'
```

**Expected Response:**
```json
{
  "message": "Booking created successfully",
  "bookingId": 2
}
```

---

### 6. Create Pricing - Sedan Intra-State

```bash
curl -X POST http://localhost:5000/api/pricing \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sedan Standard",
    "title": "Standard Sedan",
    "description": "Comfortable standard sedan for daily commute",
    "vehicleType": "Sedan",
    "basePrice": 1500,
    "pricePerHour": 500,
    "pricePerKm": 200,
    "minimumCharge": 1500,
    "intraStateBasePrice": 1000,
    "intraStatePricePerKm": 150,
    "intraStateMinimumCharge": 1000,
    "interStateBasePrice": 2500,
    "interStatePricePerKm": 250,
    "interStateMinimumCharge": 2500,
    "isActive": true
  }'
```

**Expected Response:**
```json
{
  "message": "Pricing created successfully",
  "pricing": {
    "id": 1,
    "name": "Sedan Standard",
    "title": "Standard Sedan",
    "description": "Comfortable standard sedan for daily commute",
    "vehicleType": "Sedan",
    "basePrice": 1500.00,
    "pricePerHour": 500.00,
    "pricePerKm": 200.00,
    "minimumCharge": 1500.00,
    "intraStateBasePrice": 1000.00,
    "intraStatePricePerKm": 150.00,
    "intraStateMinimumCharge": 1000.00,
    "interStateBasePrice": 2500.00,
    "interStatePricePerKm": 250.00,
    "interStateMinimumCharge": 2500.00,
    "isActive": true,
    "vehicleId": null,
    "vehicle": null,
    "createdAt": "2026-02-08T10:30:00",
    "updatedAt": "2026-02-08T10:30:00"
  }
}
```

---

### 7. Create Pricing - SUV Inter-State (Higher Rates)

```bash
curl -X POST http://localhost:5000/api/pricing \
  -H "Content-Type: application/json" \
  -d '{
    "name": "SUV Premium",
    "title": "Premium SUV",
    "description": "Spacious premium SUV for groups",
    "vehicleType": "SUV",
    "basePrice": 3000,
    "pricePerHour": 800,
    "pricePerKm": 350,
    "minimumCharge": 3000,
    "intraStateBasePrice": 2500,
    "intraStatePricePerKm": 300,
    "intraStateMinimumCharge": 2500,
    "interStateBasePrice": 4000,
    "interStatePricePerKm": 400,
    "interStateMinimumCharge": 4000,
    "isActive": true
  }'
```

---

### 8. Get All Pricings

```bash
curl -X GET http://localhost:5000/api/pricing
```

**Expected Response:**
```json
[
  {
    "id": 1,
    "name": "Sedan Standard",
    "title": "Standard Sedan",
    "vehicleType": "Sedan",
    "basePrice": 1500.00,
    "intraStateBasePrice": 1000.00,
    "interStateBasePrice": 2500.00,
    "isActive": true,
    ...
  },
  {
    "id": 2,
    "name": "SUV Premium",
    "title": "Premium SUV",
    "vehicleType": "SUV",
    "basePrice": 3000.00,
    "intraStateBasePrice": 2500.00,
    "interStateBasePrice": 4000.00,
    "isActive": true,
    ...
  }
]
```

---

### 9. Get Active Pricings Only

```bash
curl -X GET "http://localhost:5000/api/pricing?isActive=true"
```

---

### 10. Get Pricing by ID

```bash
curl -X GET http://localhost:5000/api/pricing/1
```

---

### 11. Update Pricing

```bash
curl -X PUT http://localhost:5000/api/pricing/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sedan Updated",
    "intraStateBasePrice": 950,
    "intraStatePricePerKm": 140,
    "interStateBasePrice": 2800,
    "interStatePricePerKm": 280
  }'
```

---

### 12. Get Booking by ID

```bash
curl -X GET http://localhost:5000/api/booking/1
```

**Expected Response:**
```json
{
  "id": 1,
  "firstName": "Chioma",
  "lastName": "Okafor",
  "email": "chioma@example.com",
  "phone": "08012345678",
  "street": "Plot 2A, Lekki Phase 1",
  "city": "Lagos",
  "state": "Lagos",
  "country": "Nigeria",
  "destination": "Surulere, Lagos Island",
  "destinationState": "Lagos",
  "destinationCity": "Surulere",
  "dateTime": "2026-02-20T14:30:00",
  "serviceType": "Sedan",
  "passengers": 2,
  "status": "Pending",
  "estimatedFare": 3000.00,
  "fareType": "IntraState",
  "rejectionReason": null,
  "createdAt": "2026-02-08T10:35:00"
}
```

---

### 13. Update Booking Status

```bash
curl -X PUT http://localhost:5000/api/booking/1/status \
  -H "Content-Type: application/json" \
  -d '{
    "status": "Approved"
  }'
```

---

### 14. Decline Booking

```bash
curl -X POST http://localhost:5000/api/booking/1/decline \
  -H "Content-Type: application/json" \
  -d '{
    "reason": "Driver not available for this route"
  }'
```

---

## JavaScript/Fetch API Examples

### Calculate Fare (React)

```javascript
const calculateFare = async () => {
  try {
    const response = await fetch('/api/booking/calculate-fare', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        originState: 'Lagos',
        destinationState: 'Ogun',
        vehicleType: 'Sedan',
        distanceInKm: 45.5,
        durationInMinutes: 60
      })
    });

    if (!response.ok) throw new Error('Fare calculation failed');
    
    const fare = await response.json();
    console.log('Calculated Fare:', fare);
    return fare;
  } catch (error) {
    console.error('Error:', error);
  }
};
```

### Create Booking (React)

```javascript
const createBooking = async (bookingData) => {
  try {
    const response = await fetch('/api/booking', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(bookingData)
    });

    if (!response.ok) throw new Error('Booking failed');
    
    const result = await response.json();
    console.log('Booking created:', result);
    return result;
  } catch (error) {
    console.error('Error:', error);
  }
};
```

---

## Test Scenarios

### Scenario 1: Short Intra-State Trip
```
Origin: Victoria Island, Lagos (state: Lagos)
Destination: Yaba, Lagos (state: Lagos)
Distance: 8 km
Duration: 20 minutes
Vehicle: Sedan
Expected Fare Type: IntraState
Expected Fare: ~₦2,200 (1000 + 1200)
```

### Scenario 2: Long Inter-State Trip
```
Origin: Lagos Island, Lagos (state: Lagos)
Destination: Ibadan, Oyo (state: Oyo)
Distance: 120 km
Duration: 180 minutes
Vehicle: Sedan
Expected Fare Type: InterState
Expected Fare: ~₦32,500 (2500 + 30000)
```

### Scenario 3: Minimum Charge Applied
```
Origin: Ikoyi, Lagos (state: Lagos)
Destination: Allen Avenue, Lagos (state: Lagos)
Distance: 2 km
Duration: 10 minutes
Vehicle: Sedan
Expected Fare Type: IntraState
Expected Fare: ₦1,000 (minimum charge applied)
```

### Scenario 4: Multi-hour Inter-State Trip
```
Origin: Abuja, FCT (state: FCT)
Destination: Kaduna, Kaduna (state: Kaduna)
Distance: 200 km
Duration: 300 minutes (5 hours)
Vehicle: SUV
Expected Fare Type: InterState
Expected Fare: ~₦85,000+ (base + distance + time surcharge)
```

---

## State Codes & Names Reference

For API calls, use the full state name (not abbreviations):

```
Lagos (SW)          Ogun (SW)           Osun (SW)
Oyo (SW)            Abia (SE)           Anambra (SE)
Ebonyi (SE)         Enugu (SE)          Imo (SE)
Edo (South)         Delta (South)       Bayelsa (South)
Rivers (South)      Cross River (South) Akwa Ibom (South)
Kano (N)            Katsina (N)         Kano (N)
Kaduna (NC)         Niger (NC)          Plateau (NC)
Kwara (NC)          Kogi (NC)           Borno (NE)
Yobe (NE)           Adamawa (NE)        Taraba (NE)
Bauchi (N)          Gombe (NE)          Jigawa (N)
Kebbi (NW)          Sokoto (NW)         Zamfara (NW)
Nasarawa (NC)       Ekiti (SW)          FCT (NC)
```

All 37 states are available in the React dropdown in alphabetical order.

---

## Response Status Codes

| Code | Meaning | Example |
|------|---------|---------|
| 200 | Success | Fare calculated, booking created |
| 201 | Created | New pricing entry created |
| 400 | Bad Request | Missing states, invalid distance |
| 404 | Not Found | No pricing for vehicle type, booking not found |
| 500 | Server Error | Calculation error, database error |

---

## Notes

1. **Distance Calculation**: Currently manual entry. Consider integrating Google Maps API for automatic calculation.

2. **Duration**: Default is 60 minutes. Adjust based on actual estimated travel time for more accurate pricing.

3. **Currency**: All prices in Nigerian Naira (₦)

4. **State Matching**: Case-insensitive but must match exactly (e.g., "Lagos", not "LAGOS" or "lagos")

5. **Minimum Charge**: Always applied if calculated fare is below minimum

6. **Pricing Fallback**: If state-specific pricing not set, uses general pricing fields
