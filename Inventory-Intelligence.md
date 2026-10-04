# Inventory Intelligence

## 1. Purpose

Inventory Intelligence is the part of StockSense that turns inventory and sales data into useful information and recommendations.

Instead of only showing a business owner their current stock levels, StockSense will analyse available data to help answer questions such as:

* Which products may run out soon?
* How many days of stock remain?
* When should a product be reordered?
* How much stock should be reordered?
* Which products require attention?
* Which products may be tying up business capital?

The goal is to help business owners make more informed inventory decisions.

---

## 2. MVP Approach

The initial version of StockSense will use transparent, rule-based calculations rather than advanced artificial intelligence or machine learning.

This approach has several advantages:

* Calculations are easier to understand.
* Recommendations can be explained to users.
* The system does not require large datasets.
* The logic is easier to test.
* The behaviour is predictable.
* The feature can be improved incrementally as more data becomes available.

Advanced forecasting and AI-assisted inventory recommendations may be introduced in future versions.

---

## 3. Data Used by Inventory Intelligence

Inventory Intelligence will use information already stored within StockSense.

Relevant data may include:

* Current stock quantity
* Reorder level
* Historical sales
* Sales quantities
* Sales dates
* Product cost price
* Product selling price
* Stock movements
* Purchase order information

The system should use the most relevant available data and clearly communicate when there is not enough information to produce a reliable recommendation.

---

## 4. Stock Status

Stock status provides the foundation for several intelligence features.

A product may be classified as:

### Sufficient Stock

Current stock is above the configured reorder level.

### Low Stock

Current stock is at or below the configured reorder level.

### Out of Stock

Current stock is zero.

Conceptually:

```text
Current Stock > Reorder Level
        ↓
Sufficient Stock

Current Stock <= Reorder Level
        ↓
Low Stock

Current Stock = 0
        ↓
Out of Stock
```

The exact presentation of these statuses will be handled by the frontend.

---

## 5. Sales Velocity

Sales velocity represents how quickly a product is being sold.

StockSense can estimate sales velocity using historical sales data.

For example:

```text
Product sold:
30 units

Time period:
10 days

Average sales:
30 ÷ 10 = 3 units per day
```

This provides an approximate daily sales rate that can be used by other inventory calculations.

The calculation should use an appropriate historical period and avoid producing misleading recommendations when insufficient sales data exists.

---

## 6. Estimated Days Until Stockout

StockSense will estimate how many days of inventory remain for a product.

A basic MVP calculation can use:

```text
Days Until Stockout =
Current Stock ÷ Average Daily Sales
```

For example:

```text
Current Stock = 40

Average Daily Sales = 5

40 ÷ 5 = 8 days
```

StockSense could therefore display:

> Approximately 8 days of stock remaining.

The estimate is not intended to be an exact prediction. It is an indication based on historical sales behaviour.

---

## 7. Insufficient Data

StockSense should not create misleading recommendations when there is insufficient sales history.

For example, a newly created product may have:

```text
Current Stock = 50
Historical Sales = 0
```

In this situation, the application cannot reliably calculate a sales velocity.

Instead of displaying:

> 50 days until stockout

StockSense should indicate that there is insufficient historical data.

For example:

> Not enough sales data to estimate stockout.

This principle applies to other intelligence features as well.

---

## 8. Handling Zero Sales

If a product has no recorded sales within the relevant analysis period, its average sales rate may be zero.

A calculation such as:

```text
Current Stock ÷ 0
```

must not be treated as a normal numerical result.

StockSense should instead recognise that there is currently insufficient sales activity to estimate a stockout date.

This also prevents misleading recommendations.

---

## 9. Reorder Recommendation

StockSense will identify products that may need replenishment.

A product may become eligible for a reorder recommendation when:

* Current stock reaches or falls below its reorder level.
* The estimated stockout period is approaching.
* Historical sales indicate that the product is being consumed regularly.

The recommendation should provide a reason rather than simply telling the user:

> Reorder this product.

For example:

> Coffee is below its reorder level and has an estimated 4 days of stock remaining.

This makes the recommendation more understandable and useful.

---

## 10. Reorder Quantity Recommendation

StockSense will eventually recommend an approximate quantity to reorder.

The MVP recommendation will consider information such as:

* Current stock
* Reorder level
* Historical sales
* Expected inventory demand

The exact formula may evolve as the system is developed and tested.

The important principle is that the recommendation should be:

* Non-negative
* Based on available data
* Explainable
* Consistent
* Updated when relevant data changes

StockSense should not pretend that an exact optimal quantity is known when insufficient information is available.

---

## 11. Recommendation Explanation

Inventory Intelligence should explain the reasoning behind important recommendations.

For example:

