# JWT Token Management

## 1. Overview

Token management defines how authentication tokens are generated, validated, renewed, expired, and revoked throughout a user's session.

This document describes the lifecycle and management strategies for access tokens and refresh tokens.

## 2. Token Types

### 2.1 Access Token

An access token is a short-lived JWT used to authenticate requests to protected resources.

**Responsibilities:**

- Identify the authenticated user.
- Carry required authentication claims.
- Provide access to protected API endpoints.
- Expire automatically after a defined period.

### 2.2 Refresh Token

A refresh token is a long-lived credential used to obtain a new access token without requiring the user to log in again.

**Responsibilities:**

- Maintain an authenticated session.
- Obtain new access tokens.
- Support session expiration and revocation.
- Enable refresh token rotation.

## 3. Token Configuration

The current implementation uses the following configuration:

| Property         | Access Token                               | Refresh Token       |
| ---------------- | ------------------------------------------ | ------------------- |
| Token type       | JWT                                        | JWT                 |
| Lifetime         | 15 minutes                                 | 15 days             |
| Primary purpose  | API authentication                         | Session renewal     |
| Storage          | HTTP-only cookie                           | HTTP-only cookie    |
| Database storage | Not required in the basic stateless design | Hashed token record |

These values represent the current implementation and should be configurable through environment variables.

## 4. Token Lifecycle

### 4.1 Generation

After successful authentication:

1. Validate the user's credentials.
2. Generate an access token.
3. Generate a refresh token.
4. Store the hashed refresh token in the database.
5. Set both tokens in their respective cookies.

### 4.2 Access Token Validation

For each protected API request:

1. Extract the access token.
2. Verify its signature.
3. Validate its expiration.
4. Validate required claims.
5. Allow or reject the request.

If the access token is expired or invalid, return an appropriate unauthorized response.

### 4.3 Access Token Expiration

An access token becomes invalid after its expiration time.

When this happens:

- The client can no longer use the expired access token.
- The client should request a new access token using its refresh token.
- If the refresh token is valid, a new access token can be issued.
- If the refresh token is invalid or expired, the user must authenticate again.

## 5. Refresh Token Rotation

Refresh token rotation is a security mechanism in which an existing refresh token is replaced with a new refresh token whenever it is successfully used.

### Rotation Workflow

```mermaid
flowchart TD
    A[Client Sends Refresh Request] --> B[Extract Refresh Token]
    B --> C[Verify Token Signature and Expiration]
    C --> D[Find Matching Session Record]
    D --> E{Token Valid and Active?}

    E -->|No| F[Reject Request]
    E -->|Yes| G[Invalidate Old Token]

    G --> H[Generate New Access Token]
    H --> I[Generate New Refresh Token]
    I --> J[Hash New Refresh Token]
    J --> K[Store New Token Record]
    K --> L[Set New Cookies]
    L --> M[Return Success]
```

### Rotation Requirements

- Validate the existing refresh token before rotation.
- Ensure the token belongs to an active session.
- Invalidate the old refresh token.
- Generate a new access token and refresh token.
- Store the new refresh token hash.
- Replace the old authentication cookies.

The old refresh token must not remain valid after successful rotation.

## 6. Refresh Token Reuse Detection

Refresh token reuse occurs when an already-rotated or revoked refresh token is presented again.

This may indicate token theft or an unauthorized attempt to reuse an old credential.

### Recommended Handling

1. Identify the previously used token.
2. Determine which session or token family it belongs to.
3. Revoke the affected token family or session.
4. Require the user to authenticate again.
5. Record the security event for investigation.

Reuse detection requires maintaining enough token history or session-family information to identify previously rotated tokens.

## 7. Token Revocation

Token revocation invalidates a token or session before its natural expiration.

### Common Revocation Scenarios

- User logs out.
- User changes their password.
- Account is disabled.
- Refresh token is compromised.
- An administrator terminates a session.
- Suspicious authentication activity is detected.

### Access Token vs Refresh Token Revocation

| Access Token                                                                       | Refresh Token                                     |
| ---------------------------------------------------------------------------------- | ------------------------------------------------- |
| Remains cryptographically valid until expiration unless additional checks are used | Can be invalidated through database session state |
| Short lifetime limits exposure                                                     | Server controls session renewal                   |
| Immediate revocation requires additional infrastructure or validation              | Supports server-side revocation                   |

## 8. Session Management

A refresh token can represent an individual authenticated session.

For multi-device authentication, each device should have its own session record.

A session record may contain:

| Field       | Purpose                                             |
| ----------- | --------------------------------------------------- |
| `userId`    | Identifies the session owner                        |
| `tokenHash` | Stores the hashed refresh token                     |
| `expiresAt` | Defines session expiration                          |
| `createdAt` | Records session creation time                       |
| `revokedAt` | Records session revocation time                     |
| `familyId`  | Groups tokens belonging to the same rotation family |

The exact schema depends on the implementation.

## 9. Token Expiration Strategies

Two expiration policies should be considered:

### Fixed Expiration

The refresh token expires after a fixed period from its original issuance.

Refreshing the token does not extend the overall session expiration.

### Sliding Expiration

The session expiration is extended after successful token refresh, subject to a maximum lifetime.

### Recommended Consideration

Use an explicit session lifetime policy. If sliding expiration is implemented, consider a separate absolute maximum session lifetime to prevent indefinite sessions.

## 10. Important Edge Cases

| Scenario                    | Expected Behavior                   |
| --------------------------- | ----------------------------------- |
| Access token expired        | Attempt refresh                     |
| Refresh token expired       | Require login                       |
| Refresh token revoked       | Reject refresh                      |
| Refresh token missing       | Reject refresh                      |
| Refresh token invalid       | Reject refresh                      |
| Old rotated token reused    | Apply reuse detection policy        |
| Database unavailable        | Fail securely                       |
| Concurrent refresh requests | Prevent inconsistent token rotation |

### Concurrent Refresh Requests

If multiple refresh requests use the same token simultaneously, both requests must not independently create valid successor sessions.

Use an atomic database operation or transaction to ensure only one rotation succeeds.

## 11. Management Best Practices

- Keep access tokens short-lived.
- Use separate signing secrets or keys for access and refresh tokens where appropriate.
- Validate token type and expected claims.
- Store only hashed refresh tokens.
- Rotate refresh tokens securely.
- Prevent reuse of revoked or rotated tokens.
- Implement server-side session revocation.
- Handle concurrent refresh requests safely.
- Define fixed or sliding session expiration policies.
- Monitor suspicious token activity.

## 12. Related Documentation

- [JWT Architecture](architecture.md)
- [Authentication Flow](authentication-flow.md)
- [Token Storage](token-storage.md)
- [Security Considerations](security.md)
- [Production Checklist](production-checklist.md)

---

**Parent Documentation:** [JWT Authentication](README.md)
