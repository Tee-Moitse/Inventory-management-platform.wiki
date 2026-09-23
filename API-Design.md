<html>
<body>
<!--StartFragment--><html><head></head><body><h1>StockSense — API Design</h1><h2>1. Purpose</h2><p>This document defines the initial API design for StockSense.</p><p>The API provides communication between the React frontend and the Node.js/Express backend.</p><p>The API will allow the frontend to:</p><ul><li><p>authenticate users</p></li><li><p>manage business information</p></li><li><p>manage products</p></li><li><p>manage inventory</p></li><li><p>record sales</p></li><li><p>manage suppliers</p></li><li><p>view alerts</p></li><li><p>manage purchase orders</p></li><li><p>retrieve dashboard and analytics information</p></li></ul><p>The API will communicate using HTTP and JSON.</p><hr><h1>2. API Architecture</h1><p>StockSense will use a REST-style API.</p><p>The communication flow is:</p><pre><code class="language-text">React Frontend
      │
      │ HTTP Request
      ▼
Express API
      │
      │ Business Logic
      ▼
PostgreSQL
      │
      │ Data
      ▼
Express API
      │
      │ JSON Response
      ▼
React Frontend
</code></pre><p>The frontend will not communicate directly with PostgreSQL.</p><p>All database operations will be performed by the backend.</p><hr><h1>3. Base API URL</h1><p>During local development, the API may use a base URL such as:</p><pre><code class="language-text">http://localhost:3000/api
</code></pre><p>The production API URL will be defined during deployment.</p><p>The <code inline="">/api</code> prefix will distinguish API routes from other server resources.</p><hr><h1>4. HTTP Methods</h1><p>StockSense will use standard HTTP methods.</p>
Method | Purpose
-- | --
GET | Retrieve data
POST | Create a resource or perform an operation
PATCH | Partially update an existing resource
DELETE | Remove or deactivate a resource

