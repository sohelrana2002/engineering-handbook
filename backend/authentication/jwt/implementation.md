# JWT Authentication Implementation

## Overview

This document describes the practical implementation of JWT authentication, including token generation, verification, cookie handling, refresh token storage, rotation, and revocation.

## Token Configuration

The authentication system uses two types of tokens.

| Property         | Access Token                       | Refresh Token       |
| ---------------- | ---------------------------------- | ------------------- |
| Lifetime         | 15 minutes                         | 15 days             |
| Purpose          | API authentication                 | Token renewal       |
| Storage          | Secure cookie                      | Secure cookie       |
| Database storage | Not required for normal validation | Hashed token record |

## 1. Token Generation

JWTs are generated using a signing secret or private key.

A token typically contains claims such as:

- `sub`: Subject or user identifier.
- `iat`: Issued-at timestamp.
- `exp`: Expiration timestamp.

Example:

```ts
const accessToken = jwt.sign({ sub: user.id }, ACCESS_TOKEN_SECRET, {
  expiresIn: "15m",
});
```

The refresh token is generated separately with its own expiration configuration.

**Note:** This is an illustrative example. Actual implementation may use a different payload structure or signing configuration.

## 2. Token Verification

Access tokens are verified before allowing access to protected resources.

Verification should check:

- Token signature
- Token expiration
- Expected signing algorithm
- Required claims

Invalid or expired tokens must not be accepted.

## 3. Cookie Configuration

Access and refresh tokens are delivered through cookies.

The implemented cookie security settings include:

- `HttpOnly`: Prevents JavaScript from directly accessing the cookie.
- `Secure`: Restricts cookie transmission to secure HTTPS connections.
- `SameSite`: Controls when cookies are sent with cross-site requests.

Cookie configuration should be consistent when setting and clearing cookies.

## 4. Refresh Token Storage

Refresh tokens are hashed before being stored in the database.

```text
Refresh Token
     |
     v
   Hash
     |
     v
Database Storage
```

During refresh token validation:

1. The server receives the refresh token.
2. The token is validated.
3. Its corresponding stored record is checked.
4. The refresh operation proceeds only when the token is accepted.

Raw refresh tokens should never be stored in the database.

## 5. Refresh Token Rotation

Refresh token rotation is implemented.

The process works as follows:

1. The client sends its current refresh token.
2. The server validates the token and its database record.
3. A new access token is generated.
4. A new refresh token is generated.
5. The new refresh token is hashed and stored.
6. The previous refresh token is invalidated or replaced.
7. The new tokens are delivered through cookies.

This ensures that a previously rotated refresh token cannot continue to be used as an active token.

## 6. Logout and Token Revocation

Logout and token revocation are implemented.

The logout process includes:

1. Identifying the refresh token or session.
2. Revoking the associated refresh token record.
3. Clearing authentication cookies.
4. Preventing the revoked refresh token from being used again.

Revocation should be performed on the server side. Clearing browser cookies alone is not sufficient to invalidate a refresh token stored on the server.

## 7. Authentication Middleware

Authentication middleware protects restricted endpoints.

Typical responsibilities:

- Read the access token from the request.
- Verify the JWT.
- Check token expiration.
- Extract user identity.
- Attach authenticated user information to the request.
- Reject unauthenticated requests.

## 8. Error Handling

Authentication operations should handle common failure scenarios:

| Scenario              | Expected behavior        |
| --------------------- | ------------------------ |
| Missing access token  | Reject protected request |
| Invalid access token  | Reject request           |
| Expired access token  | Require token refresh    |
| Missing refresh token | Reject refresh request   |
| Invalid refresh token | Reject refresh request   |
| Revoked refresh token | Reject refresh request   |
| Expired refresh token | Require login again      |

Error responses should avoid exposing secrets, token contents, or sensitive implementation details.

## Implementation Checklist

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

[JWT Overview](README.md) | [Architecture](architecture.md) | [Security](security.md)
