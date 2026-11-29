# JWT Authentication Architecture

JWT authentication uses two types of tokens: a short-lived access token and a long-lived refresh token.

The access token is used to authenticate API requests, while the refresh token allows users to get new access tokens without signing in again.

The system stores refresh tokens in secure cookies and keeps their hashed values in the database.

## Table of Contents

- [1. Authentication Architecture](#1-authentication-architecture)
- [2. Core Components](#2-core-components)
- [3. Authentication Lifecycle](#3-authentication-lifecycle)
  - [3.1 Login Flow](#31-login-flow)
  - [3.2 Access Token Flow](#32-access-token-flow)
  - [3.3 Refresh Token Flow](#33-refresh-token-flow)
  - [3.4 Logout Flow](#34-logout-flow)
- [4. Design Decisions](#4-design-decisions)
- [5. Important Considerations](#5-important-considerations)
- [References](#references)

---

## 1. Authentication Architecture

The authentication system follows a token-based architecture.

It uses separate responsibilities for handling authentication requests, validating users, generating tokens, protecting API routes, and managing refresh tokens.

### Architecture Diagram

```mermaid
flowchart TD
    A[Client] -->|Login Credentials| B[Authentication API]
    B --> C[Authentication Service]
    C --> D[Validate User Credentials]
    D --> E[Token Service]

    E --> F[Generate Access Token]
    E --> G[Generate Refresh Token]

    G --> H[Hash Refresh Token]
    H --> I[(Database)]

    F --> J[Set Secure Cookies]
    G --> J
    J --> A

    A -->|Protected API Request| K[Authentication Middleware]
    K --> L[Verify Access Token]
    L --> M[Protected Resource]

    A -->|Refresh Request| N[Refresh Endpoint]
    N --> O[Validate Refresh Token]
    O --> I
    O --> P[Rotate Refresh Token]
    P --> E

    A -->|Logout Request| Q[Logout Endpoint]
    Q --> R[Revoke Refresh Token]
    R --> I
```

### Architecture Overview

The system works through the following process:

1. The client sends login credentials to the authentication API.
2. The authentication service verifies the user's credentials.
3. The token service generates an access token and a refresh token.
4. The refresh token is hashed and stored in the database.
5. Both tokens are sent to the client using secure cookies.
6. The client uses the access token to access protected API routes.
7. When the access token expires, the client uses the refresh token to request new tokens.
8. During logout, the server revokes the refresh token and clears the authentication cookies.

## 2. Core Components

The authentication system contains several components. Each component has a specific responsibility.

### 2.1 Client

The client application communicates with authentication endpoints and sends authentication cookies with applicable requests.

**Responsibilities:**

- Submit login credentials.
- Maintain authentication state.
- Send authenticated API requests.
- Request token refresh when necessary.
- Initiate logout.

### 2.2 Authentication API

The Authentication API provides endpoints for authentication-related operations.

**Responsibilities:**

- Handle registration and login requests.
- Handle refresh token requests.
- Handle logout requests.
- Return appropriate responses.

### 2.3 Authentication Service

The Authentication Service manages the main authentication logic.

**Responsibilities:**

- Validate user credentials.
- Coordinate token generation.
- Manage refresh token operations.
- Coordinate logout and token revocation.

### 2.4 Token Service

The Token Service handles token-related operations.

**Responsibilities:**

- Generate access tokens.
- Generate refresh tokens.
- Verify token signatures and expiration.
- Support refresh token rotation.

### 2.5 Authentication Middleware

Authentication Middleware protects restricted API endpoints.

**Responsibilities:**

- Read the access token.
- Verify token validity.
- Extract authenticated user information.
- Allow or reject requests based on authentication status.

### 2.6 Database

The database stores user information and hashed refresh token records.

**Responsibilities:**

- Maintain refresh token records.
- Support token validation and rotation.
- Support token revocation.

## 3. Authentication Lifecycle

The authentication lifecycle describes how users sign in, access protected resources, refresh tokens, and sign out.

### 3.1 Login Flow

The login process creates an authenticated session for the user.

**Steps:**

1. The client submits user credentials.
2. The Authentication API receives the request.
3. The Authentication Service validates the credentials.
4. The Token Service generates an access token and a refresh token.
5. The refresh token is hashed and stored in the database.
6. Both tokens are delivered through securely configured cookies.
7. The client can now access protected resources.

### 3.2 Access Token Flow

The access token is used to authenticate requests to protected API endpoints.

**Steps:**

1. The client sends a request to a protected endpoint.
2. The Authentication Middleware reads the access token.
3. The middleware verifies its signature and expiration.
4. If the token is valid, the request proceeds.
5. Otherwise, the request is rejected.

### 3.3 Refresh Token Flow

The refresh token allows users to get new tokens without signing in again.

**Steps:**

1. The client sends a refresh request.
2. The server validates the refresh token.
3. The corresponding stored token record is checked.
4. A new access token and refresh token are generated.
5. The previous refresh token is replaced or invalidated through rotation.
6. The new tokens are delivered through cookies.

### 3.4 Logout Flow

The logout process ends the user's authentication session.

**Steps:**

1. The client sends a logout request.
2. The server identifies the refresh token or session.
3. The associated refresh token is revoked.
4. Authentication cookies are cleared.
5. The revoked refresh token can no longer be used to refresh the session.

## 4. Design Decisions

The following design decisions help make the authentication system more secure and manageable.

| Decision                     | Reason                                                   |
| ---------------------------- | -------------------------------------------------------- |
| Short-lived access token     | Limits the impact of access token exposure               |
| Longer-lived refresh token   | Reduces repeated login requirements                      |
| Cookie-based storage         | Supports browser-managed cookie security controls        |
| Hashed refresh token storage | Avoids storing raw refresh tokens in the database        |
| Token rotation               | Limits continued use of previously issued refresh tokens |
| Token revocation             | Allows sessions to be invalidated before expiration      |

## 5. Important Considerations

- Access token validation should not depend on refresh token availability.
- Refresh token validation must include database-backed checks.
- Token rotation should prevent reuse of invalidated tokens.
- Refresh operations should handle concurrent requests safely.
- Logout should revoke the relevant refresh token or session.

## References

- [JWT Overview](README.md)
- [JWT Implementation](implementation.md)
- [JWT Project Implementation](project-implementation.md)
- [JWT Security](security.md)
- [JSON Web Token (JWT) — Official Introduction](https://jwt.io/introduction)

---

**Parent Documentation:** [JWT Authentication](README.md) | [Authentication](../README.md) | [Backend Engineering](../../README.md) | [Engineering Handbook](../../../README.md)