<p>The exact status-code conventions may be refined during implementation.</p><hr><h1>6. JSON</h1><p>The API will use JSON for request and response bodies.</p><p>Example request:</p><pre><code class="language-json">{
  "name": "Wireless Mouse",
  "sku": "WM-001",
  "categoryId": 3,
  "description": "Wireless computer mouse",
  "costPrice": 150,
  "sellingPrice": 250,
  "reorderLevel": 10
}
</code></pre><p>Example response:</p><pre><code class="language-json">{
  "id": 15,
  "name": "Wireless Mouse",
  "sku": "WM-001",
  "categoryId": 3,
  "costPrice": 150,
  "sellingPrice": 250,
  "reorderLevel": 10
}
</code></pre><p>The exact response structure will be finalized during implementation.</p><hr><h1>7. Authentication API</h1><h2>Register</h2><pre><code class="language-text">POST /api/auth/register
</code></pre><p>Creates a new StockSense account.</p><h3>Request</h3><pre><code class="language-json">{
  "name": "Example User",
  "email": "user@example.com",
  "password": "secure-password"
}
</code></pre><h3>Responsibilities</h3><p>The backend should:</p><ul><li><p>validate required fields</p></li><li><p>validate email format</p></li><li><p>validate password requirements</p></li><li><p>check whether the email already exists</p></li><li><p>securely hash the password</p></li><li><p>create the user</p></li><li><p>return an appropriate response</p></li></ul><hr><h2>Login</h2><pre><code class="language-text">POST /api/auth/login
</code></pre><p>Authenticates a user.</p><h3>Request</h3><pre><code class="language-json">{
  "email": "user@example.com",
  "password": "secure-password"
}
</code></pre><h3>Responsibilities</h3><p>The backend should:</p><ul><li><p>validate credentials</p></li><li><p>authenticate the user</p></li><li><p>establish the appropriate authentication state</p></li><li><p>return an appropriate response</p></li></ul><p>The exact authentication mechanism will be finalized in the Authentication documentation.</p><hr><h2>Logout</h2><pre><code class="language-text">POST /api/auth/logout
</code></pre><p>Logs the authenticated user out of StockSense.</p><hr><h1>8. Business API</h1><h2>Create Business</h2><pre><code class="language-text">POST /api/business
</code></pre><p>Creates a business associated with the authenticated user.</p><h3>Request</h3><pre><code class="language-json">{
  "name": "Example Store",
  "type": "Retail"
}
</code></pre><hr><h2>Get Business</h2><pre><code class="language-text">GET /api/business
</code></pre><p>Returns the business associated with the authenticated user.</p><hr><h2>Update Business</h2><pre><code class="language-text">PATCH /api/business
</code></pre><p>Updates business information.</p><p>Example:</p><pre><code class="language-json">{
  "name": "Updated Store Name",
  "type": "Retail"
}
</code></pre><hr><h1>9. Category API</h1><p>Categories are used to organize products.</p><h2>Get Categories</h2><pre><code class="language-text">GET /api/categories
</code></pre><p>Returns categories belonging to the authenticated user's business.</p><h2>Create Category</h2><pre><code class="language-text">POST /api/categories
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "name": "Electronics"
}
</code></pre><p>Categories may be expanded later with additional management operations if required.</p><hr><h1>10. Product API</h1><h2>Get Products</h2><pre><code class="language-text">GET /api/products
</code></pre><p>Returns products belonging to the authenticated user's business.</p><p>Potential query parameters include:</p><pre><code class="language-text">/api/products?search=mouse
/api/products?category=electronics
/api/products?status=low-stock
</code></pre><p>Multiple filters may eventually be combined.</p><hr><h2>Get Product</h2><pre><code class="language-text">GET /api/products/:id
</code></pre><p>Returns information about a specific product.</p><p>The backend must verify that the product belongs to a business the authenticated user is authorized to access.</p><hr><h2>Create Product</h2><pre><code class="language-text">POST /api/products
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "name": "Wireless Mouse",
  "sku": "WM-001",
  "categoryId": 3,
  "description": "Wireless computer mouse",
  "costPrice": 150,
  "sellingPrice": 250,
  "reorderLevel": 10,
  "initialStock": 25
}
</code></pre><p>The backend should:</p><ol><li><p>validate the request</p></li><li><p>verify the category</p></li><li><p>verify business ownership</p></li><li><p>verify SKU uniqueness</p></li><li><p>create the product</p></li><li><p>create the initial inventory record</p></li><li><p>record the initial stock movement where appropriate</p></li></ol><p>The exact transaction behavior will be defined during implementation.</p><hr><h2>Update Product</h2><pre><code class="language-text">PATCH /api/products/:id
</code></pre><p>Updates product information.</p><p>Possible fields include:</p><ul><li><p>name</p></li><li><p>SKU</p></li><li><p>category</p></li><li><p>description</p></li><li><p>cost price</p></li><li><p>selling price</p></li><li><p>reorder level</p></li></ul><p>Current stock should not be changed through the general product update endpoint.</p><p>Inventory changes should use the inventory API.</p><hr><h2>Remove Product</h2><pre><code class="language-text">DELETE /api/products/:id
</code></pre><p>The implementation may use soft deletion rather than physically deleting the product.</p><p>This allows historical sales and inventory records to remain available.</p><hr><h1>11. Inventory API</h1><h2>Get Inventory</h2><pre><code class="language-text">GET /api/inventory
</code></pre><p>Returns current inventory information.</p><p>The response may include:</p><ul><li><p>product</p></li><li><p>current quantity</p></li><li><p>reorder level</p></li><li><p>stock status</p></li></ul><hr><h2>Get Product Inventory</h2><pre><code class="language-text">GET /api/inventory/:productId
</code></pre><p>Returns inventory information for a specific product.</p><hr><h2>Adjust Inventory</h2><pre><code class="language-text">PATCH /api/inventory/:productId/adjust
</code></pre><p>Adjusts stock outside of a sale or purchase-order receipt.</p><h3>Request</h3><pre><code class="language-json">{
  "quantityChange": 10,
  "reason": "Stock received"
}
</code></pre><p>The backend should:</p><ol><li><p>authenticate the user</p></li><li><p>verify authorization</p></li><li><p>validate the adjustment</p></li><li><p>prevent negative inventory</p></li><li><p>update inventory</p></li><li><p>create a stock movement</p></li><li><p>return the updated inventory</p></li></ol><p>These operations should be performed consistently.</p><hr><h1>12. Stock Movement API</h1><h2>Get Stock Movements</h2><pre><code class="language-text">GET /api/inventory/:productId/movements
</code></pre><p>Returns stock movement history for a product.</p><p>Potential response information includes:</p><pre><code class="language-json">{
  "id": 25,
  "quantityChange": -3,
  "movementType": "SALE",
  "reason": "Sale #1042",
  "createdAt": "2026-09-23T14:30:00Z"
}
</code></pre><p>Movements should normally be returned newest first.</p><hr><h1>13. Sales API</h1><h2>Get Sales</h2><pre><code class="language-text">GET /api/sales
</code></pre><p>Returns sales belonging to the authenticated user's business.</p><p>Potential filters include:</p><pre><code class="language-text">/api/sales?from=2026-09-01&amp;to=2026-09-23
/api/sales?product=15
/api/sales?search=1042
</code></pre><hr><h2>Get Sale</h2><pre><code class="language-text">GET /api/sales/:id
</code></pre><p>Returns the details of a specific sale, including its sale items.</p><hr><h2>Record Sale</h2><pre><code class="language-text">POST /api/sales
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "items": [
    {
      "productId": 15,
      "quantity": 2
    },
    {
      "productId": 21,
      "quantity": 1
    }
  ]
}
</code></pre><p>The backend should:</p><ol><li><p>validate the request</p></li><li><p>verify all products belong to the business</p></li><li><p>verify quantities are valid</p></li><li><p>verify sufficient inventory exists</p></li><li><p>calculate sale totals</p></li><li><p>create the sale</p></li><li><p>create sale items</p></li><li><p>decrease inventory</p></li><li><p>create stock movements</p></li><li><p>commit the transaction</p></li></ol><p>The sale and inventory changes should be handled using a database transaction.</p><p>If the transaction fails, related changes should be rolled back.</p><hr><h1>14. Supplier API</h1><h2>Get Suppliers</h2><pre><code class="language-text">GET /api/suppliers
</code></pre><p>Returns suppliers belonging to the authenticated user's business.</p><hr><h2>Get Supplier</h2><pre><code class="language-text">GET /api/suppliers/:id
</code></pre><p>Returns information about a specific supplier.</p><hr><h2>Create Supplier</h2><pre><code class="language-text">POST /api/suppliers
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "name": "Example Supplier",
  "contactPerson": "Jane Smith",
  "email": "supplier@example.com",
  "phone": "0123456789",
  "address": "Example Address"
}
</code></pre><hr><h2>Update Supplier</h2><pre><code class="language-text">PATCH /api/suppliers/:id
</code></pre><p>Updates supplier information.</p><hr><h2>Remove Supplier</h2><pre><code class="language-text">DELETE /api/suppliers/:id
</code></pre><p>The implementation may use soft deletion so historical purchase-order information remains intact.</p><hr><h1>15. Product-Supplier API</h1><p>The exact implementation will depend on whether StockSense uses a one-to-one primary supplier relationship or supports multiple suppliers.</p><p>Potential endpoints include:</p><pre><code class="language-text">POST   /api/products/:productId/suppliers
GET    /api/products/:productId/suppliers
DELETE /api/products/:productId/suppliers/:supplierId
</code></pre><p>Multiple suppliers may be supported more extensively in a future version.</p><hr><h1>16. Alerts API</h1><h2>Get Alerts</h2><pre><code class="language-text">GET /api/alerts
</code></pre><p>Returns alerts belonging to the authenticated user's business.</p><p>Potential filtering:</p><pre><code class="language-text">/api/alerts?status=unread
/api/alerts?type=low-stock
</code></pre><hr><h2>Mark Alert as Read</h2><pre><code class="language-text">PATCH /api/alerts/:id/read
</code></pre><p>Marks an alert as read.</p><p>The backend must verify that the alert belongs to a business the user is authorized to access.</p><hr><h1>17. Purchase Order API</h1><h2>Get Purchase Orders</h2><pre><code class="language-text">GET /api/purchase-orders
</code></pre><p>Returns purchase orders belonging to the authenticated user's business.</p><hr><h2>Get Purchase Order</h2><pre><code class="language-text">GET /api/purchase-orders/:id
</code></pre><p>Returns purchase order details and its items.</p><hr><h2>Create Purchase Order</h2><pre><code class="language-text">POST /api/purchase-orders
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "supplierId": 8,
  "items": [
    {
      "productId": 15,
      "quantity": 50
    },
    {
      "productId": 21,
      "quantity": 25
    }
  ]
}
</code></pre><p>The backend should verify:</p><ul><li><p>supplier belongs to the business</p></li><li><p>products belong to the business</p></li><li><p>quantities are valid</p></li><li><p>purchase order can be created</p></li></ul><hr><h2>Update Purchase Order Status</h2><pre><code class="language-text">PATCH /api/purchase-orders/:id/status
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "status": "ORDERED"
}
</code></pre><p>The backend should validate whether the requested status transition is allowed.</p><hr><h2>Receive Purchase Order Stock</h2><pre><code class="language-text">PATCH /api/purchase-orders/:id/receive
</code></pre><h3>Request</h3><pre><code class="language-json">{
  "items": [
    {
      "productId": 15,
      "quantityReceived": 30
    }
  ]
}
</code></pre><p>The backend should:</p><ol><li><p>validate the purchase order</p></li><li><p>verify products</p></li><li><p>verify quantities</p></li><li><p>prevent receiving more than ordered</p></li><li><p>update received quantities</p></li><li><p>increase inventory</p></li><li><p>create stock movements</p></li><li><p>update purchase order status where appropriate</p></li></ol><p>These changes should be handled consistently using a database transaction.</p><hr><h1>18. Dashboard API</h1><p>The dashboard may use a dedicated endpoint rather than requiring the frontend to make many separate requests.</p><pre><code class="language-text">GET /api/dashboard
</code></pre><p>Potential response:</p><pre><code class="language-json">{
  "totalProducts": 125,
  "inventoryValue": 45000,
  "lowStockCount": 8,
  "outOfStockCount": 3,
  "recentSales": []
}
</code></pre><p>This allows the backend to prepare dashboard information efficiently.</p><p>The exact response structure will be determined during implementation.</p><hr><h1>19. Inventory Intelligence API</h1><p>StockSense will provide calculated inventory insights.</p><p>Potential endpoint:</p><pre><code class="language-text">GET /api/inventory/insights
</code></pre><p>Potential information includes:</p><ul><li><p>products requiring attention</p></li><li><p>estimated days until stockout</p></li><li><p>reorder recommendations</p></li><li><p>recommended reorder quantities</p></li></ul><p>Example:</p><pre><code class="language-json">{
  "productId": 15,
  "currentStock": 12,
  "estimatedDaysUntilStockout": 4,
  "recommendedReorderQuantity": 50,
  "reason": "Sales velocity indicates that current stock may be insufficient for expected demand."
}
</code></pre><p>The exact calculations will be documented separately.</p><hr><h1>20. Analytics API</h1><p>The analytics API will provide information required by the dashboard and analytics pages.</p><h2>Sales Overview</h2><pre><code class="language-text">GET /api/analytics/sales
</code></pre><p>Potential query parameters:</p><pre><code class="language-text">/api/analytics/sales?from=2026-09-01&amp;to=2026-09-23
</code></pre><p>Potential information:</p><ul><li><p>total sales</p></li><li><p>total sales value</p></li><li><p>selected period</p></li></ul><hr><h2>Top-Selling Products</h2><pre><code class="language-text">GET /api/analytics/top-products
</code></pre><p>Potential query parameters:</p><pre><code class="language-text">/api/analytics/top-products?from=2026-09-01&amp;to=2026-09-23
</code></pre><p>The endpoint may return products ordered by quantity sold.</p><hr><h1>21. Authentication and Protected Routes</h1><p>Most StockSense endpoints will require authentication.</p><p>Example:</p><pre><code class="language-text">Public
│
├── POST /api/auth/register
└── POST /api/auth/login

