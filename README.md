# E-Commerce Web App — Young Devs Open-Source Learning Project

A full-stack e-commerce web application built with **React (Vite)**, **Node.js (Express)**, and **MySQL**, shared by [Young Devs Ltd](https://youngdevsofficial.com) as an open-source learning project for students and learners.

Study how the existing storefront, REST API, authentication, database, payments, and admin dashboard work together, then fork the project and improve it.

## Existing features

- Product catalog with categories, search, filtering, sorting, and pagination
- Product pages with image galleries and customer reviews
- Shopping cart, wishlist, and coupon codes
- Checkout with PayPal payments and order tracking
- User accounts, profile, addresses, and order history
- Google and Facebook social login (requires your own OAuth credentials)
- Gemini AI shopping assistant (requires your own API key; see [`AI_FEATURES.md`](AI_FEATURES.md))
- Dark/light mode and responsive layout
- Admin dashboard for products, categories, orders, users, reviews, coupons, inventory, and sales statistics
- JWT authentication, bcrypt password hashing, and role-based authorization
- Optional Cloudinary image uploads and Nodemailer email (require your own credentials)

## Screenshots

| Home | Product page |
|------|--------------|
| ![Home page](screenshots/home.png) | ![Product page](screenshots/product-page.png) |

| Cart | Admin dashboard |
|------|-----------------|
| ![Cart](screenshots/cart.png) | ![Admin dashboard](screenshots/Admin-dashboard.png) |

More screenshots are in the [`screenshots/`](screenshots/) folder.

## Tech stack used in this project

| Layer | Technology |
|-------|------------|
| Frontend | React, Vite, React Router, Axios, Tailwind CSS, Framer Motion |
| Backend | Node.js, Express, JWT, bcrypt, Passport |
| Database | MySQL |
| Payments | PayPal |
| Optional integrations | Gemini AI, Cloudinary, Nodemailer |

## Getting started

### Prerequisites

- Node.js 18 or newer and npm
- Git
- A MySQL database (options below)

### 1. Clone the repository

```bash
git clone https://github.com/Young-Devs-Ltd/ecommerce-web-app.git
cd ecommerce-web-app
```

### 2. Database options

> **Note on Aiven:** Earlier setup instructions referred to Aiven's free MySQL service. That free option has ended, so do not rely on it for a new setup.

The alternatives below are options learners can use. They are **alternatives, not services this project claims to currently use** — check each provider's current plans, limits, and connection requirements before choosing:

- **Local MySQL (recommended for learning)** — install MySQL on your own computer and run the database locally. No cloud account is needed.
- **TiDB Cloud** — a MySQL-compatible cloud database option. Check its current free-tier terms; cloud connections may use a different port and may require SSL configuration.
- **Namecheap hosting MySQL** — if you already have Namecheap hosting with MySQL, you can create a database there. Remote database access may need to be enabled in your hosting settings, and this is not a free standalone database.
- **Docker MySQL (included in this repo)** — the existing `docker-compose.yml` starts MySQL 8 together with the app; see the Docker section below.

### 3. Set up the backend

```bash
cd server
npm install
cp .env.example .env
```

Edit `server/.env` using the variables already defined in [`server/.env.example`](server/.env.example). The database values in that file are:

```env
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=samuel_store
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d
```

Set `DB_PASSWORD` to your own MySQL password and replace `JWT_SECRET` with your own long random value. The other variables in `.env.example` are for the optional Google/Facebook, PayPal, Cloudinary, email, and Gemini integrations.

Create and seed the database, then start the API:

```bash
npm run db:setup
npm run dev
```

The API health check is at `http://localhost:5000/api/health`.

### 4. Set up the frontend

In a second terminal:

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:5173`.

### 5. Demo accounts from the seed data

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@store.com` | `Admin@123` |
| Customer | `john@example.com` | `Customer@123` |

These seeded accounts are for local learning only. Change or remove them before any public deployment.

## Docker

The repository includes `docker-compose.yml` for the client, server, and MySQL:

```bash
docker compose up --build
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000`
- MySQL from your computer: `localhost:3307`, database `ecommerce_db`

Load the sample data once:

```bash
docker compose exec server npm run db:setup
```

Stop with `docker compose down`.

## Project structure

```text
ecommerce-web-app/
├── client/            # React frontend
├── server/            # Node.js and Express API
│   └── database/      # schema.sql and seed.sql
├── screenshots/       # Screenshots used in this README
├── AI_FEATURES.md     # Existing Gemini AI feature notes
└── docker-compose.yml # Client, server, and MySQL services
```

## Contributing

Students and learners are welcome to contribute.

1. Fork the repository.
2. Create a branch for your change.
3. Test your change locally.
4. Open a pull request explaining what you changed and why.

Please do not commit real API keys, passwords, or `.env` files.

## License

This project is released under the [MIT License](LICENSE). See the [`LICENSE`](LICENSE) file for details.

## About Young Devs Ltd

Young Devs Ltd provides software, websites, e-commerce, school management, mobile apps, custom software, digital marketing, and practical technology training, with a focus on Liberia and Rwanda.

- Website: https://youngdevsofficial.com
- Email: info@youngdevsofficial.com
- Location: Nyanza, Rwanda
