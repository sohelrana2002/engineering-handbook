# JWT Authentication — Project Implementation

This document explains how JWT authentication is implemented in the project using Node.js, Express.js, TypeScript, Prisma, and PostgreSQL.

It covers token generation, verification, cookie management, refresh token hashing, token rotation, authentication middleware, logout, and session restoration.

## Technology Stack

- Node.js
- Express.js
- TypeScript
- JSON Web Token (`jsonwebtoken`)
- Prisma ORM
- PostgreSQL
- Node.js Crypto module

## Table of Contents

- [1. Token Configuration](#1-token-configuration)
- [2. Token Generation](#2-token-generation)
- [3. Token Verification](#3-token-verification)
- [4. Cookie Management](#4-cookie-management)
- [5. Refresh Token Hashing](#5-refresh-token-hashing)
- [6. Token Issuance](#6-token-issuance)
- [7. Authentication Features](#7-authentication-features)
  - [7.1 Registration](#71-registration)
  - [7.2 Login](#72-login)
  - [7.3 Access Token Authentication Middleware](#73-access-token-authentication-middleware)
  - [7.4 Refresh Token Rotation](#74-refresh-token-rotation)
  - [7.5 Logout and Token Revocation](#75-logout-and-token-revocation)
  - [7.6 Session Restoration](#76-session-restoration)
- [8. Database Storage](#8-database-storage)
- [9. Implementation Summary](#9-implementation-summary)
- [References](#references)

---

## 1. Token Configuration

The project uses two separate tokens with different expiration periods.

| Configuration            | Value                |
| ------------------------ | -------------------- |
| Access Token Expiration  | 15 minutes           |
| Refresh Token Expiration | 15 days              |
| Access Token Secret      | `JWT_ACCESS_SECRET`  |
| Refresh Token Secret     | `JWT_REFRESH_SECRET` |
| Refresh Token Hashing    | SHA-256              |

Expiration values are configurable through environment variables.

## 2. Token Generation

The project uses two separate functions in the JWT utility module to generate tokens.

### 2.1 Access Token

Function: `generateAccessToken(userId, email)`

**Responsibilities:**

- Generates a JWT using the access token secret.
- Includes user ID and email in the payload.
- Uses a default expiration of 15 minutes.

### 2.2 Refresh Token

Function: `generateRefreshToken(userId, email)`

**Responsibilities:**

- Generates a JWT using a separate refresh token secret.
- Includes user ID, email, and a unique `jti`.
- Uses a default expiration of 15 days.

The `jti` is generated using `crypto.randomUUID()` to ensure unique refresh token identifiers.

## 3. Token Verification

The project uses two separate functions to verify access and refresh tokens.

### Verification Functions

- `verifyAccessToekn()` — Verifies access tokens.
- `verifyRefreshToken()` — Verifies refresh tokens.

Both functions use `jwt.verify()` with their respective signing secrets.

### Verification Behavior

- Valid tokens return their decoded payload.
- Invalid tokens return `null`.
- Expired tokens return `null`.

## 4. Cookie Management

Both tokens are stored in separate HTTP cookies.

### 4.1 Cookie Security Options

| Option   | Development | Production |
| -------- | ----------- | ---------- |
| HttpOnly | Enabled     | Enabled    |
| Secure   | Disabled    | Enabled    |
| SameSite | Lax         | Lax        |

### 4.2 Access Token Cookie

| Property | Value         |
| -------- | ------------- |
| Name     | `accessToken` |
| Path     | `/`           |
| Max Age  | 15 minutes    |

### 4.3 Refresh Token Cookie

| Property | Value          |
| -------- | -------------- |
| Name     | `refreshToken` |
| Path     | `/api/auth`    |
| Max Age  | 15 days        |

The refresh token cookie is restricted to authentication routes. This reduces unnecessary cookie transmission with ordinary API requests.

## 5. Refresh Token Hashing

The project uses SHA-256 to hash refresh tokens before storing them in the database.

**Implemented Function:**

`hashRefreshToken(token)`

### Hashing Process

```text
Refresh Token
     |
     v
   SHA-256
     |
     v
  Token Hash
     |
     v
Database Storage
```

Only the hashed refresh token is stored, not the original token.

This allows the server to validate and revoke refresh tokens without keeping raw tokens in database records.

## 6. Token Issuance

The project uses a shared function named `issueTokens()` to handle token issuance.

### Responsibilities

1. Generates a new access token.
2. Generates a new refresh token.
3. Hashes the refresh token.
4. Stores the hash, user ID, and expiration date in the database.
5. Sets both tokens in their respective cookies.

This function is used during login and refresh operations.

## 7. Authentication Features

This section explains how the project's authentication features work.

### 7.1 Registration

The registration process creates a new user account.

**Steps:**

1. Checks whether the email already exists.
2. Hashes the user's password.
3. Creates the user record.
4. Returns the newly created user information.

Registration does not automatically issue authentication tokens.

### 7.2 Login

The login process verifies user credentials and creates an authenticated session.

**Steps:**

1. Finds the user using their email.
2. Compares the submitted password with the stored password hash.
3. Generates access and refresh tokens.
4. Stores the hashed refresh token in the database.
5. Sets both tokens in HTTP cookies.
6. Returns user information without exposing token values in the JSON response.

### 7.3 Access Token Authentication Middleware

The project uses a custom Express middleware named `auth` to protect authenticated routes.

**Middleware Responsibilities:**

1. Reads the access token from the `accessToken` cookie.
2. Rejects requests if the token is missing.
3. Verifies the token using `verifyAccessToekn()`.
4. Rejects requests if the token is invalid or expired.
5. Extracts the user's ID and email from the decoded token.
6. Attaches authenticated user information to `req.user`.
7. Calls `next()` to continue the request.

**Implementation:**

```ts
export interface AuthRequest extends Request {
  user?: {
    id: number;
    email: string;
  };
}

export const auth = (req: AuthRequest, res: Response, next: NextFunction) => {
  const token = req.cookies?.accessToken;

  if (!token) {
    return res.status(401).json({
      success: false,
      message: "Unauthorized no token provided",
    });
  }

  const decoded = verifyAccessToekn(token);

  if (!decoded) {
    return res.status(401).json({
      success: false,
      message: "Unauthorized invalid token",
    });
  }

  req.user = {
    id: decoded.id,
    email: decoded.email,
  };

  next();
};
```

**Usage:**

Apply the `auth` middleware to protected routes.

After successful authentication, route handlers can access the authenticated user's ID and email through `req.user`.

### 7.4 Refresh Token Rotation

The refresh endpoint implements refresh token rotation.

**Steps:**

1. Reads the refresh token from the cookie.
2. Verifies its signature and expiration.
3. Hashes the received token.
4. Finds its corresponding database record.
5. Checks whether the token exists, is not revoked, and has not expired.
6. Revokes the previous refresh token.
7. Issues a new access and refresh token pair.
8. Stores the new refresh token hash and updates the cookies.

### 7.5 Logout and Token Revocation

The logout endpoint ends the user's authentication session.

**Steps:**

1. Reads the refresh token from the cookie.
2. Hashes the token.
3. Revokes the matching active database record.
4. Clears both authentication cookies.
5. Returns a successful logout response.

### 7.6 Session Restoration

The `/me` endpoint allows the frontend to restore the authenticated user's information after a page reload.

**How It Works:**

1. The frontend requests the `/me` endpoint.
2. The authentication middleware identifies the user.
3. The server retrieves the latest user information from the database.
4. The server returns the user information to the frontend.

If the access token expires, the frontend can request a refresh and retry the original request.

## 8. Database Storage

The database stores refresh token information for validation and revocation.

### Refresh Token Record

| Field       | Purpose                          |
| ----------- | -------------------------------- |
| `tokenHash` | Stores the hashed refresh token  |
| `userId`    | Associates the token with a user |
| `expiresAt` | Stores the token expiration date |
| `revokedAt` | Tracks token revocation          |

The database is used to validate refresh tokens and maintain their revocation status.

## 9. Implementation Summary

The following features are implemented in the project:

- Access and refresh token generation.
- Separate signing secrets.
- JWT signature and expiration verification.
- Unique refresh token identifiers.
- HTTP-only cookie-based token storage.
- Environment-dependent Secure and SameSite settings.
- Separate cookie paths.
- SHA-256 refresh token hashing.
- Database-backed refresh token validation.
- Refresh token rotation.
- Logout and token revocation.
- Session restoration through the `/me` endpoint.

---

## References

- [JWT Overview](README.md)
- [JWT Authentication Architecture](architecture.md)
- [General JWT Implementation Guide](implementation.md)
- [JWT Authentication Security](security.md)
- [JSON Web Token (JWT) — Official Introduction](https://jwt.io/introduction)

---

**Parent Documentation:** [JWT Authentication](README.md) | [Authentication](../README.md) | [Backend Engineering](../../README.md) | [Engineering Handbook](../../../README.md)