Protected
│
├── /api/business
├── /api/products
├── /api/inventory
├── /api/sales
├── /api/suppliers
├── /api/alerts
├── /api/purchase-orders
├── /api/dashboard
└── /api/analytics
</code></pre><p>The backend will verify authentication before processing protected requests.</p><hr><h1>22. Authorization</h1><p>Authentication alone is not sufficient.</p><p>The backend must also verify whether the authenticated user is authorized to access the requested resource.</p><p>For example:</p><pre><code class="language-text">GET /api/products/123
</code></pre><p>The backend must not simply retrieve Product 123.</p><p>It must also verify that Product 123 belongs to a business the authenticated user is authorized to access.</p><p>This prevents cross-business data access.</p><hr><h1>23. Validation</h1><p>The API will validate incoming data before performing database operations.</p><p>Validation may include:</p><ul><li><p>required fields</p></li><li><p>data types</p></li><li><p>string length</p></li><li><p>email format</p></li><li><p>positive quantities</p></li><li><p>non-negative prices</p></li><li><p>valid IDs</p></li><li><p>valid status values</p></li><li><p>valid relationships</p></li><li><p>business ownership</p></li></ul><p>Validation should happen at the API boundary before business operations are performed.</p><hr><h1>24. Error Response Format</h1><p>StockSense will aim to use a consistent error response structure.</p><p>Example:</p><pre><code class="language-json">{
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "The requested product could not be found."
  }
}
</code></pre><p>Validation errors may provide additional information:</p><pre><code class="language-json">{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid information.",
    "fields": {
      "sellingPrice": "Selling price must be greater than zero."
    }
  }
}
</code></pre><p>The exact format may be refined during implementation.</p><hr><h1>25. Resource Ownership</h1><p>Every protected resource must be associated with the correct business.</p><p>The backend should use authenticated user information to determine which business data can be accessed.</p><p>The client should not be trusted to provide the business identifier as the source of authorization.</p><p>For example, authorization should not rely solely on:</p><pre><code class="language-json">{
  "businessId": 5
}
</code></pre><p>The backend should determine or verify the user's authorized business context.</p><hr><h1>26. Transactions</h1><p>Certain API operations involve multiple database changes.</p><p>These operations should use database transactions where consistency is required.</p><p>Examples:</p><h3>Recording a sale</h3><pre><code class="language-text">Create Sale
   ↓
