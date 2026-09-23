<html>
<body>
<!--StartFragment--><html><head></head><body><h1>StockSense — Database Design</h1><h2>1. Purpose</h2><p>This document describes the initial database design for StockSense.</p><p>The database will store the information required to manage:</p><ul><li><p>users</p></li><li><p>businesses</p></li><li><p>products</p></li><li><p>categories</p></li><li><p>suppliers</p></li><li><p>inventory</p></li><li><p>stock movements</p></li><li><p>sales</p></li><li><p>alerts</p></li><li><p>purchase orders</p></li></ul><p>The database will use PostgreSQL as the primary relational database.</p><p>The design is based on the requirements identified in the StockSense MVP Scope and User Stories.</p><hr><h2>2. Database Design Goals</h2><p>The database should:</p><ul><li><p>maintain accurate inventory information</p></li><li><p>preserve stock movement history</p></li><li><p>represent relationships between business entities</p></li><li><p>prevent unauthorized cross-business data access</p></li><li><p>maintain data consistency</p></li><li><p>support sales and inventory transactions</p></li><li><p>support inventory intelligence calculations</p></li><li><p>support future expansion</p></li><li><p>avoid unnecessary duplication of data</p></li></ul><hr><h2>3. Core Entities</h2><p>The initial database will contain the following entities:</p><ol><li><p>Users</p></li><li><p>Businesses</p></li><li><p>Categories</p></li><li><p>Products</p></li><li><p>Suppliers</p></li><li><p>Inventory</p></li><li><p>Stock Movements</p></li><li><p>Sales</p></li><li><p>Sale Items</p></li><li><p>Alerts</p></li><li><p>Purchase Orders</p></li><li><p>Purchase Order Items</p></li></ol><hr><h1>4. Users</h1><p>The <code inline="">users</code> table stores StockSense account information.</p><h3>Purpose</h3><p>Stores information required to identify and authenticate StockSense users.</p><h3>Initial fields</h3>
Field | Purpose
-- | --
id | Unique user identifier
name | User's name
email | User's email address
password_hash | Securely stored password hash
created_at | Account creation timestamp
updated_at | Last update timestamp

<hr><h1>19. Primary Keys</h1><p>Each major entity will have a primary key.</p><p>Examples:</p><pre><code class="language-text">users.id
businesses.id
categories.id
products.id
suppliers.id
inventory.id
stock_movements.id
sales.id
sale_items.id
alerts.id
purchase_orders.id
purchase_order_items.id
</code></pre><p>Primary keys uniquely identify individual records.</p><hr><h1>20. Foreign Keys</h1><p>Foreign keys will connect related entities.</p><p>Examples:</p><pre><code class="language-text">products.business_id
products.category_id

inventory.product_id

stock_movements.product_id
stock_movements.sale_id
stock_movements.purchase_order_id

sales.business_id

sale_items.sale_id
sale_items.product_id

suppliers.business_id

alerts.business_id
alerts.product_id

purchase_orders.business_id
purchase_orders.supplier_id

purchase_order_items.purchase_order_id
purchase_order_items.product_id
</code></pre><p>Foreign key constraints should prevent invalid relationships.</p><hr><h1>21. Data Integrity</h1><p>The database should enforce important rules wherever appropriate.</p><p>Examples include:</p><ul><li><p>product SKU must be unique within a business</p></li><li><p>product prices cannot be negative</p></li><li><p>inventory quantity cannot be negative</p></li><li><p>sale item quantity must be greater than zero</p></li><li><p>purchase order quantities must be greater than zero</p></li><li><p>required relationships must reference existing records</p></li><li><p>sale items must belong to valid sales</p></li><li><p>products must belong to the appropriate business</p></li><li><p>suppliers must belong to the appropriate business</p></li></ul><p>Some rules will be enforced at both the application and database levels where appropriate.</p><hr><h1>22. Inventory Consistency</h1><p>Inventory changes should be handled carefully because inventory is affected by multiple operations.</p><p>Examples include:</p><ul><li><p>recording a sale</p></li><li><p>manually adjusting stock</p></li><li><p>receiving a purchase order</p></li></ul><p>When an operation affects multiple related records, the backend should use a database transaction.</p><p>Example:</p><pre><code class="language-text">Record Sale
    │
    ├── Create Sale
    ├── Create Sale Items
    ├── Update Inventory
    └── Create Stock Movement
