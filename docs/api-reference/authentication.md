---
sidebar_position: 1
---

# Identity & Access (Auth)

Management of user accounts, sessions, and security.

## Signup

`POST /customers/auth/signup`

Registers a new customer.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `firstName` | string | Customer's first name. |
| `lastName` | string | Customer's last name. |
| `email` | string | Unique email address. |
| `phoneNumber` | string | Unique phone number. |
| `password` | string | Minimum 8 characters, must be strong. |
| `gender` | string | (Optional) `MALE` or `FEMALE`. |
| `dateOfBirth` | string | (Optional) ISO date string. |
| `nationality` | string | (Optional) ISO country code. |

### Response (201 Created)

```json
{
  "status": true,
  "message": "Signup successful. Please check your email for verification.",
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "phoneNumber": "+234...",
    "isEmailVerified": false
  }
}
```

---

## Login

`POST /customers/auth/login`

Authenticates a customer and returns a session ID.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `identifier` | string | Email or Phone number. |
| `password` | string | Account password. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Login successful",
  "data": {
    "customer": {
      "id": "uuid",
      "email": "user@example.com",
      "phoneNumber": "+234...",
      "isActive": true
    },
    "session": {
      "id": "session-uuid"
    }
  }
}
```

---

## Verify Email

`POST /customers/auth/verify-email`

Verifies a customer's email using the OTP sent during signup.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `email` | string | Customer's email. |
| `otp` | string | 6-digit OTP code. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Email verified successfully"
}
```

### Resend Verification Email
`POST /customers/auth/resend-verification`

Resends the email verification OTP to the customer.

#### Request Body
| Field | Type | Description |
| :--- | :--- | :--- |
| `email` | string | Customer's email. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Verification email sent successfully"
}
```

---

## Password Management

### Forgot Password
`POST /customers/auth/forgot-password`

Initiates the password reset flow.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `email` | string | Registered email address. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Password reset instructions sent to your email"
}
```

### Verify Reset OTP
`POST /customers/auth/verify-reset-otp`

Verifies the password reset OTP before allowing the password change.

#### Request Body
| Field | Type | Description |
| :--- | :--- | :--- |
| `email` | string | Registered email address. |
| `otp` | string | 6-digit reset OTP. |

---

## Reset Password

`POST /customers/auth/reset-password`

Updates the password using the reset OTP.

### Request Body

| Field | Type | Description |
| :--- | :--- | :--- |
| `email` | string | Registered email address. |
| `otp` | string | Reset OTP code. |
| `newPassword` | string | New strong password. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Password reset successfully"
}
```

---

## Logout

`POST /customers/auth/logout`

Terminates the current session. Requires `x-session-id` header.

### Headers

| Header | Type | Description |
| :--- | :--- | :--- |
| `x-session-id` | string | Active session token. |

### Response (200 OK)

```json
{
  "status": true,
  "message": "Logged out successfully"
}
```
