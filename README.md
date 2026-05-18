# StackApp — Full-Stack Platform

A production-ready full-stack web & mobile platform built with **React.js**, **React Native**, **Node.js + Express**, and **MongoDB**. Includes JWT authentication, role-based access control, real-time notifications via Socket.io, in-app purchases (iOS & Android), Dockerized deployment, and GitHub Actions CI/CD.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Authentication & Authorization](#authentication--authorization)
- [Real-Time Notifications](#real-time-notifications)
- [In-App Purchases](#in-app-purchases)
- [React Native Mobile App](#react-native-mobile-app)
- [Docker & Deployment](#docker--deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [Monitoring](#monitoring)
- [Security Checklist](#security-checklist)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

StackApp is a complete full-stack SaaS starter that covers everything from database models to mobile in-app purchases. It is designed to be modular, well-commented, and straightforward to extend — so new contributors can ramp up quickly.

**Core features:**

- User registration, login, and JWT-based session management
- Role-based access control (admin / moderator / user)
- Real-time push notifications via Socket.io with a persistent inbox
- Server-side Apple and Google receipt validation for in-app purchases
- Responsive web dashboard (React + Bootstrap)
- React Native mobile app with Expo (iOS & Android)
- Docker Compose for local development and production
- GitHub Actions CI/CD with automated test, build, and deploy steps
- Prometheus metrics endpoint for monitoring

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Web Frontend | React.js, Bootstrap 5 |
| Mobile | React Native (Expo) |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Auth | JSON Web Tokens (JWT), bcryptjs |
| Real-Time | Socket.io |
| In-App Purchases | react-native-iap, Apple App Store API, Google Play API |
| Containerisation | Docker, Docker Compose, Nginx |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus (prom-client) |

---

## Project Structure

```
stackapp/
├── backend/                  # Node.js + Express API
│   ├── models/
│   │   ├── User.js           # User schema with bcrypt pre-save hook
│   │   ├── Notification.js   # Persistent notification records
│   │   └── Purchase.js       # Immutable IAP transaction log
│   ├── middleware/
│   │   ├── auth.js           # authenticate + authorize(…roles) middleware
│   │   └── monitoring.js     # Prometheus request timer + metrics endpoint
│   ├── routes/
│   │   ├── auth.js           # /api/auth — register, login, refresh, me
│   │   ├── users.js          # /api/users — CRUD (admin-protected)
│   │   ├── notifications.js  # /api/notifications — inbox + mark-read
│   │   └── purchases.js      # /api/purchases — verify IAP receipts
│   ├── services/
│   │   ├── socket.js         # Socket.io init + sendNotification helper
│   │   └── iap.js            # Apple / Google receipt validation
│   ├── server.js             # App entry point
│   ├── Dockerfile
│   └── package.json
│
├── web/                      # React.js web dashboard
│   ├── src/
│   │   ├── components/       # Shared UI components
│   │   ├── pages/            # Dashboard, Users, Notifications, etc.
│   │   ├── hooks/            # useAuth, useNotifications, …
│   │   ├── services/         # api.js (Axios instance + interceptors)
│   │   └── App.jsx
│   └── package.json
│
├── mobile/                   # React Native (Expo) app
│   ├── src/
│   │   ├── screens/          # Login, Dashboard, Notifications, Store
│   │   ├── services/
│   │   │   ├── api.js        # Axios + SecureStore token management
│   │   │   └── iap.js        # react-native-iap integration
│   │   └── hooks/
│   │       └── useNotifications.js  # Socket.io ↔ Expo Notifications bridge
│   └── package.json
│
├── docker-compose.yml        # API + MongoDB + Nginx
├── nginx.conf                # Reverse proxy + TLS termination
├── .github/
│   └── workflows/
│       └── deploy.yml        # CI/CD pipeline
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- MongoDB 7+ (or Docker)
- npm 9+

### 1. Clone the repository

```bash
git clone https://github.com/your-org/stackapp.git
cd stackapp
```

### 2. Install dependencies

```bash
# Backend
cd backend && npm install

# Web frontend
cd ../web && npm install

# Mobile app
cd ../mobile && npm install
```

### 3. Configure environment variables

```bash
cp backend/.env.example backend/.env
# Edit backend/.env — see Environment Variables section below
```

### 4. Start development servers

```bash
# Terminal 1 — MongoDB (if not using Docker)
mongod

# Terminal 2 — Backend API
cd backend && npm run dev

# Terminal 3 — Web frontend
cd web && npm start

# Terminal 4 — Mobile app (Expo)
cd mobile && npx expo start
```

The API runs on `http://localhost:5000`, and the web app on `http://localhost:3000`.

### 5. Quick start with Docker

```bash
docker compose up --build
```

This starts the API, MongoDB, and Nginx together. The API is exposed at `http://localhost:5000` and the web app is served at `http://localhost:80`.

---

## Environment Variables

Create `backend/.env` from the example:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://mongo:27017/stackapp

# JWT — use long random secrets in production
JWT_SECRET=your_super_secret_jwt_key_change_me
JWT_REFRESH_SECRET=your_refresh_secret_key_change_me

# Client origin for CORS and Socket.io
CLIENT_URL=http://localhost:3000

# In-App Purchases
APPLE_SHARED_SECRET=your_apple_shared_secret
GOOGLE_SERVICE_ACCOUNT_JSON=path/to/service-account.json
```

For the mobile app, create `mobile/.env`:

```env
EXPO_PUBLIC_API_URL=http://localhost:5000
```

---

## API Reference

All endpoints are prefixed with `/api`. Protected endpoints require an `Authorization: Bearer <accessToken>` header.

### Authentication

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/auth/register` | — | Create a new account |
| POST | `/auth/login` | — | Sign in and receive tokens |
| POST | `/auth/refresh` | — | Exchange a refresh token for a new access token |
| GET | `/auth/me` | ✓ | Return the current user's profile |

### Users (admin only)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/users` | ✓ admin | List all users (paginated) |
| GET | `/users/:id` | ✓ | Get a user by ID |
| PATCH | `/users/:id` | ✓ admin | Update a user's profile or role |
| DELETE | `/users/:id` | ✓ admin | Delete a user account |

### Notifications

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/notifications` | ✓ | Fetch paginated notification inbox |
| PATCH | `/notifications/:id/read` | ✓ | Mark a notification as read |

### Purchases

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/purchases/verify` | ✓ | Validate an IAP receipt server-side |
| GET | `/purchases` | ✓ | List purchase history for the current user |

### Monitoring

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/metrics` | internal | Prometheus scrape endpoint |

---

## Authentication & Authorization

### How it works

1. On login or register the server issues two tokens:
   - **Access token** — short-lived (15 minutes), sent in the `Authorization` header.
   - **Refresh token** — long-lived (7 days), used only to obtain a new access token.

2. The `authenticate` middleware verifies the access token on every protected request and attaches `req.user`.

3. The `authorize(...roles)` middleware gates specific routes by role:

```javascript
// Only admins can delete users
router.delete('/users/:id', authenticate, authorize('admin'), handler);
```

4. Passwords are hashed with bcrypt (cost factor 12) and never stored in plain text.

5. On mobile, tokens are stored in the device Keychain / Keystore via `expo-secure-store` — never in `AsyncStorage`.

### Token refresh flow

The Axios interceptor in `web/src/services/api.js` and `mobile/src/services/api.js` catches any `401` response and silently calls `/auth/refresh` before retrying the original request.

---

## Real-Time Notifications

Notifications are delivered over a persistent Socket.io connection authenticated with the same JWT used by the REST API.

### Server

```javascript
// services/socket.js
const { initSocket, sendNotification } = require('./services/socket');

// In any route handler:
await sendNotification(req.io, {
  recipientId: user._id,
  title: 'Purchase verified',
  body: 'Your Pro subscription is now active.',
  type: 'purchase',
});
```

- Every notification is persisted to MongoDB before being emitted, so users see their full history after reconnecting.
- Multi-device delivery is handled via a `userId → Set<socketId>` map.

### Mobile bridge

The `useNotifications` hook in `mobile/src/hooks/useNotifications.js` listens to the Socket.io `notification` event and fires a native push notification via `expo-notifications` so the user sees a system tray alert even when the app is backgrounded.

---

## In-App Purchases

Server-side receipt validation is mandatory — never trust the client alone.

### Flow

1. User completes a purchase in the App Store or Google Play.
2. The client receives a receipt and calls `POST /api/purchases/verify`.
3. The server validates the receipt against Apple or Google's APIs.
4. On success the server creates a `Purchase` record, upgrades `user.subscription.plan`, and returns `{ status: 'verified' }`.
5. The client calls `finishTransaction` to acknowledge the purchase with the store.

### Replay-attack prevention

The server checks for an existing `Purchase` document with the same `transactionId` before calling the store API. Duplicate receipts receive a `{ status: 'already_verified' }` response without double-crediting the user.

### Setup

- **Apple:** Set `APPLE_SHARED_SECRET` in `.env` (from App Store Connect → Subscriptions).
- **Google:** Create a service account in Google Play Console, download the JSON key, and set `GOOGLE_SERVICE_ACCOUNT_JSON`.

---

## React Native Mobile App

The mobile app mirrors the web dashboard with screens for authentication, dashboard, notifications, and the in-app store.

### Key packages

| Package | Purpose |
|---------|---------|
| `expo-secure-store` | Store JWT tokens in Keychain/Keystore |
| `socket.io-client` | Real-time notification connection |
| `expo-notifications` | Trigger native push notifications |
| `react-native-iap` | In-app purchase integration |

### Running on a device

```bash
cd mobile
npx expo start

# Press 'i' for iOS simulator, 'a' for Android emulator
# Scan the QR code with the Expo Go app for a physical device
```

### Building for production

```bash
# iOS
eas build --platform ios --profile production

# Android
eas build --platform android --profile production
```

---

## Docker & Deployment

### Local development

```bash
docker compose up --build
```

### Production

The `docker-compose.yml` includes:

- **api** — the Express server
- **mongo** — MongoDB with a named volume for persistence
- **nginx** — reverse proxy with TLS termination (mount Let's Encrypt certs at `./certs`)

```bash
# Pull latest and restart
docker compose pull && docker compose up -d --remove-orphans
```

### Nginx TLS

Edit `nginx.conf` to point to your certificate paths:

```nginx
ssl_certificate     /etc/nginx/certs/fullchain.pem;
ssl_certificate_key /etc/nginx/certs/privkey.pem;
```

Use [Certbot](https://certbot.eff.org/) to obtain free Let's Encrypt certificates.

---

## CI/CD Pipeline

The `.github/workflows/deploy.yml` pipeline runs on every push to `main`:

1. **Install** — `npm ci`
2. **Test** — `npm test --coverage`
3. **Build** — `docker build`
4. **Push** — image pushed to your container registry
5. **Deploy** — SSH into the production server and run `docker compose up -d`

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `DOCKER_USERNAME` | Container registry username |
| `DOCKER_PASSWORD` | Container registry password |
| `SERVER_HOST` | Production server IP or hostname |
| `SERVER_USER` | SSH username |
| `SSH_PRIVATE_KEY` | Private key for SSH access |

---

## Monitoring

The backend exposes a `/metrics` endpoint compatible with Prometheus.

It collects:

- Default Node.js metrics (heap, CPU, event loop lag) via `prom-client`
- HTTP request duration histogram labelled by method, route, and status code

### Recommended setup

1. Scrape `/metrics` with a Prometheus instance.
2. Visualise in Grafana using the **Node.js / Express** community dashboard.
3. Set alert rules on `p95 latency > 500ms` and `error_rate > 1%`.

Lock the `/metrics` endpoint to your internal network (Nginx `allow` / `deny` directives) — never expose it publicly.

---

## Security Checklist

| Area | Implementation |
|------|----------------|
| Passwords | bcrypt, cost factor 12 |
| Tokens | Short-lived JWT (15 min) + refresh token (7 days) |
| Mobile storage | `expo-secure-store` — Keychain on iOS, Keystore on Android |
| Transport | HTTPS everywhere, HSTS header via Nginx |
| Rate limiting | 100 requests / 15 min per IP (`express-rate-limit`) |
| IAP receipts | Server-side validation; replay-attack prevention |
| HTTP headers | `helmet` sets CSP, X-Frame-Options, X-Content-Type-Options, etc. |
| Body size | 10 KB request limit to prevent payload attacks |
| CORS | Restricted to `CLIENT_URL` origin |
| Role checks | Every admin route protected by `authorize('admin')` middleware |

---

## Contributing

1. Fork the repository and create a feature branch: `git checkout -b feat/my-feature`
2. Follow the existing code style — every function should have a JSDoc comment.
3. Write or update tests for any changed behaviour.
4. Open a pull request against `main` with a clear description of the change.

---

## License

MIT © 2025 StackApp. See [LICENSE](LICENSE) for details.
