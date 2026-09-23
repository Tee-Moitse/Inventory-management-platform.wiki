# StockSense — System Architecture

## 1. Purpose

This document describes the high-level architecture of StockSense and how the major components of the application communicate with each other.

The purpose of the architecture is to provide a clear structure for developing StockSense as a maintainable, secure, and scalable full-stack application.

StockSense will use a client-server architecture consisting of:

* React frontend
* Node.js backend
* Express.js API
* PostgreSQL database

The frontend will communicate with the backend through HTTP requests, while the backend will handle business logic, authentication, validation, and database operations.

---

## 2. Architecture Overview

StockSense will follow a layered client-server architecture.

```text
┌─────────────────────────────┐
│       React Frontend        │
│                             │
│  Pages / Components / State │
└──────────────┬──────────────┘
               │
               │ HTTP / JSON
               ▼
┌─────────────────────────────┐
│       Express API           │
│                             │
│ Routes / Controllers /      │
│ Validation / Authentication │
│ Business Logic              │
└──────────────┬──────────────┘
               │
               │ SQL / ORM
               ▼
┌─────────────────────────────┐
│       PostgreSQL            │
│                             │
│ Users / Businesses /        │
│ Products / Inventory /      │
│ Sales / Suppliers / etc.   │
└─────────────────────────────┘
```

The main responsibility of each layer is kept separate so that changes in one part of the application do not unnecessarily affect the others.

---

## 3. Frontend

### Technology

The StockSense frontend will use:

* React
* JavaScript initially
* TypeScript may be introduced as the project develops
* React Router
* CSS framework/library to be selected during frontend planning

### Responsibilities

The frontend is responsible for the user interface and user interactions.

It will:

* display products
* display inventory levels
* display sales
* display suppliers
* display alerts
* display dashboard information
* provide forms for creating and editing data
* provide navigation between application pages
* send requests to the backend API
* display API responses and errors
* manage appropriate client-side state

The frontend should not directly access the PostgreSQL database.

All database operations will go through the backend API.

---

## 4. Backend

### Technology

The StockSense backend will use:

* Node.js
* Express.js

### Responsibilities

The backend will act as the application's main server and business logic layer.

It will be responsible for:

* receiving API requests
* validating incoming data
* authenticating users
* authorizing access to business data
* applying business rules
* communicating with PostgreSQL
* managing database transactions
* calculating inventory intelligence
* generating inventory alerts
* handling errors
* returning appropriate responses to the frontend

The backend will also ensure that users can only access data belonging to the business they are authorized to access.

---

## 5. API Layer

The frontend and backend will communicate through a REST-style HTTP API.

Example:

```text
React
  │
  │ GET /api/products
  ▼
Express API
  │
  │ Query database
  ▼
PostgreSQL
```

The API will expose endpoints for major application areas such as:

* authentication
* businesses
* products
* inventory
* sales
* suppliers
* alerts
* purchase orders
* analytics

Example endpoints:

```text
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout

GET    /api/products
POST   /api/products
GET    /api/products/:id
PATCH  /api/products/:id
DELETE /api/products/:id

GET    /api/inventory
PATCH  /api/inventory/:productId/adjust

GET    /api/sales
POST   /api/sales
GET    /api/sales/:id

GET    /api/suppliers
POST   /api/suppliers
PATCH  /api/suppliers/:id

GET    /api/alerts
PATCH  /api/alerts/:id/read

GET    /api/purchase-orders
POST   /api/purchase-orders
GET    /api/purchase-orders/:id
PATCH  /api/purchase-orders/:id
```

These endpoints are initial architectural examples and may change during detailed API design.

---

## 6. Database

StockSense will use PostgreSQL as its relational database.

The database will store the application's persistent data.

Initial entities include:

* Users
* Businesses
* Products
* Categories
* Suppliers
* Inventory
* Stock Movements
* Sales
* Sale Items
* Alerts
* Purchase Orders
* Purchase Order Items

The database will maintain relationships between these entities using primary keys and foreign keys.

For example:

```text
Business
   │
   ├── Products
   │
   ├── Suppliers
   │
   └── Sales
          │
          └── Sale Items
```

Detailed tables, columns, relationships, constraints, and indexes will be documented separately in the Database Design documentation.

---

## 7. Authentication and Authorization

Authentication determines whether a user is logged into StockSense.

Authorization determines what data and actions the authenticated user is allowed to access.

For the MVP, StockSense will initially focus on a single business owner.

The architecture will still be designed so that authorization can be expanded later to support staff accounts and different permission levels.

The backend will verify authentication before allowing access to protected resources.

Example:

```text
User
 │
 │ Request protected resource
 ▼
Authentication Check
 │
 ├── Not authenticated → Reject request
 │
 └── Authenticated
          │
          ▼
     Authorization Check
          │
          ▼
      Access resource
```

Sensitive information such as passwords must never be stored in plain text.

Password handling and authentication implementation details will be documented separately in the Authentication and Security documentation.

---

## 8. Business Data Isolation

StockSense is designed to support business-specific data.

A user's requests must only return data belonging to the business they are authorized to access.

For example:

```text
User A → Business A → Products A

User B → Business B → Products B
```

User A must not be able to access Products B simply by changing an ID in an API request.

Business ownership and authorization checks will therefore be enforced on the backend.

This rule applies to resources including:

* products
* inventory
* sales
* suppliers
* purchase orders
* alerts
* analytics

---

## 9. Inventory and Sales Workflow

One of the most important architectural workflows in StockSense is recording a sale.

When a sale is recorded, multiple pieces of data must remain consistent.

The expected flow is:

