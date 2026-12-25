# MERN E-Commerce Store

A full-stack e-commerce web application built with MongoDB, Express, React, and Node.js (MERN), featuring product browsing and filtering, shopping cart, PayPal checkout, user authentication, and an admin dashboard.

---

## Features and Functionality

### Customer Features
- **Authentication & Profile:** Register, log in, log out (JWT stored in HTTP-only cookies), and view or update user profile.
- **Product Discovery:** Browse featured, top-rated, and new products on the Home page, or filter products by category and price on the Shop page.
- **Product Details & Reviews:** View product details, stock availability, and submit ratings and reviews.
- **Favorites & Cart:** Save favorite products and manage item quantities in the shopping cart.
- **Checkout & Orders:** Enter shipping details, place orders, view order history/status, and complete payments via PayPal.

### Admin Features
- **Admin Dashboard:** View total orders, total sales, and sales-by-date analytics charts.
- **Product Management:** Create, update, delete, and list products with image uploads (`jpeg`, `jpg`, `png`, `webp`).
- **Category Management:** Create, update, and delete product categories.
- **Order Management:** View all customer orders and mark orders as delivered.
- **User Management:** View, update, and delete user accounts.

---

## Technologies Used

- **Backend:** Node.js, Express, MongoDB, Mongoose, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `cookie-parser`, `multer`, `express-formidable`, `dotenv`, `cors`, `express-async-handler`
- **Frontend:** React 18, Vite, Redux Toolkit (`@reduxjs/toolkit`), React Router v6, Tailwind CSS, Flowbite, `@paypal/react-paypal-js`, ApexCharts (`react-apexcharts`), React Slick (`react-slick` / `slick-carousel`), React Toastify, React Icons, Moment.js
- **Tooling:** Nodemon, Concurrently, ESLint, PostCSS

---

## Application Architecture

The application follows a decoupled client-server architecture:

```mermaid
flowchart LR
    Client["React + Vite Frontend (Redux Toolkit / RTK Query)"]
    Proxy["Vite Dev Proxy (/api, /uploads)"]
    Server["Express REST API (Node.js)"]
    Auth["JWT Cookie Auth & Admin Middleware"]
    Upload["Multer Disk Storage (/uploads)"]
    DB["MongoDB (Mongoose Models)"]
    PayPal["PayPal Checkout SDK"]

    Client --> Proxy --> Server
    Client --> PayPal
    Server --> Auth
    Server --> Upload
    Server --> DB
```

### Directory Structure

```text
MERN-E-Commerce-Store/
├── backend/
│   ├── config/          # MongoDB connection setup
│   ├── controllers/     # Route handlers (users, categories, products, orders)
│   ├── middlewares/     # JWT auth, admin guard, and ObjectId validation
│   ├── models/          # Mongoose schemas (User, Category, Product, Order)
│   ├── routes/          # Express API route definitions
│   ├── utils/           # Token generation and helpers
│   └── index.js         # Express server entry point
├── frontend/
│   ├── src/
│   │   ├── components/  # Shared UI & route guard components
│   │   ├── pages/       # Auth, Home, Shop, Products, Cart, Orders, User, Admin
│   │   ├── redux/       # Redux store and API slices
│   │   ├── App.jsx
│   │   └── main.jsx     # Client router & PayPal provider
│   ├── index.html
│   ├── tailwind.config.js
│   └── vite.config.js   # Dev proxy for /api and /uploads -> localhost:5000
├── example-env.env      # Sample environment variables
└── package.json         # Root scripts & backend dependencies
```

### API Endpoints

| Prefix | Description |
| --- | --- |
| `/api/users` | User registration, login/logout, profile, and admin user management |
| `/api/category` | Category listing, reading, and admin CRUD |
| `/api/products` | Product listing, filtering, top/new products, reviews, and admin CRUD |
| `/api/upload` | Single image upload (`image` field) |
| `/api/orders` | Order creation, user/admin order queries, sales metrics, payment & delivery status |
| `/api/config/paypal` | Returns `PAYPAL_CLIENT_ID` for the frontend PayPal SDK |

---

## Setup and Installation Instructions

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) (local instance or MongoDB Atlas connection string)
- A PayPal Developer Client ID (for PayPal checkout)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd MERN-E-Commerce-Store
   ```

2. **Install root/backend dependencies:**
   ```bash
   npm install
   ```

3. **Install frontend dependencies:**
   ```bash
   npm install --prefix frontend
   ```

4. **Configure environment variables:**
   Create a `.env` file in the project root (using `example-env.env` as a reference):
   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/huxnStore
   JWT_SECRET=your_jwt_secret
   PAYPAL_CLIENT_ID=your_paypal_client_id
   ```

5. **Create the uploads directory:**
   Product images are stored in `uploads/` at the project root and served from `/uploads`:
   ```bash
   mkdir -p uploads
   ```

---

## Instructions to Run the Application

- **Run both backend and frontend concurrently (development):**
  ```bash
  npm run dev
  ```
- **Run backend only** (default port `5000`):
  ```bash
  npm run backend
  ```
- **Run frontend only** (Vite dev server, proxies `/api/` and `/uploads/` to `http://localhost:5000`):
  ```bash
  npm run frontend
  ```

### Additional Frontend Scripts

Run from `frontend/`:
- `npm run build` — Build the frontend for production
- `npm run lint` — Run ESLint
- `npm run preview` — Preview the production build locally

---

## Screenshots / Demonstration

![MERN E-Commerce Store Preview](./thumb.png)

---

## AI Development Experience (Code0)

Code0 was used as an AI coding assistant throughout the development lifecycle to accelerate implementation, debug full-stack integration issues, and standardize project documentation.

### Specific Tasks Assisted by Code0
1. **Backend Route & Middleware Review:** Verified Express route protection (`authenticate` and `authorizeAdmin` middlewares) and controller structure across `userRoutes.js`, `productRoutes.js`, `categoryRoutes.js`, and `orderRoutes.js`.
2. **Environment & Proxy Configuration:** Configured `.env` variables (`PORT`, `MONGO_URI`, `JWT_SECRET`, `PAYPAL_CLIENT_ID`) and verified the Vite dev proxy (`/api/` and `/uploads/` forwarding to `http://localhost:5000`).
3. **Frontend Routing & State Structure:** Mapped out protected customer routes (`/profile`, `/shipping`, `/placeorder`, `/order/:id`) and admin routes (`/admin/dashboard`, `/admin/productlist`, `/admin/orderlist`, `/admin/userlist`) alongside Redux Toolkit state slices.
4. **Documentation & Architecture Generation:** Generated this `README.md`, including the Mermaid architecture diagram, API endpoint reference table, and setup instructions directly from the codebase.

---

