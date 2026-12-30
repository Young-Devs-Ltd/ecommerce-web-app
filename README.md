# E-Commerce Web App — A Young Devs Open-Source Learning Project

A full-stack e-commerce web application built with **React (Vite)**, **Node.js (Express)**, and **MySQL**, maintained by [Young Devs Ltd](https://youngdevsofficial.com) as an open-source learning project for students and learners.

Use it to learn how a real online store fits together: a storefront, a REST API, authentication, a relational database, payments, and an admin dashboard — then fork it, break it, improve it, and make it your own.

> **New here?** Start with [Getting started](#getting-started). The recommended setup is completely free and runs on your own computer — no paid cloud account is needed.

---

## What you can learn from this project

- Building a React single-page app with routing, context, and protected routes
- Designing a REST API with Express and organizing it into routes, controllers, and middleware
- Modeling a relational database (users, products, categories, orders, reviews, coupons, wishlists) and querying it with parameterized SQL
- Authentication with JWT, bcrypt password hashing, and Google/Facebook OAuth
- Cart, checkout, and order workflows, including PayPal sandbox payments
- Role-based access control for customers vs. admins
- File uploads, email notifications, and an AI chat assistant integration
- Running the whole stack locally with Docker Compose

## Features

**Storefront**

- Product catalog with categories, search, filtering, sorting, and pagination
- Product detail pages with image galleries and customer reviews
- Shopping cart, wishlist, and coupon codes
- Checkout with PayPal (sandbox) payments and order tracking
- User accounts: register, login, profile, addresses, order history
- Google and Facebook social login
- AI shopping assistant chat (optional, needs a free Gemini API key)
- Dark/light mode and a fully responsive layout

**Admin dashboard**

- Sales statistics and charts
- Product, category, order, user, review, and coupon management
- Inventory and order-status management

**Backend**

- REST API with JWT authentication and role-based authorization
- MySQL database with a ready-made schema and seed data (30+ products)
- Image uploads with Cloudinary (optional), email with Nodemailer (optional)
- Security middleware: Helmet, CORS, rate limiting, and input validation

## Screenshots

| Home | Product page |
|------|--------------|
| ![Home page](screenshots/home.png) | ![Product page](screenshots/product-page.png) |

| Cart | Admin dashboard |
|------|-----------------|
| ![Cart](screenshots/cart.png) | ![Admin dashboard](screenshots/Admin-dashboard.png) |

More screenshots are in the [`screenshots/`](screenshots/) folder.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite, React Router, Axios, Tailwind CSS 4, Framer Motion |
| Backend | Node.js, Express 5, JWT, bcrypt, Passport (Google/Facebook OAuth) |
| Database | MySQL 8 (or MariaDB 10.6+) |
| Payments | PayPal (sandbox for learning) |
| Optional | Gemini AI chat, Cloudinary uploads, Nodemailer email |

---

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer, and npm
- Git
- A MySQL database — see the free options below

### 1. Clone the repository

```bash
git clone https://github.com/Young-Devs-Ltd/ecommerce-web-app.git
cd ecommerce-web-app
```

### 2. Choose a free database

You do **not** need a paid cloud database to learn with this project. Pick whichever option suits you:

| Option | Cost | Notes |
|--------|------|-------|
| **Local MySQL 8** (recommended) | Free | Install from [mysql.com](https://dev.mysql.com/downloads/mysql/). Works offline, no account needed. |
| **Docker MySQL** | Free | If you use Docker, `docker compose up -d db` starts MySQL 8 for you (see [Option B](#option-b-docker-recommended-if-you-have-docker)). |
| **XAMPP / MariaDB** | Free | If you already use XAMPP, start its MySQL (MariaDB) service and use it instead. Default user is `root` with no password. |
| **Free cloud MySQL** | Free tiers change often | Some providers offer small free MySQL-compatible tiers. Always check the provider's current pricing and limits before signing up, and note that some cloud databases require SSL connections, which may need extra configuration. For learning, a local database is simpler and more reliable. |

> Earlier versions of this README suggested a specific free cloud database that is no longer offered on a free plan, so those instructions have been removed. Local and Docker setups above are the supported free paths.

### 3. Set up the backend

```bash
cd server
npm install
cp .env.example .env
```

Open `server/.env` and set at least your database connection and a JWT secret:

```env
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=ecommerce_db
JWT_SECRET=change_this_to_a_long_random_string
CLIENT_URL=http://localhost:5173
```

Everything else in `.env.example` (Google/Facebook OAuth, PayPal, Gemini, Cloudinary, email) is **optional** — the store runs without those keys, those specific features just stay disabled until you add your own free/sandbox keys.

Create and seed the database:

```bash
npm run db:setup
```

This creates the `ecommerce_db` database, all tables, and sample data (categories, 30+ products, coupons, and demo users).

Start the API:

```bash
npm run dev
```

The API runs at `http://localhost:5000` (health check: `http://localhost:5000/api/health`).

### 4. Set up the frontend

In a second terminal:

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:5173` in your browser.

### 5. Log in with the demo accounts

The seed data creates two demo accounts for local learning:

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@store.com` | `Admin@123` |
| Customer | `john@example.com` | `Customer@123` |

> ⚠️ These are public demo credentials for **local learning only**. Never deploy this app publicly with them — change or remove the seeded users first.

---

## Option B: Docker (recommended if you have Docker)

Run the frontend, backend, and MySQL together:

```bash
docker compose up --build
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000`
- MySQL: `localhost:3307` (user `root`, password `rootpassword`, database `ecommerce_db`)

Then load the sample data once:

```bash
docker compose exec server npm run db:setup
```

Stop everything with `docker compose down` (add `-v` to also delete the database volume).

## Project structure

```text
ecommerce-web-app/
├── client/            # React frontend (Vite + Tailwind CSS)
│   └── src/           # Pages, components, context, services
├── server/            # Node.js + Express API
│   ├── src/           # Routes, controllers, middleware, config
│   └── database/      # schema.sql and seed.sql
├── screenshots/       # Screenshots used in this README
└── docker-compose.yml # Full stack with Docker
```

## Optional integrations

All of these are free or sandbox-based and entirely optional:

- **PayPal sandbox** — create a free developer account at [developer.paypal.com](https://developer.paypal.com/) and add the sandbox client ID/secret to enable checkout payments.
- **Google / Facebook login** — create free OAuth apps and add the client IDs/secrets.
- **Gemini AI chat** — get a free API key from [Google AI Studio](https://aistudio.google.com/) to enable the shopping assistant. See [`AI_FEATURES.md`](AI_FEATURES.md).
- **Cloudinary** — free tier for product image uploads.
- **Email** — any SMTP account works for order/password emails via Nodemailer.

## Troubleshooting

- **`ER_ACCESS_DENIED_ERROR`** — the `DB_USER`/`DB_PASSWORD` in `server/.env` don't match your MySQL login. Test them by logging in to MySQL manually.
- **`ECONNREFUSED 127.0.0.1:3306`** — MySQL isn't running, or (with Docker) you should use port `3307` from your host machine.
- **Port already in use** — something else is on 5000 or 5173. Change `PORT` in `server/.env` or stop the other process.
- **Frontend loads but products don't** — check the API health endpoint, then confirm you ran `npm run db:setup` and that `VITE_API_URL` in `client/.env` points to the API.

## Contributing

Students and learners are especially welcome — this project exists for learning.

1. Fork the repository and create a branch: `git checkout -b feature/my-improvement`
2. Make your change, and test it locally (frontend and backend).
3. Commit with a clear message, push to your fork, and open a pull request describing what you changed and why.

Good first contributions: fixing typos or unclear docs, improving accessibility, adding tests, translating UI text, or picking an open issue labeled `good first issue`. Please don't commit real API keys, passwords, or `.env` files.

## License

This project is released under the [MIT License](LICENSE) — you are free to use, copy, modify, and share it for learning and beyond, as long as you keep the copyright and license notice. See the [`LICENSE`](LICENSE) file for details.

## About Young Devs Ltd

Young Devs Ltd provides software, websites, and practical technology training for schools, businesses, churches, and organizations.

- Website: https://youngdevsofficial.com
- Email: info@youngdevsofficial.com
- Location: Nyanza, Rwanda
