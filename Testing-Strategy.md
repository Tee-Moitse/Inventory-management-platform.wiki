# Testing Strategy

## 1. Purpose

Testing is an important part of the StockSense development process.

The purpose of testing is to verify that the application:

* Behaves according to its requirements.
* Produces correct results.
* Protects business data.
* Handles invalid input appropriately.
* Maintains data consistency.
* Handles errors gracefully.
* Continues working when new features are introduced.

Testing will be introduced throughout development rather than being left until the end of the project.

---

## 2. Testing Approach

StockSense will use multiple levels of testing.

The main testing levels are:

```text
Unit Testing
     ↓
Integration Testing
     ↓
API Testing
     ↓
End-to-End Testing
     ↓
Manual Testing
```

Each level serves a different purpose.

---

## 3. Unit Testing

Unit tests will verify small pieces of application logic independently.

Examples include:

* Inventory calculations
* Stock status calculations
* Sales calculations
* Reorder calculations
* Days-until-stockout calculations
* Input validation
* Utility functions
* Data transformation functions

For example:

```text id="d8v2qm"
Current Stock = 40
Average Daily Sales = 5

40 ÷ 5 = 8

Expected result:
8 days
```

The purpose of a unit test would be to confirm that the calculation consistently produces the expected result.

---

## 4. Business Logic Testing

StockSense contains important business rules that should be tested independently of the user interface.

Examples include:

### Stock cannot become negative

```text id="6e5z8y"
Current Stock = 5
Sale Quantity = 10

Expected:
Sale rejected
Inventory remains 5
```

### Low-stock status

```text id="0xq8m1"
Current Stock = 10
Reorder Level = 10

Expected:
Low Stock
```

### Out-of-stock status

```text id="f7l3s9"
Current Stock = 0

Expected:
Out of Stock
```

### Inventory value

```text id="4o9w2x"
Cost Price = R50
Quantity = 20

Expected:
R1,000
```

These rules should have automated tests wherever practical.

---

## 5. Authentication Testing

Authentication functionality must be tested to ensure that user accounts are protected.

Tests should include:

* Successful registration.
* Registration with missing information.
* Invalid email format.
* Duplicate email registration.
* Weak or invalid passwords.
* Successful login.
* Incorrect password.
* Non-existent account.
* Logout.
* Accessing protected resources without authentication.

Example:

```text id="p1z4s8"
Unauthenticated user
        ↓
GET /api/products
        ↓
Expected:
401 Unauthorized
```

---

## 6. Authorization Testing

Authentication and authorization must be tested separately.

A user being logged in does not automatically mean they should have access to every resource.

Tests should verify that:

* A user can access their own business data.
* A user cannot access another business's products.
* A user cannot access another business's inventory.
* A user cannot access another business's sales.
* A user cannot modify another business's suppliers.
* A user cannot access another business's purchase orders.

Example:

```text id="q8f2kx"
User A
   ↓
Requests Business B product
   ↓
Backend authorization check
   ↓
Access denied
```

These tests are particularly important because authorization failures can expose sensitive business information.

---

## 7. Product Testing

Product functionality should be tested to ensure that product information is stored and managed correctly.

Tests should include:

* Creating a product.
* Required-field validation.
* Duplicate SKU prevention.
* Valid price values.
* Valid stock-related values.
* Viewing products.
* Viewing product details.
* Editing products.
* Removing or archiving products.
* Searching products.
* Filtering products.
* Preventing access to another business's products.

The product tests should verify both successful and unsuccessful scenarios.

---

## 8. Inventory Testing

Inventory is one of the most important areas of StockSense and requires extensive testing.

Tests should include:

* Viewing current stock.
* Increasing stock.
* Decreasing stock.
* Preventing negative stock.
* Recording stock movements.
* Correct movement quantities.
* Correct movement reasons.
* Correct product association.
* Correct business association.
* Viewing movement history.
* Setting reorder levels.
* Calculating stock status.

Example:

```text id="5c3j8q"
Initial Stock = 50

Adjustment = +20

Expected Stock = 70

Expected Movement:
+20
Reason: Stock Received
```

---

## 9. Sales Testing

Sales functionality must be tested together with inventory behaviour.

Tests should verify:

* Creating a sale.
* Adding multiple products to a sale.
* Validating sale quantities.
* Preventing sales above available stock.
* Calculating sale totals.
* Creating sale items.
* Updating inventory
