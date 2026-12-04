# Vahana — System Architecture

**Document version:** 1.1 — Current implementation

## 1. Architecture overview

Vahana uses a client-server architecture. The React single-page application communicates with an Express REST API. The API applies authentication and role authorization, reads and writes application data in MongoDB, and delegates private document storage and retrieval to Cloudinary through a storage service.

```text
+------------------------------+
| Browser                      |
| React 19 + Vite + Router     |
| Auth Context + Axios         |
+---------------+--------------+
                |
                | HTTPS / JSON / multipart
                | Cookie credentials
                v
+---------------+--------------+
| Express REST API              |
| /api/v1                       |
| CORS, JSON, cookie middleware |
| Authentication + role checks |
| Controllers                   |
+---------+--------------------+
          |                    |
          | Mongoose           | Private storage service
          v                    v
+------------------+   +---------------------+
| MongoDB          |   | Cloudinary           |
| Users            |   | vahana/documents     |
| Profiles         |   | PDF raw assets       |
| Vehicles         |   | JPEG/PNG image assets|
| Documents        |   +---------------------+
| Campaigns        |
| Participations   |
+------------------+
```

## 2. Frontend architecture

The frontend is a React application bootstrapped by Vite.

- `App.jsx` declares public and protected routes.
- `AuthProvider` maintains the current user and loading state.
- On initial load, the auth context calls `GET /auth/me` to restore the session.
- `axiosInstance` uses `VITE_API_URL` and `withCredentials: true`.
- `ProtectedRoute` restricts access by role; `PublicRoute` handles public pages.

### Main application routes

| Route | Role |
|---|---|
| / | Public landing route |
| /login | Public |
| /register | Public |
| /dashboard | ADVERTISER, AUTO_OWNER, ADMIN |
| /advertiser/profile | ADVERTISER |
| /auto-owner/profile | AUTO_OWNER |
| /vehicles | AUTO_OWNER |
| /vehicle-documents | AUTO_OWNER |
| /advertiser/campaigns | ADVERTISER |
| /auto-owner/campaigns | AUTO_OWNER |
| /admin/users | ADMIN |
| /admin/campaigns | ADMIN |
| /admin | ADMIN |

## 3. Backend architecture

The backend entry point is `src/server.js`. It connects to MongoDB before listening on the configured port. `src/app.js` configures middleware and mounts route modules.

Main backend areas:

- `config/`: environment, database, and authentication configuration.
- `controllers/`: request handling and business rules.
- `middlewares/`: authentication, role enforcement, upload handling, error and not-found handling.
- `models/`: Mongoose schemas and indexes.
- `routes/`: versioned REST endpoint definitions.
- `services/`: private document storage abstraction.
- `scripts/`: operational scripts such as administrator creation.

## 4. Request lifecycle

1. The browser sends an HTTP request to the configured API base URL.
2. Axios includes cookies because `withCredentials` is enabled.
3. Express applies CORS, JSON parsing, and cookie parsing.
4. The route invokes authentication middleware where required.
5. Role-restricted routes invoke role authorization middleware.
6. The controller validates inputs, verifies ownership/permissions, and invokes models or services.
7. Mongoose reads or writes MongoDB records.
8. For document operations, the storage service communicates with Cloudinary.
9. The API returns a JSON response or streams the requested document file.
10. Centralized error handling handles errors passed to Express.

## 5. Authentication and authorization

- Cookie name: `vahana_auth`.
- JWT claims include user ID and role.
- Token lifetime is configured with `JWT_EXPIRES_IN`, defaulting to seven days.
- Passwords are hashed with bcryptjs.
- Cookie is HTTP-only.
- In production, cookie options set Secure and SameSite=None; in development, Secure is false and SameSite=Lax.
- CORS allows configured frontend origins and credentials.
- Backend role checks remain authoritative; frontend route guards are a user-experience layer, not a security boundary.

## 6. Document storage design

The document controller validates the owner/vehicle relationship and document type before saving. Multer receives the uploaded file in memory. The storage service uploads the buffer to the Cloudinary folder `vahana/documents`.

- PDF files use Cloudinary's `raw` resource type.
- JPEG and PNG files use the `image` resource type.
- The database stores a serialized storage key containing Cloudinary asset metadata, not the file bytes.
- The storage key is marked `select: false` in the Mongoose schema.
- The backend reads the stored object and streams it after access checks.
- The service retains a compatibility path for older locally stored files.

## 7. Data relationships

```text
User
 |-- AdvertiserProfile (one-to-one for ADVERTISER)
 |-- AutoOwnerProfile (one-to-one for AUTO_OWNER)
        |-- Vehicle (one-to-many)
               |-- Document (one-to-many over time)
        |-- CampaignParticipation (one-to-many over time)
Campaign
 |-- advertiser -> User
 |-- CampaignParticipation (one-to-many)
CampaignParticipation
 |-- campaign -> Campaign
 |-- autoOwner -> AutoOwnerProfile
 |-- vehicle -> Vehicle
```

## 8. Deployment topology

The repository README identifies the deployed frontend at `https://vahana-ten.vercel.app/` and the backend at `https://vahana-8gu4.onrender.com`. The health endpoint is `GET /api/v1/health`.

The frontend and backend are separately hosted. Production deployment must configure:
- Frontend `VITE_API_URL` to the deployed API base path.
- Backend `FRONTEND_URLS` to the deployed frontend origin.
- Backend MongoDB, JWT, and Cloudinary environment variables.
- HTTPS on both services so secure cross-site cookies can be sent.

## 9. Architectural limitations and future extensions

The current codebase does not include a payment service, payout ledger, notification service, analytics pipeline, photo/OTP verification service, or automated campaign-matching engine. These should be designed as separate modules when those product requirements are approved.