Create Sale Items
   ↓
Update Inventory
   ↓
Create Stock Movements
</code></pre><h3>Receiving a purchase order</h3><pre><code class="language-text">Update Purchase Order
   ↓
Update Received Quantities
   ↓
Update Inventory
   ↓
Create Stock Movements
</code></pre><p>If one critical step fails, the related changes should be rolled back.</p><hr><h1>27. API Design Principles</h1><p>StockSense API development will follow these principles:</p><h3>Consistency</h3><p>Similar resources should use consistent endpoint structures and response formats.</p><h3>Security</h3><p>Authentication and authorization must be enforced on protected resources.</p><h3>Validation</h3><p>Incoming data must be validated before processing.</p><h3>Business logic on the backend</h3><p>Important business rules should not rely solely on frontend logic.</p><h3>Data integrity</h3><p>Operations involving multiple related records should maintain database consistency.</p><h3>Clear errors</h3><p>API errors should provide useful information without exposing sensitive implementation details.</p><h3>Resource ownership</h3><p>The backend must ensure users can only access authorized business data.</p><h3>Simplicity</h3><p>The MVP API should remain understandable and avoid unnecessary complexity.</p><hr><h1>28. Future API Extensions</h1><p>Future versions may introduce endpoints for:</p><ul><li><p>staff management</p></li><li><p>permissions</p></li><li><p>multiple locations</p></li><li><p>barcode scanning</p></li><li><p>supplier comparison</p></li><li><p>advanced forecasting</p></li><li><p>AI inventory assistant</p></li><li><p>notifications</p></li><li><p>advanced analytics</p></li></ul><p>These endpoints will be designed when the corresponding features become part of the development scope.</p><hr><h1>29. API Documentation</h1><p>As development progresses, the API will be documented with actual:</p><ul><li><p>endpoint definitions</p></li><li><p>request schemas</p></li><li><p>response schemas</p></li><li><p>authentication requirements</p></li><li><p>status codes</p></li><li><p>validation rules</p></li><li><p>error responses</p></li><li><p>examples</p></li></ul><p>An API documentation tool such as OpenAPI/Swagger may be introduced later.</p><p>The API Design Wiki page represents the architectural plan and may evolve as implementation decisions are made.</p></body></html><!--EndFragment-->
</body>
</html>