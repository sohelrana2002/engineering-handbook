# JWT Authentication

JWT (JSON Web Token) is a compact, URL-safe token format used to securely share information between parties.

JWT authentication allows an application to verify a user's identity using signed tokens. It reduces the need to check the database for every authenticated API request.

This section explains JWT authentication, token handling, implementation, and security practices using access tokens and refresh tokens.

## Table of Contents

### 1. JWT Architecture

- [JWT Architecture](architecture.md)

### 2. JWT Implementation

- [JWT Implementation](implementation.md)

### 3. Project Implementation

- [JWT Project Implementation](project-implementation.md)

### 4. JWT Security

- [JWT Security](security.md)

## Token Configuration

| Token         | Expiration | Purpose                    |
| ------------- | ---------- | -------------------------- |
| Access Token  | 15 minutes | Authenticates API requests |
| Refresh Token | 15 days    | Gets a new access token    |

## Core Features

- Generate access and refresh tokens.
- Verify JWT signatures and expiration.
- Store tokens using secure cookies.
- Use HttpOnly, Secure, and SameSite cookie settings.
- Store hashed refresh tokens in the database.
- Rotate refresh tokens when they are used.
- Revoke refresh tokens during logout.
- Protect private API routes using authentication middleware.

## Core Concepts

### 1. Access Token

A short-lived token used to authenticate requests to protected API routes.

### 2. Refresh Token

A long-lived token used to get a new access token when the current access token expires.

### 3. Token Rotation

The process of issuing a new refresh token and replacing the old one when a refresh token is used.

### 4. Token Revocation

The process of making a refresh token or authentication session invalid before its expiration time.

## Core Principles

- Keep access tokens short-lived.
- Store refresh tokens securely.
- Never store raw refresh tokens in the database.
- Verify token signatures and expiration.
- Rotate refresh tokens securely.
- Revoke refresh tokens during logout.
- Protect authentication endpoints from abuse.
- Never expose token secrets in source code or public repositories.

## Authentication Flow

The JWT authentication process follows these steps:

1. The user submits login credentials.
2. The server verifies the credentials.
3. The server generates an access token and a refresh token.
4. The server sends the tokens using secure cookies.
5. The client uses the access token to access protected API routes.
6. When the access token expires, the client requests a new one using the refresh token.
7. The server verifies and rotates the refresh token.
8. During logout, the server revokes the refresh token and clears the cookies.

## Documentation Goals

This documentation aims to:

- Explain JWT authentication in a simple way.
- Understand access and refresh token responsibilities.
- Describe the complete authentication lifecycle.
- Provide practical implementation examples.
- Follow secure token storage and handling practices.
- Understand common JWT security risks.
- Maintain a reliable authentication system.

---

**Parent Documentation:** [Authentication](../README.md) | [Backend Engineering](../../README.md) | [Engineering Handbook](../../../README.md)
