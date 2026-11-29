# JWT Authentication Architecture

## Overview

The authentication system uses a hybrid token-based approach combining short-lived access tokens with longer-lived refresh tokens.

Access tokens are used to authenticate API requests, while refresh tokens allow users to obtain new access tokens without signing in again.

Refresh tokens are stored in secure cookies and their hashed values are maintained in the database.

## Architecture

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

## Core Components

### 1. Client

The client application communicates with authentication endpoints and sends authentication cookies with applicable requests.

Responsibilities:

- Submit login credentials.
- Maintain authentication state.
- Send authenticated API requests.
- Request token refresh when necessary.
- Initiate logout.

### 2. Authentication API

Provides endpoints for authentication-related operations.

Responsibilities:

- Handle registration and login requests.
- Handle refresh token requests.
- Handle logout requests.
- Return appropriate responses.

### 3. Authentication Service

Handles authentication-related business logic.

Responsibilities:

- Validate user credentials.
- Coordinate token generation.
- Manage refresh token operations.
- Coordinate logout and revocation.

### 4. Token Service

Responsible for token-related operations.

Responsibilities:

- Generate access tokens.
- Generate refresh tokens.
- Verify token signatures and expiration.
- Support refresh token rotation.

### 5. Authentication Middleware

Protects restricted API endpoints.

Responsibilities:

- Read the access token.
- Verify token validity.
- Extract authenticated user information.
- Allow or reject requests based on authentication status.

### 6. Database

Stores user information and hashed refresh token records.

Responsibilities:

- Maintain refresh token records.
- Support token validation and rotation.
- Support token revocation.

## Authentication Lifecycle

### Login Flow

1. The client submits user credentials.
2. The authentication API receives the request.
3. The authentication service validates the credentials.
4. The token service generates an access token and refresh token.
5. The refresh token is hashed and stored in the database.
6. Both tokens are delivered through securely configured cookies.
7. The client can now access protected resources.

### Access Token Flow

1. The client sends a request to a protected endpoint.
2. The authentication middleware reads the access token.
3. The middleware verifies its signature and expiration.
4. If valid, the request proceeds.
5. Otherwise, the request is rejected.

### Refresh Token Flow

1. The client sends a refresh request.
2. The server validates the refresh token.
3. The corresponding stored token record is checked.
4. A new access token and refresh token are generated.
5. The previous refresh token is replaced or invalidated through rotation.
6. The new tokens are delivered through cookies.

### Logout Flow

1. The client sends a logout request.
2. The server identifies the refresh token or session.
3. The associated refresh token is revoked.
4. Authentication cookies are cleared.
5. The revoked refresh token can no longer be used to refresh the session.

## Design Decisions

| Decision                     | Reason                                                   |
| ---------------------------- | -------------------------------------------------------- |
| Short-lived access token     | Limits the impact of access token exposure               |
| Longer-lived refresh token   | Reduces repeated login requirements                      |
| Cookie-based storage         | Supports browser-managed cookie security controls        |
| Hashed refresh token storage | Avoids storing raw refresh tokens in the database        |
| Token rotation               | Limits continued use of previously issued refresh tokens |
| Token revocation             | Allows sessions to be invalidated before expiration      |

## Important Considerations

- Access token validation should not depend on refresh token availability.
- Refresh token validation must include database-backed checks.
- Token rotation should prevent reuse of invalidated tokens.
- Refresh operations should handle concurrent requests safely.
- Logout should revoke the relevant refresh token or session.

---

[JWT Overview](README.md) | [Authentication Overview](../README.md) | [Main Documentation](../../../README.md)
