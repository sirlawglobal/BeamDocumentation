---
sidebar_position: 4
---

# Market Data

Real-time information about trading sessions and securities.

## List Trading Sessions

`GET /markets/sessions`

Retrieves all active and upcoming market sessions.

### Response (200 OK)

```json
{
  "status": true,
  "data": [
    {
      "id": "uuid",
      "name": "Morning Session",
      "startTime": "08:00:00",
      "endTime": "12:00:00",
      "status": "OPEN"
    }
  ]
}
```

---

## List Securities

`GET /markets/securities`

Retrieves a list of all tradable instruments.

### Response (200 OK)

```json
{
  "status": true,
  "message": "Security list fetched successfully",
  "data": [
    {
      "id": "uuid",
      "symbol": "NGX:MTN",
      "name": "MTN Nigeria",
      "lastPrice": 200.5,
      "bid": 200.1,
      "ask": 200.9
    }
  ]
}
```

---

## Get Security Details

`GET /markets/securities/:securityID`

Retrieves detailed info for a specific instrument.

### Response (200 OK)

```json
{
  "status": true,
  "data": {
    "id": "uuid",
    "symbol": "NGX:MTN",
    "currency": "NGN",
    "description": "MTN Group Limited..."
  }
}
```
