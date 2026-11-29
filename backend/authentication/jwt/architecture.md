# JWT Authentication Architecture

## 1. Overview

This document describes the architecture of a JWT-based authentication system using short-lived access tokens and long-lived refresh tokens.

The architecture separates request authentication from session renewal to improve security, maintainability, and session management.

### Architecture Configuration

| Component                 | Configuration                                   |
| ------------------------- | ----------------------------------------------- |
| Authentication mechanism  | JWT                                             |
| Access token expiration   | 15 minutes                                      |
| Refresh token expiration  | 15 days                                         |
| Token transport           | HTTP-only cookies                               |
| Refresh token persistence | Hashed in database                              |
| Access token validation   | JWT signature and claims                        |
| Refresh token validation  | JWT verification and database hash verification |

## 2. Architecture Components

The authentication system consists of the following components.

### 2.1 Client Application

The client application communicates with the backend API and sends authentication cookies with eligible requests.

Responsibilities:

- Initiate registration and login requests.
- Send cookies with authenticated requests.
- Handle unauthorized responses.
- Request access token renewal.
- Initiate logout requests.

### 2.2 Authentication Controller

Handles authentication-related HTTP requests.

Responsibilities:

- Register new users.
- Authenticate user credentials.
- Issue access and refresh tokens.
- Set authentication cookies.
- Handle token refresh.
- Handle logout.

### 2.3 JWT Service

Responsible for generating and validating JWTs.

Responsibilities:

- Generate access tokens.
- Generate refresh tokens.
- Verify token signatures.
- Validate token expiration and claims.
- Enforce token type separation.

### 2.4 Authentication Middleware

Protects private API endpoints by validating access tokens.

Responsibilities:

- Extract the access token from the configured cookie.
- Verify the JWT signature.
- Validate token expiration.
- Validate required claims and token type.
- Attach authenticated user information to the request.
- Reject invalid or expired tokens.

The access token should not be accepted as a refresh token.

### 2.5 Refresh Token Database

Stores hashed refresh token records to support persistent session management.

Responsibilities:

- Store refresh token hashes.
- Associate tokens with users and sessions.
- Validate refresh token records during renewal.
- Support token revocation.
- Maintain session expiration information.

The original refresh token should not be stored in plain text.

### 2.6 Cookie Management

Authentication tokens are transported through HTTP-only cookies.

Recommended cookie security attributes:

| Attribute  | Purpose                                                |
| ---------- | ------------------------------------------------------ |
| `httpOnly` | Prevents JavaScript from directly accessing the cookie |
| `secure`   | Sends cookies only over HTTPS                          |
| `sameSite` | Controls cross-site cookie transmission                |
| `path`     | Restricts the cookie's applicable request paths        |
| `maxAge`   | Defines cookie lifetime                                |

Cookie configuration must be consistent with the application's frontend and backend deployment origins.

## 3. High-Level Architecture

```mermaid
flowchart TB
    Client["Client Application"]
    API["Backend API"]
    Auth["Authentication Controller"]
    JWT["JWT Service"]
    Middleware["Authentication Middleware"]
    DB[("Application Database")]
    Protected["Protected Resources"]

    Client -->|"Login / Register"| API
    API --> Auth

    Auth -->|"Verify credentials"| DB
    Auth -->|"Generate tokens"| JWT
    JWT -->|"Access + Refresh Tokens"| Auth
    Auth -->|"Set HTTP-only cookies"| Client

    Client -->|"Authenticated Request + Cookies"| API
    API --> Middleware

    Middleware -->|"Verify Access Token"| JWT
    Middleware -->|"Valid identity"| Protected
    Middleware -->|"Unauthorized"| Client

    Auth <-->|"Verify / Store hashed refresh token"| DB
```

**Note:** The diagram represents logical responsibilities. Authentication controller, JWT service, and middleware may be implemented as separate modules within the same backend application.

## 4. Token Architecture

The system uses two types of JWTs with different responsibilities.

### 4.1 Access Token

An access token is a short-lived JWT used to authenticate requests to protected API endpoints.

Configuration:

- Lifetime: 15 minutes.
- Purpose: Access protected resources.
- Validation: Signature, expiration, issuer, audience, and token type as configured.
- Storage: HTTP-only cookie.

The backend validates the access token on every protected request without requiring a database lookup for ordinary JWT verification.

### 4.2 Refresh Token

A refresh token is a long-lived JWT used to obtain a new access token after the existing access token expires.

Configuration:

- Lifetime: 15 days.
- Purpose: Renew authentication without requiring the user to log in again.
- Validation: JWT signature, expiration, claims, and corresponding database record.
- Storage: HTTP-only cookie.
- Persistence: Hashed token stored in the database.

The refresh token should only be accepted by the designated refresh endpoint.

## 5. Authentication Lifecycle

The authentication lifecycle consists of five major stages.

### Stage 1: User Login

1. The client submits login credentials.
2. The backend validates the credentials.
3. The JWT service generates an access token and refresh token.
4. The backend hashes the refresh token.
5. The hashed refresh token is stored in the database.
6. Both tokens are sent to the client through HTTP-only cookies.

