# Tamamsoft API Documentation

## Base URL
```
http://localhost:3000/api/v1
```

---

## Authentication

### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "admin@tamamsoft.com",
  "password": "admin123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "1",
      "name": "أحمد محمد",
      "email": "admin@tamamsoft.com",
      "role": "admin"
    }
  },
  "message": "تسجيل الدخول ناجح"
}
```

---

## Products API

### Get All Products
```http
GET /products?search=laptop&category=electronics
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "1",
      "name": "لابتوب HP ProBook",
      "barcode": "1234567890",
      "cost": 350,
      "price": 450,
      "stock": 15,
      "category": "إلكترونيات"
    }
  ],
  "meta": {
    "total": 5
  }
}
```

### Get Product by ID
```http
GET /products/:id
```

### Create Product
```http
POST /products
Content-Type: application/json

{
  "name": "منتج جديد",
  "barcode": "123456",
  "cost": 100,
  "price": 150,
  "stock": 50,
  "category": "إلكترونيات"
}
```

### Update Product
```http
PUT /products/:id
Content-Type: application/json

{
  "name": "منتج محدث",
  "price": 200
}
```

### Delete Product
```http
DELETE /products/:id
```

---

## Invoices API

### Get All Invoices
```http
GET /invoices?status=paid&dateFrom=2024-01-01&dateTo=2024-01-31
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "1",
      "number": "INV-001",
      "customer": "شركة الأفق",
      "total": 1250,
      "status": "paid",
      "date": "2024-01-15",
      "items": []
    }
  ],
  "meta": {
    "total": 5
  }
}
```

### Get Invoice by ID
```http
GET /invoices/:id
```

### Create Invoice
```http
POST /invoices
Content-Type: application/json

{
  "customer": "اسم العميل",
  "total": 500,
  "items": [
    {
      "productId": "1",
      "productName": "منتج 1",
      "quantity": 2,
      "price": 250
    }
  ]
}
```

### Update Invoice Status
```http
PUT /invoices/:id/status
Content-Type: application/json

{
  "status": "paid"
}
```

### Delete Invoice
```http
DELETE /invoices/:id
```

---

## Customers API

### Get All Customers
```http
GET /customers?search=شركة
```

### Get Customer by ID
```http
GET /customers/:id
```

### Create Customer
```http
POST /customers
Content-Type: application/json

{
  "name": "اسم العميل",
  "email": "email@example.com",
  "phone": "+967777123456",
  "address": "العنوان"
}
```

### Update Customer
```http
PUT /customers/:id
Content-Type: application/json

{
  "name": "اسم محدث",
  "phone": "+967777654321"
}
```

### Delete Customer
```http
DELETE /customers/:id
```

---

## Accounting API

### Get Accounts
```http
GET /accounting/accounts
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "1000",
      "code": "1000",
      "name": "الصندوق",
      "type": "asset",
      "balance": 15000
    }
  ]
}
```

### Get Journal Entries
```http
GET /accounting/journal-entries
```

### Get Trial Balance
```http
GET /accounting/trial-balance
```

**Response:**
```json
{
  "success": true,
  "data": {
    "assets": 68500,
    "liabilities": 14500,
    "equity": 50000,
    "income": 12450,
    "expense": 8900,
    "netProfit": 3550
  }
}
```

### Create Journal Entry
```http
POST /accounting/journal-entry
Content-Type: application/json

{
  "description": "وصف القيد",
  "debit": 1000,
  "credit": 1000
}
```

---

## Dashboard API

### Get Summary
```http
GET /dashboard/summary
```

**Response:**
```json
{
  "success": true,
  "data": {
    "sales": 12450,
    "profit": 3200,
    "lowStock": 18,
    "invoices": 24,
    "customers": 124,
    "products": 56
  }
}
```

### Get Sales Trend
```http
GET /dashboard/sales-trend
```

### Get Low Stock Products
```http
GET /dashboard/low-stock
```

### Get Recent Invoices
```http
GET /dashboard/recent-invoices
```

---

## POS API

### Open Session
```http
POST /pos/session/open
Content-Type: application/json

{
  "cashierId": "1",
  "openingAmount": 1000
}
```

### Close Session
```http
POST /pos/session/close
Content-Type: application/json

{
  "sessionId": "SESSION-123",
  "closingAmount": 2500
}
```

### Get Current Session
```http
GET /pos/session/current
Content-Type: application/json

{
  "cashierId": "1"
}
```

### Create Transaction
```http
POST /pos/transaction
Content-Type: application/json

{
  "sessionId": "SESSION-123",
  "items": [
    {
      "productId": "1",
      "productName": "منتج 1",
      "quantity": 2,
      "price": 100,
      "total": 200
    }
  ],
  "total": 200,
  "paymentMethod": "cash"
}
```

### Get Today Transactions
```http
GET /pos/today
```

---

## Response Format

All API responses follow this format:

```json
{
  "success": true/false,
  "data": {},
  "message": "Optional message",
  "errors": "Optional error message",
  "meta": {
    "total": 0,
    "page": 1,
    "limit": 25
  }
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "errors": "Invalid input data"
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "errors": "Invalid credentials"
}
```

### 404 Not Found
```json
{
  "success": false,
  "errors": "Resource not found"
}
```

---

## Authentication

Use Bearer Token in the Authorization header:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Rate Limiting

- Max 100 requests per minute per IP
- Max 1000 requests per hour per IP

---

## Support

For API support, contact: api@tamamsoft.com
