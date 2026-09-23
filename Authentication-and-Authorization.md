# StockSense — Authentication & Authorization

## 1. Purpose

This document describes how StockSense will authenticate users and control access to protected resources.

Authentication determines whether a user is a valid StockSense account holder.

Authorization determines whether an authenticated user is allowed to access or modify a particular resource.

The system must protect user accounts and ensure that business data cannot be accessed by unauthorized users.

---

# 2. Authentication vs Authorization

Authentication and authorization are separate concepts.

### Authentication

Authentication answers:

> Who is this user?

Example:

```text
User enters email + password
        ↓
Backend verifies credentials
        ↓
User is authenticated
```

### Authorization

Authorization answers:

> What is this user allowed to access?

Example:

```text
Authenticated User
        ↓
Requests Product #123
        ↓
Backend checks business ownership
        ↓
Access allowed or denied
```

A user being authenticated does not automatically mean they are authorized to access every resource in StockSense.

---

# 3. Authentication Flow

The initial authentication flow will be:

```text
User
 │
 │ Register / Login
 ▼
React Frontend
 │
 │ HTTP Request
 ▼
Express API
 │
 ├── Validate input
 ├── Verify credentials
 └── Establish authenticated session
 │
 ▼
Authenticated User
```

Protected requests will then include the necessary authentication information so the backend can identify the user.

---

# 4. Registration

Registration is handled through:

```text
POST /api/auth/register
```

The user will provide:

* name
* email
* password

The backend will:

1. validate the request
2. validate the email format
3. validate password requirements
4. check whether the email is already registered
5. securely hash the password
6. create the user
7. return an appropriate response

The original password must never be stored in the database.

Only a secure password hash should be stored.

---

# 5. Password Security

Passwords must never be stored as plain text.

Example of what must NOT be stored:

```text
password = "MyPassword123"
```

Instead, the backend will store a secure password hash.

Example:

```text
password_hash = <secure hash>
```

During login, the submitted password is compared against the stored hash using the chosen password-hashing library.

The exact hashing library will be selected during implementation.

---

# 6. Login

Login is handled through:

```text
POST /api/auth/login
```

The user provides:

```json
{
  "email": "user@example.com",
  "password": "secure-password"
}
```

The backend will:

1. validate the request
2. find the user by email
3. verify the supplied password
4. establish the authenticated state
5. return an appropriate response

If the credentials are invalid, the API should return an appropriate authentication error without exposing sensitive information.

---

# 7. Session Management

StockSense requires a mechanism for maintaining authentication between requests.

The implementation will use a secure authentication mechanism managed by the backend.

The exact approach will be finalized during implementation.

Possible approaches include:

* secure session-based authentication
* token-based authentication

The final decision will be documented in the Technical Decisions documentation.

The authentication mechanism must prevent unauthorized users from accessing protected resources.

---

# 8. Protected Routes

Most StockSense functionality requires authentication.

### Public routes

```text
/
 /login
 /register
```

### Protected routes

```text
/dashboard
/products
/inventory
/sales
/suppliers
/alerts
/purchase-orders
/analytics
/settings
```

Unauthenticated users attempting to access protected application areas should be redirected to the login page or otherwise prevented from accessing protected resources.

---

# 9. Backend Authentication Middleware

The backend will use authentication middleware to protect API routes.

Conceptually:

```text
Request
   │
   ▼
Authentication Middleware
   │
   ├── Not authenticated
   │       ↓
   │     Reject
   │
   └── Authenticated
           ↓
       Continue
```

The middleware will identify the authenticated user before protected route handlers are executed.

---

# 10. Authorization

After authentication, StockSense must determine whether the user is authorized to access the requested resource.

For the MVP, authorization will primarily be based on business ownership.

Example:

```text
User A
  ↓
Business A
  ↓
Products A
```

User A should be able to access Products A.

However:

```text
User A
  ↓
Business A
  X
Products B
```

User A must not be able to access Products B.

---

# 11. Business Ownership Checks

Protected resources must be associated with the correct business.

When a user requests a resource, the backend should verify the relationship between:

```text
Authenticated User
        ↓
Authorized Business
        ↓
Requested Resource
```

For example:

```text
GET /api/products/123
```

The backend should not simply retrieve Product 123.

It should verify that Product 123 belongs to the business associated with the authenticated user.

---

# 12. Client Input Must Not Determine Authorization

The frontend must not be trusted to determine which business a user can access.

For example, a request containing:

```json
{
  "businessId": 10
}
```

must not automatically grant access to Business 10.

The backend should determine the authenticated user's authorized business context.

This prevents users from attempting to access another business simply by changing an identifier in a request.

---

# 13. Authorization Across Resources

Business ownership checks apply across StockSense resources.

Examples include:

### Products

A user can only access products belonging to their business.

### Inventory

A user can only view or modify inventory belonging to their business's products.