```text
Product:
Coffee

Current Stock:
12 units

Reorder Level:
15 units

Average Daily Sales:
4 units

Estimated Stockout:
3 days
```

StockSense could display:

> **Consider reordering Coffee.**
>
> Current stock is below the reorder level and historical sales indicate approximately 3 days of stock remaining.

This creates transparency and helps the business owner understand the recommendation.

---

## 12. Products Requiring Attention

StockSense will provide a consolidated view of products that require attention.

Products may appear because they are:

* Out of stock
* At or below the reorder level
* Approaching stockout
* Experiencing unusually high demand
* Identified as potential dead stock
* Associated with another inventory concern

Each product should have an identifiable reason for appearing in the list.

Example:

```text
Products Requiring Attention

Coffee
→ Low stock

Milk
→ Estimated stockout in 2 days

Sugar
→ Out of stock
```

---

## 13. Dead Stock

Dead stock refers to inventory that has remained unsold for an extended period.

StockSense may eventually identify products that:

* Have remaining inventory.
* Have not recorded sales for a defined period.
* Have inventory value tied up in unsold stock.

For example:

```text
Product:
Product A

Current Stock:
100 units

Cost Price:
R20

Inventory Value:
R2,000

Last Sale:
90 days ago
```

The system could identify this product as potential dead stock.

The exact period used to define dead stock will be established during implementation.

This feature is planned for a later version rather than being a core MVP requirement.

---

## 14. Inventory Value

Inventory Intelligence can use product cost price and current stock quantity to determine how much capital is tied up in inventory.

The basic calculation is:

```text
Inventory Value =
Cost Price × Current Stock
```

For example:

```text
Cost Price = R50

Current Stock = 100

Inventory Value = R5,000
```

This information can support future inventory insights and dead-stock analysis.

---

## 15. Data Updates

Inventory intelligence should reflect changes to the underlying data.

Relevant events include:

* Recording a sale
* Adjusting stock
* Receiving a purchase order
* Changing a reorder level
* Updating historical sales data
* Updating product information

For example:

```text
Sale recorded
     ↓
Inventory decreases
     ↓
Sales history changes
     ↓
Sales velocity may change
     ↓
Days until stockout may change
     ↓
Recommendation may change
```

This ensures that recommendations are based on current information.

---

## 16. Alerts and Inventory Intelligence

Inventory Intelligence and Notifications & Alerts are related but serve different purposes.

### Alerts

Alerts tell the user that something requires attention.

Example:

> Coffee is low in stock.

### Intelligence

Intelligence provides deeper analysis and recommendations.

Example:

> Coffee has approximately 4 days of stock remaining based on recent sales and should be considered for replenishment.

Alerts provide immediate awareness, while intelligence provides additional context for decision-making.

---

## 17. Edge Cases

Inventory Intelligence must account for unusual or incomplete data.

Examples include:

* Product has never been sold.
* Product has only one recorded sale.
* Current stock is zero.
* Current stock is below zero due to invalid data.
* Sales history is very limited.
* Product has recently been added.
* Sales behaviour has changed significantly.
* Product has been inactive.
* Reorder level has not been configured.

The system should fail safely and avoid presenting unreliable calculations as facts.

---

## 18. MVP Intelligence Features

The initial MVP will focus on:

* Stock status
* Low-stock identification
* Out-of-stock identification
* Estimated days until stockout
* Reorder timing recommendations
* Reorder quantity recommendations
* Products requiring attention

These features will use transparent business rules based on available StockSense data.

---

## 19. Future Intelligence Features

Future versions may introduce more advanced functionality such as:

* More sophisticated demand forecasting
* Seasonal demand analysis
* Supplier lead-time analysis
* Safety-stock calculations
* Supplier comparison
* Multi-location inventory recommendations
* Automated purchase recommendations
* Barcode and QR-based inventory workflows
* AI-powered inventory assistance
* Machine-learning-based demand forecasting

These features are intentionally outside the initial MVP.

---

## 20. Design Principles

Inventory Intelligence will follow these principles:

### Transparency

Recommendations should be understandable and explainable.

### Data-driven decisions

Recommendations should be based on actual StockSense data.

### No false precision

The system should communicate uncertainty when insufficient data exists.

### Incremental complexity

Start with simple, reliable calculations before introducing advanced forecasting or AI.

### Testability

Business rules should be structured so that calculations and recommendations can be tested independently.

### Actionable information

Intelligence should help the user make a decision rather than simply present additional numbers.

---

## 21. Related Documentation

This page is related to:

* Project Overview
* MVP Scope
* System Architecture
* Database Design
* API Design
* Authentication & Authorization
* Technical Decisions
* Testing Strategy
* Security
* Purchase Orders
* Analytics & Reporting
