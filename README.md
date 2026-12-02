# Dewora Jewellery E-commerce

A full-stack jewellery shopping application built with MongoDB, Express, React, and Node.js. Customers can browse jewellery, manage a cart, place orders, and pay with Stripe. Admin users can manage products, customers, and orders.

## Features

- Responsive storefront with product browsing, product details, and pagination
- Customer registration, login, profile, and order history
- Shopping cart and checkout with Stripe
- Admin dashboard for managing products, users, and orders
- Product image uploads through Cloudinary
- Contact form, newsletter signup, and password recovery email support
- REST API with authentication and role-based access control

## Tech stack

- **Frontend:** React 19, Vite, React Router, Redux Toolkit, Tailwind CSS
- **Backend:** Node.js, Express 5, Mongoose
- **Database:** MongoDB
- **Payments:** Stripe
- **Image hosting:** Cloudinary

## Requirements

- Node.js 20.19+ or 22.12+ (required by Vite 8)
- npm
- A MongoDB database (local or MongoDB Atlas)

## Getting started

### 1. Install dependencies

From the project root:

```bash
npm install --prefix server
npm install --prefix client
```

### 2. Configure the backend

Create `server/.env`:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/dewora_jewellery
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173

# Required for Stripe checkout
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key

# Required for product image uploads
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Optional: email delivery for password recovery and contact/newsletter messages
EMAIL_SERVICE=Gmail
EMAIL_USERNAME=you@example.com
EMAIL_PASSWORD=your_email_app_password
```

Use credentials for your own services. Email settings can be omitted during local development; the app will skip sending email when credentials are missing.

### 3. Configure the frontend

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
```

### 4. Start the app

Open two terminals from the project root.

Terminal 1, backend:

```bash
npm run dev --prefix server
```

Terminal 2, frontend:

```bash
npm run dev --prefix client
```

Open the Vite URL shown in the frontend terminal (typically <http://localhost:5173>). The API health endpoint is available at <http://localhost:5000/api/health>.

## Environment variables

| Variable | Location | Purpose |
| --- | --- | --- |
| `MONGO_URI` | Server | MongoDB connection string |
| `JWT_SECRET` | Server | Signs authentication tokens |
| `PORT` | Server | API port (defaults to `5000`) |
| `NODE_ENV` | Server | Set to `production` for production behavior and static client serving |
| `CLIENT_URL` | Server | Allowed frontend origin for CORS |
| `FRONTEND_URL` | Server | Frontend URL for Stripe success/cancel redirects |
| `STRIPE_SECRET_KEY` | Server | Stripe server key |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Server | Cloudinary image uploads |
| `EMAIL_SERVICE`, `EMAIL_USERNAME`, `EMAIL_PASSWORD` | Server | Optional outgoing email configuration |
| `VITE_API_URL` | Client | API base URL (defaults to `http://localhost:5000`) |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Client | Stripe client key |

## Useful scripts

Run these from the project root:

```bash
npm run dev --prefix client       # Start Vite development server
npm run build --prefix client     # Build frontend into client/dist
npm run lint --prefix client      # Run ESLint
npm run dev --prefix server       # Start API with nodemon
npm start --prefix server         # Start API with Node.js
```

## API overview

All API routes are prefixed with `/api`.

| Path | Purpose |
| --- | --- |
| `/api/health` | API and database health status |
| `/api/users` | Registration, authentication, profile, and user management |
| `/api/products` | Product listing and administration |
| `/api/orders` | Order creation and order management |
| `/api/stripe` | Stripe payment intents and checkout sessions |
| `/api/upload` | Product image uploads |
| `/api/contact` | Contact form submissions |
| `/api/newsletter` | Newsletter subscriptions |

## Production build

Build the frontend with `npm run build --prefix client`. When the server runs with `NODE_ENV=production`, it serves the built files from `client/dist` as well as the API. Configure the deployment environment with the server variables above, set `VITE_API_URL` and `VITE_STRIPE_PUBLISHABLE_KEY` when building the client, and allow your deployed frontend origin through `CLIENT_URL`.

## Project structure

```text
client/   React and Vite frontend
server/   Express API, Mongoose models, controllers, and routes
```
