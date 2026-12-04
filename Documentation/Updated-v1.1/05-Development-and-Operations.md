# Vahana — Development and Operations Guide

**Document version:** 1.1 — Current implementation

## 1. Repository layout

```text
Vahana/
├── backend/
│   ├── scripts/
│   │   └── create-admin.js
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   ├── vercel.json
│   └── package.json
└── Documentation/
    └── Updated-v1.1/
```

## 2. Prerequisites

- Node.js and npm compatible with the installed Vite toolchain.
- MongoDB instance or MongoDB Atlas database.
- Cloudinary account for private document storage.
- Git.

## 3. Backend setup

From the repository root:

```bash
cd backend
npm install
```

Create `.env` in the backend directory. Use the checked-in `.env.example` as the source of variable names:

```env
PORT=5001
MONGODB_URI=your_mongodb_connection_string
NODE_ENV=development
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
FRONTEND_URLS=http://localhost:5174
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Install and run:

```bash
npm run dev
```

Production start command:

```bash
npm start
```

The backend code defaults to port 5001 when PORT is not set. Set PORT explicitly in every environment.

## 4. Frontend setup

Open a second terminal:

```bash
cd frontend
npm install
```

Create `.env` in the frontend directory:

```env
VITE_API_URL=http://localhost:5001/api/v1
```

Start the Vite development server:

```bash
npm run dev
```

The backend CORS allowlist must include the exact frontend origin printed by Vite. The checked-in backend example currently uses `http://localhost:5174`; update it if Vite runs on a different port.

Available frontend scripts:

- `npm run dev` — start development server.
- `npm run build` — create production build.
- `npm run lint` — run Oxlint.
- `npm run preview` — preview production build locally.

## 5. Administrator account creation

Administrator accounts are not available through public registration. From the backend directory, run:

```bash
npm run create-admin
```

The script prompts for the administrator's name, email, Indian mobile number, and password. Password entry requires an interactive terminal. The script hashes the password and creates an active ADMIN account.

Never place real administrator credentials in source code, README files, screenshots, or public documentation.

## 6. Environment variable reference

| Variable | Required | Description |
|---|---|---|
| PORT | No | HTTP port; code fallback 5001 |
| MONGODB_URI | Yes | MongoDB connection URI |
| NODE_ENV | No | Environment; defaults to development |
| JWT_SECRET | Yes for auth | Secret used to sign and verify JWTs |
| JWT_EXPIRES_IN | No | JWT lifetime; defaults to 7d |
| FRONTEND_URLS | Yes for browser access | Comma-separated allowed origins |
| CLOUDINARY_CLOUD_NAME | For Cloudinary storage | Cloudinary cloud name |
| CLOUDINARY_API_KEY | For Cloudinary storage | Cloudinary API key |
| CLOUDINARY_API_SECRET | For Cloudinary storage | Cloudinary API secret |
| VITE_API_URL | Frontend | Backend API base URL |

## 7. Deployment configuration

Repository README deployment references:

- Frontend: https://vahana-ten.vercel.app/
- Backend: https://vahana-8gu4.onrender.com
- Health: https://vahana-8gu4.onrender.com/api/v1/health

For deployment:
1. Configure frontend VITE_API_URL to the backend URL ending in `/api/v1`.
2. Configure backend FRONTEND_URLS with the exact deployed frontend origin.
3. Configure MongoDB and JWT environment variables on the backend host.
4. Configure Cloudinary credentials on the backend host.
5. Ensure both services use HTTPS in production.
6. Test login, session restoration, logout, protected routes, document upload/download, and role authorization after deployment.

The backend production cookie uses `secure: true` and `sameSite: 'none'`. CORS must allow credentials and the exact frontend origin.

## 8. Operational checks

- Verify `GET /api/v1/health` returns HTTP 200.
- Verify MongoDB connection succeeds before the API starts listening.
- Verify the frontend can call `/auth/me` with credentials.
- Verify unauthorized roles receive an access-denied response.
- Verify file upload rejects unsupported MIME types and files larger than 5 MB.
- Verify owners cannot access another owner's vehicles or documents.
- Verify administrator document retrieval requires an ADMIN session.
- Verify campaign capacity and active participation limits under concurrent requests.

## 9. Known implementation/documentation cautions

- Backend fallback port is 5001, while frontend Axios fallback points to port 5000. Configure both explicitly.
- Backend .env.example currently allows localhost:5174. Keep this aligned with the actual Vite origin.
- Current campaign statuses are PENDING, APPROVED, and REJECTED; do not document additional states as implemented.
- Current campaign participation statuses are ACTIVE, CANCELLED, and COMPLETED.
- Payment, payout, daily photo/OTP verification, notification, and analytics services are not present in the reviewed source tree.
- The README in the reviewed main branch contains administrator credential values. Remove those values from the public README and rotate the password if it is real or has been used. Documentation must contain placeholders only.

## 10. Suggested validation before release

```bash
# Backend
cd backend
npm install
npm start

# Frontend, in another terminal
cd frontend
npm install
npm run lint
npm run build
```

Run the relevant API and browser smoke tests in a configured environment. A successful frontend build alone does not verify database, cookie, Cloudinary, or production CORS behavior.
