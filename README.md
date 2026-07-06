# Expense Tracker API

A portfolio-ready, fully functional REST API for tracking personal expenses — built with Express.js, MongoDB, and JWT authentication. Built end-to-end using an AI-assisted workflow (architecture → scaffolding → refactoring → tests → docs).

## Features

- User registration & login with JWT authentication
- Full CRUD for expenses, scoped per user
- Filter expenses by category, date range, and amount
- Category management (global + custom per-user categories)
- Spending summary grouped by category with grand total
- Centralized error handling and input validation
- Jest + Supertest test suite covering success and failure paths

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB (Mongoose ODM) |
| Auth | JWT + bcrypt password hashing |
| Testing | Jest + Supertest + mongodb-memory-server |

## Project Structure

```
expense-tracker-api/
├── controllers/       # Business logic
├── models/             # Mongoose schemas
├── routes/             # Express route definitions
├── middleware/          # Auth, validation, error handling
├── config/              # DB connection
├── tests/                # Jest test suites
├── server.js             # App entry point
└── .env.example
```

## Setup Instructions

### 1. Prerequisites
- Node.js 18+
- MongoDB running locally, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/expense-tracker
JWT_SECRET=replace_this_with_a_long_random_secret
JWT_EXPIRES_IN=7d
```

### 4. Run the server
```bash
npm run dev     # with nodemon (auto-restart)
npm start        # production
```
Server runs at `http://localhost:5000`.

### 5. Run tests
```bash
npm test
```

## API Documentation

Base URL: `http://localhost:5000/api`

All expense/category routes require an `Authorization: Bearer <token>` header, obtained from register/login.

### Auth

**POST `/auth/register`**
```json
// Request
{ "name": "Jane Doe", "email": "jane@example.com", "password": "password123" }

// Response 201
{
  "success": true,
  "token": "eyJhbGciOi...",
  "user": { "id": "...", "name": "Jane Doe", "email": "jane@example.com" }
}
```

**POST `/auth/login`**
```json
// Request
{ "email": "jane@example.com", "password": "password123" }

// Response 200
{ "success": true, "token": "eyJhbGciOi...", "user": { "id": "...", "name": "Jane Doe", "email": "jane@example.com" } }
```

### Expenses

| Method | Endpoint | Description |
|---|---|---|
| GET | `/expenses` | List expenses (supports filters below) |
| GET | `/expenses/summary` | Totals grouped by category |
| GET | `/expenses/:id` | Get a single expense |
| POST | `/expenses` | Create an expense |
| PUT | `/expenses/:id` | Update an expense |
| DELETE | `/expenses/:id` | Delete an expense |

**Query filters for `GET /expenses`:** `category`, `from`, `to`, `minAmount`, `maxAmount`
```
GET /api/expenses?category=Food&from=2026-01-01&to=2026-06-30&minAmount=10
```

**POST `/expenses`**
```json
// Request
{ "title": "Groceries", "amount": 45.50, "category": "Food", "notes": "weekly shop" }

// Response 201
{
  "success": true,
  "data": {
    "_id": "665f1a...",
    "user": "665f0b...",
    "title": "Groceries",
    "amount": 45.5,
    "category": "Food",
    "date": "2026-07-03T00:00:00.000Z",
    "notes": "weekly shop"
  }
}
```

**GET `/expenses/summary`**
```json
{
  "success": true,
  "grandTotal": 145.5,
  "byCategory": [
    { "category": "Food", "total": 75.5, "count": 3 },
    { "category": "Transport", "total": 70, "count": 2 }
  ]
}
```

### Categories

| Method | Endpoint | Description |
|---|---|---|
| GET | `/categories` | List global + your custom categories |
| POST | `/categories` | Add a custom category |

```json
// POST /api/categories
{ "name": "Subscriptions", "color": "#f59e0b" }
```

## Error Responses

All errors follow this shape:
```json
{ "success": false, "message": "amount is required and must be a number" }
```

| Status | Meaning |
|---|---|
| 400 | Validation error / bad request |
| 401 | Missing or invalid auth token |
| 404 | Resource not found |
| 500 | Server error |

## License

MIT