```text
User records sale
        │
        ▼
React sends POST request
        │
        ▼
Express receives request
        │
        ▼
Validate sale
        │
        ▼
Start database transaction
        │
        ├── Create Sale
        │
        ├── Create Sale Items
        │
        ├── Decrease Inventory
        │
        └── Create Stock Movement
        │
        ▼
Commit transaction
        │
        ▼
Return successful response
        │
        ▼
React updates interface
```

The sale and related inventory changes should be processed as a database transaction.

This prevents situations where part of a sale succeeds while another part fails.

For example, the system should not create a sale successfully while failing to reduce the corresponding inventory.

If a critical operation fails, the transaction should be rolled back.

---

## 10. Stock Movement Tracking

Stock changes should be traceable.

When inventory changes, StockSense should record a stock movement describing what happened.

Examples include:

```text
Stock received
+50 units

Sale
-3 units

Manual adjustment
-2 units

Purchase order received
+20 units
```

A stock movement should contain information such as:

* product
* quantity changed
* movement type
* reason
* date/time
* related sale or purchase order where applicable

This creates an audit trail that allows the business owner to understand why the current stock level exists.

---

## 11. Inventory Intelligence

Inventory intelligence will be calculated from data already stored in StockSense.

Examples include:

* estimated days until stockout
* reorder recommendations
* recommended reorder quantity
* products requiring attention

The initial implementation will use application logic and defined rules rather than advanced artificial intelligence.

For example:

```text
Current Stock
      +
Recent Sales History
      +
Reorder Level
      ↓
Inventory Analysis
      ↓
Recommendation
```

The intelligence layer should provide useful information while also making the reasoning behind recommendations understandable.

Advanced AI functionality may be introduced as a future feature.

---

## 12. Alerts

StockSense will generate alerts based on inventory conditions.

Examples:

```text
Current Stock <= Reorder Level
            ↓
       Low Stock Alert

Current Stock = 0
            ↓
     Out-of-Stock Alert
```

Alerts will be associated with the appropriate business and product.

Users will be able to view alerts and mark them as read.

The alert system must also respect business data isolation.

---

## 13. Purchase Order Workflow

Purchase orders connect suppliers with inventory replenishment.

A simplified workflow is:

```text
Identify product requiring replenishment
              │
              ▼
       Create Purchase Order
              │
              ▼
       Select Supplier
              │
              ▼
        Add Products
              │
              ▼
      Track Order Status
              │
              ▼
        Receive Stock
              │
              ▼
       Update Inventory
              │
              ▼
      Record Stock Movement
```

Receiving stock should update both the purchase order and inventory consistently.

Partial deliveries should be supported.

---

## 14. Error Handling

Errors should be handled consistently across the application.

The backend should return appropriate HTTP status codes and structured error responses.

Examples include:

```text
400 Bad Request
Invalid input

401 Unauthorized
User is not authenticated

403 Forbidden
User is not allowed to access the resource

404 Not Found
Requested resource does not exist

409 Conflict
Resource conflicts with existing data

500 Internal Server Error
Unexpected server error
```

The frontend will interpret these responses and provide appropriate feedback to the user.

---

## 15. Security Principles

Security will be considered throughout development rather than added at the end.

Initial principles include:

* passwords must be securely hashed
* authentication must protect private resources
* authorization must be enforced on the backend
* users must only access authorized business data
* input must be validated
* database queries must be safely constructed
* sensitive information must not be exposed in API responses
* environment variables must be used for secrets and configuration
* production credentials must not be committed to Git
* errors should not unnecessarily expose internal implementation details

A more detailed Security document will be created later.

---

## 16. Development Architecture

The project will be organized into separate frontend and backend applications.

A possible structure is:

```text
stocksense/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── ...
│
├── backend/
│   ├── src/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── middleware/
│   ├── models/
│   └── ...
│
├── docs/
│
├── README.md
└── ...
```

The exact project structure may be refined during implementation.

The goal is to keep responsibilities separated and make the codebase easier to understand and maintain.

---

## 17. Deployment Architecture

Deployment architecture will be defined later when deployment planning begins.

The intended direction is:

```text
User
 │
 ▼
Frontend Application
 │
 │ HTTPS / API requests
 ▼
Backend API
 │
 ▼
PostgreSQL Database
```

Docker and CI/CD may be introduced during the development process.

AWS is a potential cloud platform for deployment.

Specific hosting services and infrastructure decisions will be documented once deployment planning begins.

---

## 18. Architecture Principles

StockSense development will follow these principles:

### Separation of concerns

Frontend, backend, and database responsibilities should remain clearly separated.

### Backend authority

Important business rules and authorization decisions must be enforced on the backend rather than relying only on frontend validation.

### Data consistency

Operations that modify related data should maintain database consistency.

### Traceability

Inventory changes should be recorded so that stock levels can be explained through stock movement history.

### Security by design

Authentication, authorization, validation, and secure handling of sensitive information should be considered from the beginning.

### Incremental development

The architecture should support adding features without unnecessarily rewriting existing functionality.

### Simplicity

The MVP should use the simplest architecture that can reliably support its requirements.

---

## 19. Future Architectural Extensions

The architecture should allow StockSense to evolve beyond the MVP.

Potential future additions include:

* staff accounts and permissions
* multiple business locations
* barcode and QR scanning
* advanced inventory forecasting
* supplier comparison
* AI inventory assistant
* notifications
* caching
* background jobs
* additional analytics

These features will not be implemented unless they become part of the relevant development scope.

---

## 20. Related Documentation

This architecture connects to the following StockSense documentation:

* Project Overview
* MVP Scope
* Database Design
* API Design
* Authentication
* Technical Decisions
* Security
* Testing Strategy
* Deployment
* CI/CD

The architecture document provides the high-level structure, while these documents will describe the individual technical areas in greater detail.
