# Online Store Orders Management System

This is a normalized full-stack backend application designed to handle customers, product catalogs, coupons, and customer orders. Built using **Node.js**, **Express**, and **SQLite** (via `better-sqlite3`).

---

## Features

1. **Database Integration**: Portable SQLite database, automatically initialized on application start.
2. **Normalized Database Schema (3NF)**: Structured into 5 distinct tables (`customers`, `products`, `coupons`, `orders`, and `order_items`) to eliminate redundancy.
3. **Prepared SQL Statements**: Standard parameter bindings (`?`) ensure robust protection against SQL Injection.
4. **Relational Constraints**: Uses Primary Keys, Foreign Keys (with `ON DELETE CASCADE` and `ON DELETE SET NULL`), and strict domain values using `CHECK` constraints.
5. **ACID Transactions**: Order placement executes inside database transaction functions to guarantee data consistency.
6. **Input Validation**: Custom express-validator middleware validates and sanitizes all input endpoints.
7. **Production Hardening**: Rate limiting (`express-rate-limit`) and security headers (`helmet`) are configured out of the box.

---

## Database Schema (3NF)

```
  +-------------+          +-------------+          +-------------+
  |  customers  |          |   orders    |          |   coupons   |
  +-------------+          +-------------+          +-------------+
  | customer_id |<--+      | order_id    |<--+      | coupon_id   |<--+
  | name        |   +------| customer_id |   |      | code        |   |
  | email       |          | coupon_id   |---+      | discount %  |---+
  | address     |          | order_date  |          | is_active   |
  +-------------+          | status      |          +-------------+
                           | tracking_no |
                           | total_price |
                           +-------------+
                                  ^
                                  |
                           +-------------+          +-------------+
                           | order_items |          |  products   |
                           +-------------+          +-------------+
                           | item_id     |          | product_id  |<--+
                           | order_id    |          | name        |   |
                           | product_id  |--------->| unit_price  |---+
                           | quantity    |          +-------------+
                           | unit_price  |
                           +-------------+
```

### Table Explanations
1. **`customers`**: Stores unique customer details.
2. **`products`**: Maintains the catalog of available products and prices.
3. **`coupons`**: Contains active and inactive coupons with percentage discounts.
4. **`orders`**: Tracks individual orders. Employs foreign key relations to link to the customer and the applied coupon.
5. **`order_items`**: Manages line items for an order, solving the many-to-many relationship between orders and products. It tracks `unit_price_at_purchase` to prevent past order pricing from changing if product prices are updated.

---

## Setup & Running

### Prerequisites
- Node.js installed (v18+ recommended)

### 1. Install Dependencies
```bash
npm install
```

### 2. Start the Server
- Run in Development mode (with nodemon reload):
  ```bash
  npm run dev
  ```
- Run in Production mode:
  ```bash
  npm start
  ```

---

## REST API Endpoints

### 1. Customers API (`/api/customers`)
- **`GET /`**: List all customers
- **`GET /:id`**: Fetch customer details by ID
- **`POST /`**: Create a new customer
  - Payload: `{ "name": "Alice", "email": "alice@gmail.com", "shipping_address": "123 St" }`
- **`PUT /:id`**: Update customer details
- **`DELETE /:id`**: Delete a customer (cascades and deletes all customer's orders)

### 2. Products API (`/api/products`)
- **`GET /`**: List product catalog
- **`GET /:id`**: Fetch product details by ID
- **`POST /`**: Create a product
  - Payload: `{ "name": "Gaming Keyboard", "unit_price": 89.99 }`
- **`PUT /:id`**: Update product name or price
- **`DELETE /:id`**: Delete a product (fails if the product has been ordered to protect transaction history)

### 3. Coupons API (`/api/coupons`)
- **`GET /`**: List all coupons
- **`POST /`**: Create a coupon
  - Payload: `{ "code": "SUPER50", "discount_percent": 50, "is_active": true }`
- **`PUT /:id`**: Update coupon details (e.g. deactivate it)
- **`DELETE /:id`**: Remove a coupon

### 4. Orders API (`/api/orders`)
- **`GET /`**: List all orders. Supports query parameters `?status=pending` and `?customer_id=1`
- **`GET /:id`**: Fetch order details including full ordered item items list
- **`POST /`**: Place a new order (runs inside a database Transaction)
  - Payload:
    ```json
    {
      "customer_id": 1,
      "coupon_code": "SAVE10",
      "payment_method": "card",
      "referral_source": "Google Ads",
      "items": [
        { "product_id": 1, "quantity": 1 },
        { "product_id": 3, "quantity": 2 }
      ]
    }
    ```
- **`PUT /:id`**: Update order status or tracking details
  - Payload: `{ "order_status": "shipped", "tracking_number": "TRK987654321" }`
- **`DELETE /:id`**: Cancel/delete an order

---

## Verification & Testing Examples

You can test the application using `curl` or Postman:

### Place a New Order
```bash
curl -X POST http://localhost:3000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 1,
    "coupon_code": "SAVE10",
    "payment_method": "card",
    "referral_source": "Google Search",
    "items": [
      { "product_id": 1, "quantity": 1 },
      { "product_id": 3, "quantity": 2 }
    ]
  }'
```

### Try Invalid Order Input (SQL Injection Protection & Schema Integrity Validation)
```bash
curl -X POST http://localhost:3000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "1 OR 1=1",
    "payment_method": "invalid_method",
    "items": []
  }'
```
*Response returns custom express validation error details highlighting input criteria.*
