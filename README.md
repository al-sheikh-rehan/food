# Foodly

Foodly is a responsive React + TypeScript food discovery and booking experience. The current frontend prototype includes restaurant search and filtering, favourites, delivery bag management, table reservation, and a promotional spotlight section.

## Run locally

```bash
npm install
npm run dev:full
```

## Razorpay test payments

1. Create a Razorpay account and copy the **Test Mode** API credentials.
2. Copy `.env.example` to `.env` and set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`.
3. Run `npm run dev:full`.
4. Add an item, continue to checkout, and choose UPI or Card. Razorpay Checkout will open.

The secret key is used only by `server/index.js`. The backend creates the Razorpay order and verifies the returned signature at `/api/payments/verify`; it is never exposed to the browser. Do not commit `.env`. The current server is a local test integration and should use authenticated order/customer data, persistent payment records, webhook handling, and HTTPS before production.
