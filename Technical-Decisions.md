# Technical Decisions

## 1. Purpose

This document records the important technical decisions made during the development of StockSense.

The purpose is to explain:

* Why specific technologies were selected.
* Why certain architectural approaches were chosen.
* What alternatives were considered.
* What trade-offs were accepted.
* Which decisions may change as the project develops.

Documenting technical decisions helps keep the project consistent and makes the reasoning behind implementation choices clear.

---

## 2. Technology Stack

StockSense will initially use the following technologies:

### Frontend

* JavaScript
* React
* React Router
* CSS

### Backend

* Node.js
* Express

### Database

* PostgreSQL

### Development and Version Control

* Git
* GitHub
* npm

### Future Development and Deployment

* Testing framework(s)
* Docker
* GitHub Actions
* AWS or another suitable cloud platform

The final choices for some supporting technologies may be determined during implementation.

---

## 3. Why React?

React was selected for the frontend because StockSense contains multiple interactive views and reusable interface elements.

Examples include:

* Dashboard cards
* Product tables
* Forms
* Inventory views
* Sales history
* Alerts
* Purchase orders
* Analytics
* Navigation

React's component-based architecture allows these interfaces to be broken into reusable components.

For example:

```text id="1jkr2f"
Dashboard
 ├── SummaryCard
 ├── LowStockList
 ├── RecentSales
 └── AttentionList
```

This should make the frontend easier to maintain as StockSense grows.

---

## 4. Why JavaScript?

JavaScript was selected because it allows the project to use the same primary programming language across the frontend and backend.

The frontend will use JavaScript with React, while the backend will use JavaScript with Node.js.

This allows concepts such as:

* Functions
* Objects
* Arrays
* Asynchronous programming
* Error handling
* Data transformation

to be applied across the application.

TypeScript may be introduced later once the application architecture is established.

---

## 5. Why Node.js?

Node.js was selected for the backend because it provides a JavaScript runtime suitable for building server-side applications and APIs.

Using Node.js also allows the project to maintain JavaScript across both frontend and backend development.

Node.js provides access to a large ecosystem of packages through npm, which can support:

* API development
* Authentication
* Validation
* Database connectivity
* Testing
* Development tooling

---

## 6. Why Express?

Express will be used to build the StockSense backend API.

Express provides a lightweight structure for:

* Routing
* Middleware
* Request handling
* Response handling
* Error handling

This allows the project to implement its own application architecture without introducing unnecessary complexity at the beginning.

The backend will be structured so that responsibilities can be separated into areas such as:

```text id="82v67d"
Routes
   ↓
Controllers
   ↓
Business Logic
   ↓
Database
```

The exact structure may evolve during development.

---

## 7. Why PostgreSQL?

PostgreSQL was selected as the primary database because StockSense contains strongly related business data.

Examples include:

```text id="v2upfr"
Businesses
    ↓
Products
    ↓
Inventory

Businesses
    ↓
Sales
    ↓
Sale Items

Businesses
    ↓
Suppliers

Purchase Orders
    ↓
Purchase Order Items
```

PostgreSQL provides strong support for:

* Relational data
* Foreign keys
* Constraints
* Transactions
* Complex queries
* Aggregations
* Data integrity

These capabilities are important for an inventory management system.

---

## 8. Why a Relational Database?

StockSense will use a relational database rather than a document-oriented database for the MVP.

The data contains clear relationships and dependencies.

For example:

```text id="m3qjgd"
One Business
   ↓
Many Products

One Product
   ↓
One Inventory Record

One Sale
   ↓
Many Sale Items

One Supplier
   ↓
Many Purchase Orders
```

A relational model makes these relationships explicit and allows the database to enforce important integrity rules.

---

## 9. Why a REST-Style API?

The frontend and backend will communicate through a REST-style HTTP API.

For example:

```text id="j1c8c4"
GET    /api/products
POST   /api/products
GET    /api/products/:id
PUT    /api/products/:id
DELETE /api/products/:id
```

