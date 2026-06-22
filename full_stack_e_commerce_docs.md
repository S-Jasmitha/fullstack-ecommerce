# ShopModern Full-Stack E-Commerce Documentation

## Tech Stack
- **Frontend:** React.js, Tailwind CSS, React Router, Axios
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Auth:** JWT, bcrypt

## Folder Structure
```text
client/
├── src
│   ├── components/  # Reusable UI (Navbar, Cards, Buttons)
│   ├── pages/       # Screen-level components (Home, Dashboard)
│   ├── layouts/     # Main vs Admin Layouts
│   ├── context/     # Auth & Cart Context providers
│   ├── hooks/       # Custom hooks (useAuth, useCart)
│   ├── services/    # API calling functions
│   └── App.jsx
server/
├── models/         # Mongoose Schemas (User, Product, Order)
├── routes/         # Express API Routes
├── controllers/    # Business logic for routes
├── middleware/     # Auth (JWT) & Error handlers
├── config/         # DB connection & Env vars
└── server.js       # Entry point
```

## API Specification
### Auth
- `POST /api/auth/register`: Create user
- `POST /api/auth/login`: Authenticate user & return JWT

### Products
- `GET /api/products`: Fetch with pagination, search, filter
- `GET /api/products/:id`: Get detail
- `POST /api/products` (Admin): Create product

### Cart & Orders
- `POST /api/orders`: Place new order
- `GET /api/orders/me`: User order history
- `GET /api/orders` (Admin): All orders management

## Setup Instructions
1. **Server:** `cd server && npm install && npm start` (Configure `MONGODB_URI` in `.env`)
2. **Client:** `cd client && npm install && npm start`
3. **Admin:** Access `/admin` with an admin-role user.
