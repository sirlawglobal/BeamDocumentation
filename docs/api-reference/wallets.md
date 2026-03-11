---
sidebar_position: 2
---

# Wealth & Wallets

Management of customer funds, balances, and history.

## Get Wallet

`GET /customers/:customerId/wallet`

Retrieves balance and status for a specific customer.

### Response (200 OK)

```json
{
  "status": true,
  "message": "Customer wallet fetched successfully",
  "data": {
    "id": "uuid",
    "balance": 100000,
    "isPnd": false,
    "customer": { ... },
    "broker": { ... }
  }
}
```

---

## Fund Wallet (Initiate)

`POST /customers/:customerId/wallet/fund`

Initiates a funding request. Sends an OTP to the authorized admin/customer.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `amount` | number | Amount in kobo (e.g., 100000 for ₦1,000). |
| `paymentMethod` | string | e.g., `TRANSFER`, `CARD`. |
| `transactionDate` | string | ISO date string. |
| `sessionId` | string | External session/reference ID. |
| `idempotencyKey` | string | Unique UUID for this request. |
| `receiptUrl` | string | (Optional) URL to payment proof. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Funding initialized successfully",
  "data": {
    "transactionId": "uuid",
    "idempotencyKey": "uuid",
    "amount": 100000,
    "expiresIn": 300
  }
}
```

---

## Withdraw Funds

`POST /customers/:customerId/wallet/withdrawal`

Initiates a withdrawal to a bank account.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `amount` | number | Amount in kobo. |
| `accountNumber` | string | Recipient bank account number. |
| `bankCode` | string | Recipient bank code. |
| `accountName` | string | Recipient account name. |
| `narration` | string | Withdrawal description. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Withdrawal initiated successfully",
  "data": {
    "transactionId": "uuid",
    "newBalance": 900000
  }
}
```

---

## Transactions

### Get Transaction History
`GET /customers/:customerId/wallet/transactions`

Retrieves paginated history.

### Query Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `page` | number | Default 1. |
| `limit` | number | Default 20. |
| `type` | string | `CREDIT` or `DEBIT`. |
| `status` | string | `PENDING`, `APPROVED`, etc. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Transactions fetched successfully",
  "data": [
    {
      "id": "uuid",
      "amount": 5000,
      "type": "CREDIT",
      "status": "APPROVED",
      "txDate": "..."
    }
  ]
}
```
