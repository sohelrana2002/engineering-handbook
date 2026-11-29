# Authentication

Authentication is the process of verifying the identity of a user, application, or system before granting access to protected resources.

This section covers authentication concepts, mechanisms, implementation strategies, token management, and security best practices for building secure backend applications.

## Table of Contents

### 1. Authentication Fundamentals

- Authentication Overview
- Authentication vs Authorization
- Authentication Factors
- Stateless vs Stateful Authentication
- Session-Based vs Token-Based Authentication

### 2. Authentication Mechanisms

- JSON Web Token (JWT)
- Session-Based Authentication
- OAuth 2.0
- OpenID Connect (OIDC)

### 3. JWT Authentication

- [JWT Authentication Overview](jwt/README.md)

### 4. Security Considerations

- Secure Credential Storage
- Password Hashing
- Secure Cookie Configuration
- Token Expiration and Revocation
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Brute-Force Protection
- Rate Limiting

## Core Principles

- Always verify user identity before granting access to protected resources.
- Never store passwords in plain text.
- Use secure password hashing algorithms.
- Protect authentication credentials and tokens.
- Apply appropriate token expiration policies.
- Validate authentication tokens on protected requests.
- Implement secure logout and session invalidation.
- Protect authentication endpoints against brute-force attacks.
- Use HTTPS in production environments.
- Follow the principle of least privilege.

## Authentication vs Authorization

| Authentication               | Authorization                     |
| ---------------------------- | --------------------------------- |
| Verifies user identity       | Determines user permissions       |
| Answers: Who are you?        | Answers: What can you access?     |
| Happens before authorization | Follows successful authentication |

## Documentation Goals

This documentation aims to:

- Understand authentication mechanisms and their use cases.
- Design secure authentication architectures.
- Implement token-based and session-based authentication.
- Manage token lifecycle and user sessions.
- Identify and mitigate common authentication vulnerabilities.
- Establish production-oriented authentication practices.

---

**Parent Documentation:** [Backend Engineering](../README.md)

**Main Documentation:** [Engineering Handbook](../../README.md)
