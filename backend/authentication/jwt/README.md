# JWT Authentication

A production-oriented guide to designing, implementing, securing, and maintaining JWT-based authentication systems.

This documentation covers access tokens, refresh tokens, token lifecycle management, cookie-based storage, refresh token rotation, authentication workflows, and security best practices.

## Overview

This authentication architecture uses short-lived access tokens and long-lived refresh tokens to authenticate users and maintain their sessions.

### Current Implementation

| Configuration          | Value              |
| ---------------------- | ------------------ |
| Authentication method  | JWT                |
| Access token lifetime  | 15 minutes         |
| Refresh token lifetime | 15 days            |
| Token storage          | HTTP-only cookies  |
| Refresh token storage  | Hashed in database |
| Access token strategy  | Short-lived        |
| Refresh token strategy | Long-lived         |

**Note:** Cookie security attributes, token rotation, revocation, and other security controls are documented separately. Their implementation status must be verified before considering the architecture production-ready.

## Architecture Components

- **Access Token:** Used to authenticate requests to protected resources.
- **Refresh Token:** Used to obtain a new access token after expiration.
- **HTTP-only Cookies:** Used to store authentication tokens securely against direct JavaScript access.
- **Token Database:** Stores hashed refresh token records for session management and revocation.
- **Authentication Middleware:** Validates access tokens before allowing access to protected routes.

## Documentation

### 1. Architecture

- [JWT Architecture](architecture.md)

### 2. Token Management

- [Token Management](token-management.md)

### 3. Authentication Workflows

- [Authentication Flow](authentication-flow.md)

### 4. Token Storage

- [Token Storage Strategy](token-storage.md)

### 5. Security

- [JWT Security Considerations](security.md)

### 6. Production Readiness

- [Production Checklist](production-checklist.md)

## Core Security Principles

- Use short-lived access tokens.
- Store refresh tokens securely.
- Never store plain-text refresh tokens in the database.
- Validate token signatures and expiration.
- Use secure cookie configurations.
- Implement refresh token rotation and revocation.
- Protect authentication endpoints against abuse.
- Use HTTPS in production.
- Keep JWT secrets outside source control.
- Implement appropriate CSRF protection for cookie-based authentication.

## Design Goals

This documentation aims to:

- Establish a maintainable JWT authentication architecture.
- Understand access and refresh token lifecycles.
- Implement secure token storage and management.
- Prevent common authentication vulnerabilities.
- Support session revocation and token rotation.
- Establish production-oriented security standards.

---

**Parent Documentation:** [Authentication](../README.md)

**Backend Documentation:** [Backend Engineering](../../README.md)

**Main Documentation:** [Engineering Handbook](../../../README.md)