### Stage 2: Accessing Protected Resources

1. The client sends an API request with authentication cookies.
2. Authentication middleware extracts the access token.
3. The JWT service verifies the token.
4. The middleware validates the token claims and expiration.
5. If valid, the request continues to the protected resource.
6. If invalid or expired, the backend rejects the request.

### Stage 3: Access Token Expiration

When the access token expires:

1. The protected API request is rejected.
2. The client initiates a refresh request.
3. The browser sends the refresh token cookie.
4. The backend validates the refresh token.

### Stage 4: Token Renewal

1. Verify the refresh token signature and expiration.
2. Validate the token's claims and intended purpose.
3. Hash the presented refresh token.
4. Find and verify the corresponding database record.
5. Issue a new access token.
6. If refresh token rotation is implemented, issue a replacement refresh token and update its database record.
7. Set the renewed token cookies.

### Stage 5: Logout

1. The client sends a logout request.
2. The backend identifies the refresh token session.
3. The corresponding refresh token record is revoked or deleted.
4. Authentication cookies are cleared.
5. Subsequent refresh attempts using that session are rejected.

**Important:** Clearing cookies alone does not revoke a refresh token that has already been copied. Server-side revocation is necessary.

## 6. Authentication Flow Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Backend API
    participant J as JWT Service
    participant D as Database

    C->>A: POST /login
    A->>D: Verify user credentials
    D-->>A: User verified

    A->>J: Generate access and refresh tokens
    J-->>A: Signed JWTs

    A->>J: Hash refresh token
    J-->>A: Token hash

    A->>D: Store refresh token hash
    D-->>A: Session stored

    A-->>C: Set HTTP-only cookies

    C->>A: Request protected resource
    A->>J: Verify access token
    J-->>A: Token valid
    A-->>C: Protected resource response

    Note over C,A: Access token expires

    C->>A: POST /refresh
    A->>J: Verify refresh token
    J-->>A: Token valid

    A->>D: Verify refresh token hash
    D-->>A: Session valid

    A->>J: Generate new access token
    J-->>A: New access token
    A-->>C: Set renewed access cookie
```

The sequence above shows the basic renewal flow. Refresh token rotation is an additional step when enabled.

## 7. Security Boundaries

The architecture must protect the following boundaries:

| Security Boundary     | Required Protection                   |
| --------------------- | ------------------------------------- |
| Client to API         | HTTPS                                 |
| Browser cookie access | HTTP-only                             |
| Token authenticity    | Strong JWT signing algorithm          |
| Token persistence     | Hash refresh tokens                   |
| Protected endpoints   | Access token verification             |
| Refresh endpoint      | Refresh token and database validation |
| Session termination   | Server-side revocation                |
| Cross-site requests   | Appropriate CSRF protection           |

### Additional Security Considerations

- Use different secrets or signing keys for access and refresh tokens.
- Validate `iss`, `aud`, `exp`, and token type where applicable.
- Never accept arbitrary JWT signing algorithms.
- Do not include passwords or sensitive personal information in JWT payloads.
- Apply rate limiting to login and refresh endpoints.
- Consider refresh token rotation and reuse detection.
- Handle concurrent refresh requests safely.
- Avoid exposing tokens in logs or error responses.

## 8. Architecture Design Decisions

| Decision                          | Reason                                                   |
| --------------------------------- | -------------------------------------------------------- |
| Short-lived access token          | Limits the impact of access token exposure               |
| Long-lived refresh token          | Reduces repeated login requirements                      |
| HTTP-only cookies                 | Prevents direct JavaScript access to tokens              |
| Hashed refresh token storage      | Reduces exposure if the database is compromised          |
| Stateless access token validation | Avoids database lookups for ordinary access verification |
| Database-backed refresh sessions  | Enables persistent session management and revocation     |

## 9. Production Architecture Considerations

Before deploying the architecture to production, verify the following:

- Access and refresh tokens use separate signing secrets or keys.
- Token expiration is validated on the backend.
- Cookies use appropriate `HttpOnly`, `Secure`, and `SameSite` settings.
- Cookie clearing uses matching cookie attributes.
- Refresh token records have appropriate expiration and revocation handling.
- Refresh token rotation is implemented if required.
- Concurrent refresh requests cannot accidentally create inconsistent sessions.
- CSRF protection is implemented for cookie-authenticated state-changing requests.
- Login and refresh endpoints have appropriate rate limits.
- Authentication errors do not expose sensitive implementation details.
- Secrets are stored in secure environment configuration.

## 10. Related Documentation

- [JWT Overview](README.md)
- [Token Management](token-management.md)
- [Authentication Flow](authentication-flow.md)
- [Token Storage](token-storage.md)
- [Security Considerations](security.md)
- [Production Checklist](production-checklist.md)

---

**Parent Documentation:** [Authentication](../README.md)

**Backend Documentation:** [Backend Engineering](../../README.md)

**Main Documentation:** [Engineering Handbook](../../../README.md)

## References

- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