</code></pre><p>Either the complete operation succeeds or the database rolls back the related changes.</p><hr><h1>23. Soft Deletion</h1><p>Products and suppliers may use soft deletion rather than immediately deleting database records.</p><p>For example:</p><pre><code class="language-text">is_active = true
is_active = false
</code></pre><p>This allows historical records such as sales and stock movements to remain intact.</p><p>An inactive product or supplier can be hidden from active lists without destroying historical data.</p><hr><h1>24. Historical Data</h1><p>Historical information should remain accurate even when current product information changes.</p><p>For example, if a product's selling price changes:</p><pre><code class="language-text">Current Product Price:
R120
</code></pre><p>A previous sale may have been recorded at:</p><pre><code class="language-text">Historical Sale Price:
R100
</code></pre><p>The sale item stores the historical <code inline="">unit_price</code> so that past transactions remain accurate.</p><hr><h1>25. Inventory Value</h1><p>StockSense will calculate current inventory value using:</p><pre><code class="language-text">Inventory Value = Cost Price × Current Quantity
</code></pre><p>For example:</p><pre><code class="language-text">Cost Price = R50
Current Quantity = 20

Inventory Value = R50 × 20
                 = R1,000
</code></pre><p>This calculation can be used by the dashboard and analytics features.</p><hr><h1>26. Inventory Intelligence Data</h1><p>Inventory intelligence will use information from multiple entities.</p><p>For example, estimated days until stockout may use:</p><pre><code class="language-text">Current Inventory
        +
Historical Sales
        +
Time Period
        ↓
Sales Velocity
        ↓
Estimated Days Until Stockout
</code></pre><p>Reorder recommendations may use:</p><pre><code class="language-text">Current Stock
+
Reorder Level
+
Sales History
        ↓
Reorder Recommendation
</code></pre><p>The exact formulas and business rules will be documented separately in the Inventory Intelligence documentation.</p><hr><h1>27. Database Design Principles</h1><p>StockSense database design will follow these principles:</p><h3>Data integrity</h3><p>Related records should remain valid and consistent.</p><h3>Traceability</h3><p>Important inventory changes should be recorded rather than silently overwriting history.</p><h3>Minimal duplication</h3><p>The same information should not unnecessarily be stored in multiple places.</p><h3>Historical accuracy</h3><p>Historical sales and inventory information should remain meaningful even when current product information changes.</p><h3>Business isolation</h3><p>Data must remain associated with the correct business.</p><h3>Scalability</h3><p>The design should allow future features without requiring unnecessary restructuring.</p><h3>Simplicity</h3><p>The MVP database should avoid unnecessary complexity while still supporting the application's core workflows.</p><hr><h1>28. Future Database Extensions</h1><p>The database may later be extended to support:</p><ul><li><p>staff users</p></li><li><p>role-based permissions</p></li><li><p>multiple locations</p></li><li><p>product-supplier relationships</p></li><li><p>supplier pricing</p></li><li><p>supplier lead times</p></li><li><p>barcode/QR codes</p></li><li><p>advanced forecasting</p></li><li><p>notifications</p></li><li><p>additional analytics</p></li><li><p>AI-assisted inventory recommendations</p></li></ul><p>These features are outside the initial MVP database scope unless they become necessary during development.</p><hr><h1>29. Next Step</h1><p>The database design provides the conceptual structure for StockSense.</p><p>The next stage is to translate this design into a more precise database specification, including:</p><ul><li><p>exact column data types</p></li><li><p>constraints</p></li><li><p>indexes</p></li><li><p>nullable vs required fields</p></li><li><p>unique constraints</p></li><li><p>foreign-key behavior</p></li><li><p>timestamps</p></li><li><p>enum/value decisions</p></li></ul><p>This detailed specification will guide the eventual PostgreSQL implementation.</p></body></html><!--EndFragment-->
</body>
</html>