---
sidebar_position: 9
---

# Portfolios

Track customer asset holdings and investment performance.

## Portfolio Overview

### Get All Portfolios
`GET /portfolios`

Retrieve a paginated list of all customer portfolios belonging to the broker.

#### Query Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `page` | number | Page number (default: 1). |
| `limit` | number | Items per page (default: 20). |
| `customerId` | string | (Optional) Filter by a specific customer UUID. |

#### Response (200 OK)
```json
{
  "status": true,
  "data": [
    {
      "id": "uuid",
      "customerId": "uuid",
      "totalValue": "500000.00",
      "holdings": [
        {
          "securityId": "MTN",
          "quantity": 100,
          "averagePrice": "250.00",
          "currentPrice": "265.00",
          "value": "26500.00"
        }
      ]
    }
  ]
}
```

---

## Portfolio Details

### Get Portfolio By ID
`GET /portfolios/:id`

Retrieve detailed holdings and performance metrics for a specific portfolio.

#### Response (200 OK)
```json
{
  "status": true,
  "data": {
    "id": "uuid",
    "customerId": "uuid",
    "holdings": [...]
  }
}
```
