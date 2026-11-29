# Authentication

Authentication is the process of verifying the identity of a user before granting access to an application or its resources.

This section documents authentication concepts, mechanisms, implementation approaches, and security practices used in backend applications.

## Documentation

### JWT Authentication

- [JWT Authentication Overview](jwt/README.md)
- [Architecture](jwt/architecture.md)
- [Implementation](jwt/implementation.md)
- [Project Implementation](jwt/project-implementation.md)
- [Security](jwt/security.md)

## Authentication Concepts

Authentication answers the question:

**Who are you?**

Common authentication mechanisms include:

- **JWT (JSON Web Token):** A token-based authentication mechanism.
- **Session-Based Authentication:** Maintains user sessions using server-side session storage.
- **OAuth 2.0:** An authorization framework commonly used for delegated access.
- **OpenID Connect (OIDC):** An identity layer built on top of OAuth 2.0.

## Authentication vs Authorization

| Authentication                  | Authorization                     |
| ------------------------------- | --------------------------------- |
| Verifies user identity          | Determines user permissions       |
| Answers "Who are you?"          | Answers "What can you access?"    |
| Happens before access decisions | Follows successful authentication |

## Security Considerations

A secure authentication system should consider:

- Secure credential handling
- Token expiration and validation
- Secure token storage
- Session and token revocation
- Protection against common web security attacks
- Proper error handling

## Goals

- Understand authentication fundamentals.
- Document practical authentication implementations.
- Follow secure authentication practices.
- Build maintainable and reliable authentication systems.

---

[Back to Backend Engineering](../README.md) | [Main Documentation](../../README.md)
