---
sidebar_position: 6
---

# Webhooks & Callbacks

Integration handlers for external payment and trading updates.

## Fincra Webhook

`POST /fincra`

Receiver for Fincra payment notifications.

### Payload Structure

Beam expects a standard Fincra webhook signed with your secret key.

```json
{
  "event": "charge.success",
  "data": {
    "reference": "...",
    "amount": 1000,
    "status": "success",
    "customer": { ... }
  }
}
```

---

## Paystack Webhook

`POST /paystacks`

Receiver for Paystack transaction events.

### Payload Structure

Standard Paystack event payload.

```json
{
  "event": "charge.success",
  "data": {
    "reference": "...",
    "amount": 500000,
    "status": "success",
    "channel": "card"
  }
}
```
