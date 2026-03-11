---
sidebar_position: 10
---

# Real-time Notifications

Beam provides real-time updates via WebSockets for various system events, such as trade executions and wallet updates.

## WebSocket Connection

### Connection Details
- **Port**: `6999`
- **Namespace**: `/notifications`
- **Protocol**: `Socket.io`

### Authentication
Include the `x-session-id` in the handshake headers to authenticate the connection.

---

## Events

### Progress Report
`Event: progress.report`

Emitted when there is a status update on an ongoing process (e.g., a batch trade execution or account verification).

#### Payload Example
```json
{
  "processId": "uuid",
  "status": "IN_PROGRESS",
  "percentage": 45,
  "message": "Processing trade orders for batch 123"
}
```
