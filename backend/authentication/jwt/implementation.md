# JWT Authentication Implementation

This document explains how to implement JWT authentication in a backend application.

It covers token generation, verification, cookie configuration, refresh token storage, token rotation, logout, and authentication middleware.

The system uses short-lived access tokens and long-lived refresh tokens to manage user authentication.

## Table of Contents

- [1. Token Configuration](#1-token-configuration)
- [2. Token Generation](#2-token-generation)
- [3. Token Verification](#3-token-verification)
- [4. Cookie Configuration](#4-cookie-configuration)
- [5. Refresh Token Storage](#5-refresh-token-storage)
- [6. Refresh Token Rotation](#6-refresh-token-rotation)
- [7. Logout and Token Revocation](#7-logout-and-token-revocation)
- [8. Authentication Middleware](#8-authentication-middleware)
- [9. Error Handling](#9-error-handling)
- [10. Implementation Checklist](#10-implementation-checklist)
- [References](#references)

---

## 1. Token Configuration

The authentication system uses two types of tokens.

| Property         | Access Token                       | Refresh Token       |
| ---------------- | ---------------------------------- | ------------------- |
| Lifetime         | 15 minutes                         | 15 days             |
| Purpose          | API authentication                 | Token renewal       |
| Storage          | Secure cookie                      | Secure cookie       |
| Database Storage | Not required for normal validation | Hashed token record |

### Access Token

A short-lived token used to authenticate requests to protected API endpoints.

### Refresh Token

A long-lived token used to obtain a new access token after the current access token expires.

## 2. Token Generation

JWTs are generated using a signing secret or private key.

A token typically contains the following claims:

| Claim | Description                |
| ----- | -------------------------- |
| `sub` | Subject or user identifier |
| `iat` | Issued-at timestamp        |
| `exp` | Expiration timestamp       |

### Access Token Generation

Example using TypeScript:

```ts
const accessToken = jwt.sign({ sub: user.id }, ACCESS_TOKEN_SECRET, {
  expiresIn: "15m",
});
```

### Refresh Token Generation

The refresh token is generated separately with its own expiration configuration.

**Note:** This is an illustrative example. The actual implementation may use a different payload structure or signing configuration.

## 3. Token Verification

Access tokens must be verified before allowing access to protected resources.

### Verification Requirements

- Verify the token signature.
- Check token expiration.
- Verify the expected signing algorithm.
- Check required claims.
- Reject invalid or expired tokens.

Only valid tokens should be accepted by protected API endpoints.

## 4. Cookie Configuration

Access and refresh tokens are delivered through cookies.

### Cookie Security Options

| Option     | Purpose                                                   |
| ---------- | --------------------------------------------------------- |
| `HttpOnly` | Prevents JavaScript from directly accessing the cookie    |
| `Secure`   | Restricts cookie transmission to secure HTTPS connections |
| `SameSite` | Controls when cookies are sent with cross-site requests   |

### Cookie Configuration Principles

- Use `HttpOnly` for authentication cookies.
- Enable `Secure` when using HTTPS.
- Choose an appropriate `SameSite` policy.
- Keep cookie settings consistent when setting and clearing cookies.

## 5. Refresh Token Storage

Refresh tokens are hashed before being stored in the database.

### Refresh Token Storage Flow

```text
Refresh Token
     |
     v
    Hash
     |
     v
Database Storage
```

### Validation Process

1. The server receives the refresh token.
2. The token is validated.
3. Its corresponding stored record is checked.
4. The refresh operation proceeds only when the token is accepted.

**Important:** Raw refresh tokens should never be stored in the database.

## 6. Refresh Token Rotation

Refresh token rotation is used to replace an existing refresh token with a new one whenever it is used.

### Rotation Process

1. The client sends its current refresh token.
2. The server validates the token and its database record.
3. A new access token is generated.
4. A new refresh token is generated.
5. The new refresh token is hashed and stored.
6. The previous refresh token is invalidated or replaced.
7. The new tokens are delivered through cookies.

This process prevents a previously rotated refresh token from continuing to work as an active token.

## 7. Logout and Token Revocation

Logout and token revocation are used to end an authentication session.

### Logout Process

1. Identify the refresh token or session.
2. Revoke the associated refresh token record.
3. Clear authentication cookies.
4. Prevent the revoked refresh token from being used again.

**Important:** Revocation must be performed on the server side. Clearing browser cookies alone is not enough to invalidate a refresh token stored on the server.

## 8. Authentication Middleware

Authentication middleware protects restricted API endpoints.

### Middleware Responsibilities

- Read the access token from the request.
- Verify the JWT.
- Check token expiration.
- Extract user identity.
- Attach authenticated user information to the request.
- Reject unauthenticated requests.

### Middleware Flow

1. A client sends a request to a protected endpoint.
2. The middleware reads the access token.
3. The JWT is verified.
4. If valid, user information is attached to the request.
5. The request continues to the next middleware or controller.
6. If invalid or missing, the request is rejected.

## 9. Error Handling

Authentication operations should handle common failure scenarios.

| Scenario              | Expected Behavior        |
| --------------------- | ------------------------ |
| Missing access token  | Reject protected request |
| Invalid access token  | Reject request           |
| Expired access token  | Require token refresh    |
| Missing refresh token | Reject refresh request   |
| Invalid refresh token | Reject refresh request   |
| Revoked refresh token | Reject refresh request   |
| Expired refresh token | Require login again      |

### Error Handling Principles

- Do not expose token contents in error responses.
- Never return secrets or signing keys.
- Avoid exposing sensitive implementation details.
- Use appropriate HTTP status codes.
- Return clear but safe error messages.

## 10. Implementation Checklist

The following checklist summarizes the main JWT authentication implementation tasks.

- [x] Access token generation
- [x] Refresh token generation
- [x] JWT verification
- [x] Cookie-based token storage
- [x] HttpOnly, Secure, and SameSite configuration
- [x] Hashed refresh token storage
- [x] Refresh token rotation
- [x] Logout
- [x] Token revocation

---

## References

- [JWT Overview](README.md)
- [JWT Authentication Architecture](architecture.md)
- [JWT Authentication Security](security.md)
- [JSON Web Token (JWT) — Official Introduction](https://jwt.io/introduction)

---

**Parent Documentation:** [JWT Authentication](README.md) | [Authentication](../README.md) | [Backend Engineering](../../README.md) | [Engineering Handbook](../../../README.md)
