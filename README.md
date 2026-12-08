# ShopSphere

A full-stack e-commerce starter built with React + Vite, Node.js + Express, and optional MongoDB.

## Requirements
- Node.js 20+ (or a recent LTS version)
- npm
- VS Code

## Run locally

### 1. Backend
Open a terminal in VS Code:

```bash
cd server
npm install
cp .env.example .env
npm run dev
```

On Windows PowerShell, if `cp` does not work, use:
```powershell
Copy-Item .env.example .env
```

Backend runs at http://localhost:5000

### 2. Frontend
Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173).

The frontend uses demo products if the API is unavailable, so the UI can be explored immediately.

## MongoDB (optional for first run)
The API works with built-in demo products when `MONGODB_URI` is blank. To persist products later:
1. Create a free MongoDB Atlas cluster.
2. Add its connection string to `server/.env`.
3. Restart the backend.

## Project structure
- `client/` React storefront
- `server/` Express API
- `server/models/` Mongoose models
- `server/routes/` API routes

## Important
This is a working starter, not a production-ready payment system. Before accepting real payments, add verified Razorpay/Stripe server-side order creation and webhook signature verification. Never store card details yourself.
