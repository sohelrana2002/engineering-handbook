# JWT Authentication

JWT (JSON Web Token) is a compact, URL-safe token format commonly used to securely transmit claims between parties.

JWT authentication allows an application to verify user identity using signed tokens without requiring server-side session lookup for every access-token validation.

## Overview

This documentation covers a JWT-based authentication system using:

- Short-lived access tokens
- Long-lived refresh tokens
- Secure cookie-based token storage
- Hashed refresh token storage in the database
- Refresh token rotation
- Token revocation and logout

## Token Configuration

| Token         | Expiration | Purpose                    |
| ------------- | ---------- | -------------------------- |
| Access Token  | 15 minutes | Authenticates API requests |
| Refresh Token | 15 days    | Obtains new access tokens  |

## Implemented Features

- Access and refresh token generation
- JWT signature verification
- Cookie-based token storage
- HttpOnly, Secure, and SameSite cookie configuration
- Hashed refresh token storage in the database
- Refresh token rotation
- Logout and token revocation

## Documentation

- [Architecture](architecture.md) — System components and authentication lifecycle.
- [Implementation](implementation.md) — Token handling, cookies, database operations, and API responsibilities.
- [Project Implementation](project-implementation.md) — Actual JWT authentication implementation, including token handling, cookie management, middleware, and session management.
- [Security](security.md) — Security considerations, threats, and recommended practices.

## Key Concepts

### Access Token

A short-lived token used to authenticate protected API requests.

### Refresh Token

A longer-lived token used to obtain a new access token after the previous access token expires.

### Token Rotation

The process of issuing a new refresh token when an existing refresh token is used, replacing the previous token.

### Token Revocation

The process of invalidating a refresh token or authentication session before its natural expiration.

## Security Principles

- Keep access tokens short-lived.
- Store refresh tokens securely.
- Never store raw refresh tokens in the database.
- Validate token signatures and expiration.
- Rotate refresh tokens securely.
- Revoke refresh tokens during logout.
- Protect authentication endpoints against abuse.

---

[Authentication Overview](../README.md) | [Backend Engineering](../../README.md) | [Main Documentation](../../../README.md)