This provides a clear separation between the frontend and backend.

It also makes the backend potentially reusable by other clients in the future, such as:

* A mobile application
* An alternative frontend
* Third-party integrations

---

## 10. Why Separate Frontend and Backend?

StockSense will separate the React frontend from the Node.js backend.

Conceptually:

```text id="uhgq0d"
React Frontend
       ↓
   HTTP / JSON
       ↓
Express Backend
       ↓
PostgreSQL
```

This separation provides clear responsibilities.

### Frontend

Responsible primarily for:

* User interface
* User interactions
* Form presentation
* Client-side state
* Displaying API responses

### Backend

Responsible primarily for:

* Business rules
* Authentication
* Authorization
* Validation
* Database operations
* Data integrity
* API responses

This also makes the system easier to evolve and maintain.

---

## 11. Why Track Stock Movements?

StockSense will maintain a history of inventory changes rather than only storing the current quantity.

For example:

```text id="s1l2w9"
Current Stock: 50
```

is useful, but it does not explain how the business reached 50.

Stock movements provide historical context:

```text id="6y3z2a"
+100  Purchase Order
-20   Sale
-10   Sale
-20   Stock Adjustment
```

This allows the system to understand how inventory changed and provides an audit trail.

It also supports future inventory intelligence features.

---

## 12. Why Sales Automatically Update Inventory?

A recorded sale represents an actual reduction in inventory.

Therefore, StockSense will connect sales and inventory rather than requiring the user to manually update both.

For example:

```text id="p4f0bg"
Record Sale
     ↓
Create Sale
     ↓
Create Sale Items
     ↓
Decrease Inventory
     ↓
Create Stock Movement
```

This reduces duplicate manual work and helps keep sales and inventory information synchronized.

---

## 13. Why Use Database Transactions?

Some operations affect multiple database records.

A sale, for example, may involve:

* Creating the sale.
* Creating sale items.
* Updating inventory.
* Creating stock movements.

These operations should succeed together or fail together.

Therefore, StockSense will use database transactions for operations where consistency across multiple changes is required.

Conceptually:

```text id="5z0w8r"
BEGIN TRANSACTION

Create Sale
Create Sale Items
Update Inventory
Create Stock Movement

COMMIT
```

If an operation fails:

```text id="j3l7s2"
ROLLBACK
```

This prevents partial updates from leaving the database in an inconsistent state.

---

## 14. Why Use Soft Deletion?

Products and suppliers may have historical relationships with:

* Sales
* Inventory
* Stock movements
* Purchase orders

Permanently deleting these records could damage historical information.

Therefore, StockSense will generally prefer archiving or soft deletion for resources where historical records need to be preserved.

Conceptually:

```text id="7g2r9v"
Active
  ↓
Archived
```

An archived product should no longer appear in normal active product lists while its historical records remain available.

The exact implementation will be determined during database development.

---

## 15. Why Business-Level Data Isolation?

StockSense is designed to support multiple businesses.

Business data must therefore remain isolated.

For example:

```text id="q2k8u4"
Business A
 ├── Products
 ├── Sales
 └── Suppliers

Business B
 ├── Products
 ├── Sales
 └── Suppliers
```

A user associated with Business A must not be able to access Business B's data.

This rule will be enforced by the backend and supported by the database relationships.

---

## 16. Why Start with Rule-Based Intelligence?

StockSense includes inventory intelligence, but the MVP will not depend on artificial intelligence or machine learning.

Instead, the initial system will use transparent calculations based on available business data.

For example:

```text id="q0r5k1"
Current Stock ÷ Average Daily Sales
        ↓
Estimated Days Until Stockout
```

This approach was selected because it:

* Requires less data.
* Is easier to test.
* Is easier to explain.
* Produces predictable results.
* Avoids unnecessary complexity.
* Establishes a foundation for future improvements.

More advanced forecasting can be introduced after the basic system is reliable.

---

## 17. Why Build an MVP First?

StockSe
