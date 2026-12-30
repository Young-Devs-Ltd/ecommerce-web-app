# E-Commerce Web App: Young Devs Open Source Learning Project

This is a full stack e-commerce web application built with **React (Vite)**, **Node.js (Express)**, and **MySQL**. [Young Devs Ltd](https://youngdevsofficial.com) shares it in public so students and learners can study real code and build on it.

Read the code. Run the store on your computer. Change things and see what happens. That is how you learn.



## What is already in the project

* Product catalog with categories, search, filtering, sorting, and pagination
* Product pages with image galleries and customer reviews
* Shopping cart, wishlist, and coupon codes
* Checkout with PayPal payments and order tracking
* User accounts, profile, addresses, and order history
* Google and Facebook social login. This needs your own OAuth credentials.
* Gemini AI shopping assistant. This needs your own API key. See [`AI_FEATURES.md`](AI_FEATURES.md).
* Dark and light mode with a responsive layout
* Admin dashboard for products, categories, orders, users, reviews, coupons, inventory, and sales statistics
* JWT authentication, bcrypt password hashing, and role based authorization
* Optional Cloudinary image uploads and Nodemailer email. These need your own credentials.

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

### What you need first

* Node.js 18 or newer and npm
* Git
* A MySQL database. Your options are below.

### 1. Clone the repository

```bash
git clone https://github.com/Young-Devs-Ltd/ecommerce-web-app.git
cd ecommerce-web-app
```

### 2. Database options

> **About Aiven:** Older setup instructions mentioned Aiven free MySQL. That free option has ended. Do not plan a new setup around it.

These are options you can use instead. They are alternatives for your own setup. We are not claiming this project currently runs on them. Check current plans, limits, and connection rules before you choose.

* **Local MySQL.** This is our recommendation for learning. Install MySQL on your computer and run the database there. You do not need a cloud account.
* **TiDB Cloud.** This is a MySQL compatible cloud database. Check its current free tier terms. Cloud connections may use a different port and may need SSL settings.
* **Namecheap hosting MySQL.** Use this if you already have Namecheap hosting with MySQL. You may need to turn on remote database access in your hosting settings. It is not a free standalone database.
* **Docker MySQL.** The `docker-compose.yml` file in this repo starts MySQL 8 with the app. See the Docker section below.

### 3. Set up the backend

```bash
cd server
npm install
cp .env.example .env
```

Edit `server/.env`. Use the variables already defined in [`server/.env.example`](server/.env.example). The database values in that file are:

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

Set `DB_PASSWORD` to your own MySQL password. Replace `JWT_SECRET` with your own long random value. The other variables in `.env.example` are for the optional Google, Facebook, PayPal, Cloudinary, email, and Gemini integrations.

Create and seed the database, then start the API:

```bash
npm run db:setup
npm run dev
```

Check the API at `http://localhost:5000/api/health`.

### 4. Set up the frontend

Open a second terminal:

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:5173` in your browser.

### 5. Demo accounts from the seed data

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@store.com` | `Admin@123` |
| Customer | `john@example.com` | `Customer@123` |

Use these accounts only for learning on your own computer. Change or remove them before any public deployment.

## Docker

The repo includes `docker-compose.yml` for the client, server, and MySQL:

```bash
docker compose up --build
```

* Frontend: `http://localhost:5173`
* Backend API: `http://localhost:5000`
* MySQL from your computer: `localhost:3307`, database `ecommerce_db`

Load the sample data once:

```bash
docker compose exec server npm run db:setup
```

Stop everything with `docker compose down`.

## Project structure

```text
ecommerce-web-app/
├── client/            # React frontend
├── server/            # Node.js and Express API
│   └── database/      # schema.sql and seed.sql
├── screenshots/       # Screenshots used in this README
├── AI_FEATURES.md     # Gemini AI feature notes
└── docker-compose.yml # Client, server, and MySQL services
```

## Contributing

Students and learners are welcome here.

1. Fork the repository.
2. Create a branch for your change.
3. Test your change on your computer.
4. Open a pull request and explain what you changed and why.

Do not commit real API keys, passwords, or `.env` files.

## License

This project is released under the [MIT License](LICENSE). Read the [`LICENSE`](LICENSE) file for the full terms.

## About Young Devs Ltd

Young Devs Ltd builds software and websites, including e-commerce and school management systems, mobile apps, and custom software. We also provide digital marketing and practical technology training. Our focus is Liberia and Rwanda.

* Website: https://youngdevsofficial.com
* WhatsApp: [+250 794 047 261](https://wa.me/250794047261)
* Email: info@youngdevsofficial.com
* Location: Nyanza, Rwanda
**Developer:** Samuel Bondo. This project is shared by Young Devs Ltd as an open source learning project for students and learners.
