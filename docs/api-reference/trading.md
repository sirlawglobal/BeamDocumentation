---
sidebar_position: 3
---

# Trading Operations

Execution and lifecycle management of market orders.

## Place Buy Order

`POST /orders/buy`

Submits a buy request for a security.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `customerId` | string | External customer ID. |
| `securityID` | string | Instrument ID/Symbol. |
| `quantity` | number | Amount to buy. |
| `price` | number | Target price (for LIMIT orders). |
| `type` | string | `MARKET` or `LIMIT`. |
| `timeInForce` | string | `GTC`, `DAY`, `IOC`. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Order processing",
  "nextStep": "payment",
  "data": {
    "grossTotal": 1050,
    "buffer": 50,
    "netTotal": 1000,
    "reference": "transaction-uuid"
  }
}
```

---

## Place Sell Order

`POST /orders/sell`

Submits a sell request for a held security.

### Request Body (Same as Buy)

| Field | Type | Description |
| :--- | :--- | :--- |
| `customerId` | string | External customer ID. |
| `securityID` | string | Instrument ID/Symbol. |
| `quantity` | number | Amount to sell. |
| `price` | number | Target price. |
| `type` | string | `MARKET` or `LIMIT`. |
| `timeInForce` | string | `GTC`, `DAY`, `IOC`. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Order processing"
}
```

---

## Cancel Order

`PUT /orders/:id/cancel`

Requests cancellation of a pending or partially filled order.

### Response (200 OK)

```json
{
  "status": true,
  "message": "Order cancelation requested"
}
```

---

## List Orders

`GET /orders`

Retrieves paginated orders for the broker.

### Query Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `customerId` | string | Filter by customer. |
| `status` | string | Filter by status (e.g., `ACTIVE`). |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Orders fetched successfully",
  "data": [
    {
      "id": "uuid",
      "quantity": 10,
      "price": 100,
      "status": "NEW",
      "side": "Buy"
    }
  ]
}
```
