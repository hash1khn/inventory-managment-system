# Inventory & Sales Management System

A full-stack MERN app that lets electronics stores manage device stock, record sales, take card payments and recall receipts.

## Features
- **Store accounts** with email verification (Nodemailer) and JWT authentication
- **Inventory CRUD** for devices: type, brand, model, price and quantity, scoped to each store
- **Sales**: record a sale with customer details and several devices; stock is checked and reduced on each sale
- **Receipts**: auto-incrementing receipt numbers, plus lookup by receipt ID
- **Payments**: Stripe PaymentIntents, with Stripe Elements on the frontend
- Request logging with Morgan

## Tech stack
**Backend:** Node.js, Express, MongoDB/Mongoose, JWT, bcrypt, Stripe, Nodemailer
**Frontend:** React (Vite), React Router, MUI and Ant Design, Axios, Stripe Elements

## API overview
| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `GET /api/auth/verify-email/:token`, `POST /api/auth/login`, `GET /api/auth/logout` |
| Inventory | `POST /api/inventory/add-device`, `GET /api/inventory/get-all-devices`, `GET /api/inventory/get-by-id/:id`, `PUT /api/inventory/update-device/:id`, `DELETE /api/inventory/delete-device/:id` |
| Sales | `POST /api/sales/initiate-sale`, `GET /api/sales/recall-receipt`, `GET /api/sales/:receipt_id` |
| Payment | `POST /api/payment/create-payment-intent` |

## Running locally
```bash
# backend
cd backend
npm install
# create .env with: MONGO_URI, JWT_SECRET, STRIPE_SECRET_KEY, EMAIL_USER, EMAIL_PASS, PORT
npx nodemon server.js

# frontend
cd ../frontend
npm install
npm run dev     # http://localhost:5173
```