### Sales

A user can only view sales belonging to their business.

### Suppliers

A user can only manage suppliers belonging to their business.

### Purchase Orders

A user can only access purchase orders belonging to their business.

### Alerts

A user can only access alerts belonging to their business.

### Analytics

Analytics must only use data belonging to the authorized business.

---

# 14. Frontend Route Protection

The React application will also protect authenticated pages.

Conceptually:

```text
User visits /dashboard
        │
        ▼
Is user authenticated?
        │
   ┌────┴────┐
   │         │
  Yes        No
   │         │
   ▼         ▼
Dashboard   Login
```

Frontend route protection improves the user experience.

However, frontend protection is not considered a security boundary.

The backend must independently protect API resources.

---

# 15. Backend as the Security Boundary

The backend is the final authority for authentication and authorization.

Even if a user bypasses the React interface and sends requests directly to the API, the backend must still:

* verify authentication
* verify authorization
* validate input
* verify business ownership
* enforce business rules

Security must never depend solely on the frontend.

---

# 16. Logout

Logout is handled through:

```text
POST /api/auth/logout
```

The logout process should invalidate or end the user's authenticated state according to the authentication mechanism selected during implementation.

After logout:

```text
Authenticated Session
        ↓
       End
        ↓
Protected resources unavailable
```

The frontend should return the user to an appropriate public page.

---

# 17. Invalid Authentication

If a user attempts to access a protected API without valid authentication, the backend should return:

```text
401 Unauthorized
```

Example:

```text
GET /api/products
        ↓
No valid authentication
        ↓
401 Unauthorized
```

The frontend can then respond appropriately, such as redirecting the user to the login page.

---

# 18. Insufficient Authorization

If a user is authenticated but does not have permission to access a resource, the backend should return:

```text
403 Forbidden
```

Example:

```text
Authenticated User
        ↓
Requests unauthorized resource
        ↓
403 Forbidden
```

The exact use of `401` and `403` will follow the API error-handling conventions documented in API Design.

---

# 19. Resource Not Found

If a requested resource does not exist, the API may return:

```text
404 Not Found
```

For security-sensitive resource lookups, implementation should also consider whether exposing whether another business's resource exists could leak information.

The final behavior will be determined during backend implementation and security review.

---

# 20. Authentication State

The frontend needs to know whether the user is currently authenticated.

The application may maintain appropriate authentication state such as:

```text
Authenticated
Unauthenticated
Loading / Checking Session
```

The frontend should use this state to determine what interface to display.

Authentication state should not be treated as proof of authorization.

Authorization must still be checked by the backend.

---

# 21. Authentication Errors

Authentication errors should provide useful but non-sensitive feedback.

For example:

```text
Invalid email or password.
```

The application should avoid unnecessarily revealing sensitive information such as whether a specific email address exists.

---

# 22. Security Considerations

Authentication implementation should consider:

* secure password hashing
* secure session/token handling
* HTTPS in production
* protection against credential theft
* protection against unauthorized access
* input validation
* secure cookies where applicable
* protection of authentication secrets
* appropriate session expiration
* secure logout behavior
* prevention of cross-business data access

Detailed security practices will be documented in the Security documentation.

---

# 23. Future Staff Authorization

The MVP focuses primarily on a business owner.

Future versions may introduce staff accounts with different permissions.

For example:

```text
Business Owner
      │
      ├── Manager
      │
      └── Staff Member
```

Potential permissions could include:

```text
View Inventory
Adjust Inventory
Record Sales
Manage Products
Manage Suppliers
Create Purchase Orders
View Analytics
Manage Users
```

The exact roles and permissions will be designed when Staff & Permissions becomes part of the product scope.

---

# 24. Future Multi-Business Support

The initial implementation focuses on a single business per user.

The architecture should still avoid assumptions that would make future expansion impossible.

A future model could support:

```text
User
 │
 ├── Business A
 │
 └── Business B
```

If this functionality is introduced, authorization will need to determine which business the user is currently operating within.

This is outside the MVP scope.

---

# 25. Authentication Principles

StockSense authentication and authorization will follow these principles:

### Verify identity

Users must authenticate before accessing protected resources.

### Never store plain-text passwords

Passwords must always be securely hashed.

### Backend enforcement

The backend must enforce authentication and authorization.

### Business isolation

Users must only access data belonging to businesses they are authorized to access.

### Least privilege

Future roles should receive only the permissions necessary to perform their responsibilities.

### Secure defaults

Protected resources should deny access unless valid authorization is established.

### Clear separation

Authentication and authorization should remain conceptually and technically distinct.

---

# 26. Related Documentation

Authentication and authorization connects to:

* System Architecture
* API Design
* Database Design
* Security
* Technical Decisions
* Testing Strategy
* Development Setup

The authentication approach may be updated as implementation decisions are made.
