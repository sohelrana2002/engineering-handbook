# JWT Authentication — Project Implementation

## Overview

This document describes the actual JWT authentication implementation in the project, including token generation, verification, cookie management, refresh token rotation, and logout.

**Technology Stack:**

- Node.js
- Express.js
- TypeScript
- JSON Web Token (`jsonwebtoken`)
- Prisma ORM
- PostgreSQL
- Node.js Crypto module

## 1. Token Configuration

The project uses separate access and refresh tokens with different expiration periods.

| Configuration            | Value                |
| ------------------------ | -------------------- |
| Access Token Expiration  | 15 minutes           |
| Refresh Token Expiration | 15 days              |
| Access Token Secret      | `JWT_ACCESS_SECRET`  |
| Refresh Token Secret     | `JWT_REFRESH_SECRET` |
| Refresh Token Hashing    | SHA-256              |

Expiration values are configurable through environment variables.

## 2. Token Generation

Two separate functions are implemented in the JWT utility module.

### Access Token

`generateAccessToken(userId, email)`

- Generates a JWT using the access token secret.
- Includes user ID and email in the payload.
- Uses a default expiration of 15 minutes.

### Refresh Token

`generateRefreshToken(userId, email)`

- Generates a JWT using a separate refresh token secret.
- Includes user ID, email, and a unique `jti`.
- Uses a default expiration of 15 days.

The `jti` is generated using `crypto.randomUUID()` to ensure unique refresh token identifiers.

## 3. Token Verification

Two separate verification functions are implemented:

- `verifyAccessToekn()` — Verifies access tokens.
- `verifyRefreshToken()` — Verifies refresh tokens.

Both functions use `jwt.verify()` with their respective signing secrets.

Invalid or expired tokens return `null`.

## 4. Cookie Management

Both tokens are stored in separate HTTP cookies.

### Cookie Security Options

| Option   | Development | Production |
| -------- | ----------- | ---------- |
| HttpOnly | Enabled     | Enabled    |
| Secure   | Disabled    | Enabled    |
| SameSite | Lax         | Lax        |

### Access Token Cookie

| Property | Value         |
| -------- | ------------- |
| Name     | `accessToken` |
| Path     | `/`           |
| Max Age  | 15 minutes    |

### Refresh Token Cookie

| Property | Value          |
| -------- | -------------- |
| Name     | `refreshToken` |
| Path     | `/api/auth`    |
| Max Age  | 15 days        |

The refresh token cookie is restricted to authentication routes, reducing unnecessary transmission with ordinary API requests.

## 5. Refresh Token Hashing

The project uses SHA-256 to hash refresh tokens before storing them in the database.

Implemented function:

`hashRefreshToken(token)`

Only the hashed refresh token is stored, rather than its original value.

This allows the server to validate and revoke refresh tokens without keeping raw tokens in database records.

## 6. Token Issuance

The shared `issueTokens()` function handles token issuance.

It performs the following operations:

1. Generates a new access token.
2. Generates a new refresh token.
3. Hashes the refresh token.
4. Stores the hash, user ID, and expiration date in the database.
5. Sets both tokens in their respective cookies.

This function is used during login and refresh operations.

## 7. Authentication Features

### Registration

The registration process:

1. Checks whether the email already exists.
2. Hashes the user's password.
3. Creates the user record.
4. Returns the newly created user information.

Registration does not automatically issue authentication tokens.

### Login

The login process:

1. Finds the user using their email.
2. Compares the submitted password with the stored password hash.
3. Generates access and refresh tokens.
4. Stores the hashed refresh token in the database.
5. Sets both tokens in HTTP cookies.
6. Returns user information without exposing token values in the JSON response.

### Access Token Authentication Middleware

The project uses a custom Express middleware named `auth` to protect authenticated routes.

The middleware performs the following operations:

1. Reads the access token from the `accessToken` cookie.
2. Rejects requests if the token is missing.
3. Verifies the token using `verifyAccessToekn()`.
4. Rejects requests if the token is invalid or expired.
5. Extracts the user's ID and email from the decoded token.
6. Attaches the authenticated user information to `req.user`.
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

Apply the `auth` middleware to protected routes. After successful authentication, route handlers can access the authenticated user's ID and email through `req.user`.

### Refresh Token Rotation

The refresh endpoint implements refresh token rotation.

The process:

1. Reads the refresh token from the cookie.
2. Verifies its signature and expiration.
3. Hashes the received token.
4. Finds its corresponding database record.
5. Checks whether the token exists, is not revoked, and has not expired.
6. Revokes the previous refresh token.
7. Issues a new access and refresh token pair.
8. Stores the new refresh token hash and updates the cookies.

### Logout and Token Revocation

The logout endpoint:

1. Reads the refresh token from the cookie.
2. Hashes the token.
3. Revokes the matching active database record.
4. Clears both authentication cookies.
5. Returns a successful logout response.

### Session Restoration

The `/me` endpoint allows the frontend to restore the authenticated user's information after a page reload.

It uses the authentication middleware to identify the user and retrieves the latest user information from the database.

If the access token expires, the frontend can request a refresh and retry the original request.

## 8. Database Storage

The refresh token database record contains:

| Field       | Purpose                          |
| ----------- | -------------------------------- |
| `tokenHash` | Stores the hashed refresh token  |
| `userId`    | Associates the token with a user |
| `expiresAt` | Stores the token expiration date |
| `revokedAt` | Tracks token revocation          |

The database is used to validate refresh tokens and maintain their revocation status.

## 9. Implementation Summary

The following features are implemented in the project:

- Access and refresh token generation
- Separate signing secrets
- JWT signature and expiration verification
- Unique refresh token identifiers
- HTTP-only cookie-based token storage
- Environment-dependent Secure and SameSite settings
- Separate cookie paths
- SHA-256 refresh token hashing
- Database-backed refresh token validation
- Refresh token rotation
- Logout and token revocation
- Session restoration through the `/me` endpoint

---

[JWT Overview](README.md) | [Architecture](architecture.md) | [General Implementation Guide](implementation.md) | [Security](security.md)
