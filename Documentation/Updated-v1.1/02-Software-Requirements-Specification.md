# Vahana — Software Requirements Specification

**Document version:** 1.1 — Current implementation  
**API base path:** `/api/v1`

## 1. Purpose

This specification records the current software structure, API surface, data entities, validation rules, and runtime requirements of Vahana. Endpoint details below are derived from the Express route registrations in the repository. Request-body fields should be confirmed against the relevant controller before generating client integrations.

## 2. Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8, JavaScript |
| Routing | React Router 7 |
| Styling | Tailwind CSS 4 |
| HTTP client | Axios |
| Backend runtime | Node.js |
| Backend framework | Express 4 |
| Database | MongoDB with Mongoose 8 |
| Authentication | JSON Web Token, bcryptjs, HTTP-only cookies |
| Upload handling | Multer |
| Document storage | Cloudinary |
| Hosting references | Vercel frontend, Render backend |

## 3. API conventions

Successful responses generally use a `success: true` property and a `data` object. Errors generally use `success: false` and an `error.message` value. Status codes vary by validation and resource outcome.

All protected routes require the authentication cookie. Role-restricted routes additionally require the matching role.

## 4. API endpoint inventory

### 4.1 Health

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Health response |

Full URL in the deployed environment: `https://vahana-8gu4.onrender.com/api/v1/health`.

### 4.2 Authentication

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Register advertiser or auto owner |
| POST | `/auth/login` | Public | Authenticate and set cookie |
| POST | `/auth/logout` | Public | Clear authentication cookie |
| GET | `/auth/me` | Authenticated | Return current user |

Public registration does not allow the ADMIN role. Passwords must be at least eight characters. The user model validates email and Indian mobile-number formats.

### 4.3 Profiles

| Method | Endpoint | Required role | Purpose |
|---|---|---|---|
| POST | `/profiles/advertiser` | ADVERTISER | Create advertiser profile |
| GET | `/profiles/advertiser` | ADVERTISER | Read advertiser profile |
| PATCH | `/profiles/advertiser` | ADVERTISER | Update advertiser profile |
| POST | `/profiles/auto-owner` | AUTO_OWNER | Create auto-owner profile |
| GET | `/profiles/auto-owner` | AUTO_OWNER | Read auto-owner profile |
| PATCH | `/profiles/auto-owner` | AUTO_OWNER | Update auto-owner profile |

Advertiser profile data includes business name/type/address and location fields. Auto-owner profile data includes address and location fields plus a verification status.

### 4.4 Vehicles

All vehicle endpoints require the AUTO_OWNER role.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/vehicles` | Register a vehicle |
| GET | `/vehicles` | List the signed-in owner's vehicles |
| GET | `/vehicles/:vehicleId` | Read an owned vehicle |
| PATCH | `/vehicles/:vehicleId` | Update an owned vehicle |
| POST | `/vehicles/:vehicleId/documents` | Upload a document using multipart field `file` and document type |
| GET | `/vehicles/:vehicleId/documents` | List documents for an owned vehicle |
| GET | `/vehicles/:vehicleId/documents/:documentId/file` | Download an owner's document |

Vehicle registration fields are `registrationNumber`, `vehicleType`, and `ownershipInformation`. Updating vehicle details resets verification status to PENDING.

### 4.5 Campaigns

All campaign endpoints require authentication.

| Method | Endpoint | Required role | Purpose |
|---|---|---|---|
| GET | `/campaigns/advertiser` | ADVERTISER | List advertiser's campaigns |
| POST | `/campaigns/advertiser` | ADVERTISER | Create campaign |
| GET | `/campaigns/advertiser/:campaignId` | ADVERTISER | Read own campaign |
| PATCH | `/campaigns/advertiser/:campaignId` | ADVERTISER | Update own campaign |
| GET | `/campaigns/available` | AUTO_OWNER | List available campaigns |
| POST | `/campaigns/:campaignId/join` | AUTO_OWNER | Join campaign with a vehicle |
| GET | `/campaigns/participations/me` | AUTO_OWNER | List own participations |
| PATCH | `/campaigns/participations/:participationId` | AUTO_OWNER | End participation as CANCELLED or COMPLETED |

Campaign data includes title, description, objectives, city, locality, start date, end date, requested auto count, participant count, status, reviewer, review timestamp, and rejection reason.

### 4.6 Administrator

All administrator endpoints require the ADMIN role.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/admin/vehicles` | List vehicles for review |
| PATCH | `/admin/vehicles/:vehicleId/verification` | Update pending vehicle verification |
| PATCH | `/admin/auto-owners/:profileId/verification` | Update auto-owner profile verification |
| GET | `/admin/documents` | List documents for review |
| GET | `/admin/documents/:documentId/file` | Retrieve a document file |
| PATCH | `/admin/documents/:documentId/verification` | Update document verification |
| GET | `/admin/users-overview` | Retrieve user overview |
| GET | `/admin/campaigns` | List campaigns for review |
| GET | `/admin/campaigns/:campaignId` | Read campaign details |
| PATCH | `/admin/campaigns/:campaignId/review` | Approve or reject a campaign |

## 5. Data model summary

### User
Stores name, unique email, unique mobile number, password hash, role, account status, verification flags, and timestamps. Password hash is excluded from normal queries.

### AdvertiserProfile
References one User and stores business name, business type, business address, city, locality, and PIN code.

### AutoOwnerProfile
References one User and stores address, city, locality, PIN code, and verification status.

### Vehicle
References an AutoOwnerProfile and stores normalized registration number, vehicle type, ownership information, verification status, and timestamps.

### Document
References a Vehicle and stores document type, private storage key, original filename, MIME type, file size, verification status, reviewer, review timestamp, and rejection reason. The storage key is excluded from normal queries.

### Campaign
References an advertiser User and stores campaign content, location, dates, requested capacity, participant count, status, and review metadata.

### CampaignParticipation
References a Campaign, AutoOwnerProfile, and Vehicle. Stores status and ended timestamp. MongoDB partial unique indexes protect active participation constraints.

## 6. Enumerations

| Domain | Values |
|---|---|
| User role | ADVERTISER, AUTO_OWNER, ADMIN |
| Account status | PENDING, ACTIVE, SUSPENDED |
| Profile/vehicle/document verification | PENDING, APPROVED, REJECTED |
| Campaign status | PENDING, APPROVED, REJECTED |
| Participation status | ACTIVE, CANCELLED, COMPLETED |
| Document type | REGISTRATION_CERTIFICATE, INSURANCE_CERTIFICATE, VEHICLE_PERMIT, DRIVING_LICENSE |

## 7. Document upload constraints

- Multipart field name: `file`.
- Allowed MIME types: `application/pdf`, `image/jpeg`, `image/png`.
- Maximum file size: 5 MB.
- Original filename is validated before storage.
- A document's private storage key is not returned by normal document model queries.
- Document files are streamed through backend routes after ownership or administrator authorization checks.

## 8. Runtime configuration

### Backend environment

| Variable | Purpose |
|---|---|
| PORT | API listening port; code fallback is 5001 |
| MONGODB_URI | MongoDB connection string |
| NODE_ENV | Runtime environment |
| JWT_SECRET | JWT signing and verification secret |
| JWT_EXPIRES_IN | Token lifetime; fallback is 7d |
| FRONTEND_URLS | Comma-separated allowed origins; fallback is localhost:5174 |
| CLOUDINARY_CLOUD_NAME | Cloudinary cloud |
| CLOUDINARY_API_KEY | Cloudinary API key |
| CLOUDINARY_API_SECRET | Cloudinary API secret |

### Frontend environment

| Variable | Purpose |
|---|---|
| VITE_API_URL | API base URL; fallback is http://localhost:5000/api/v1 |

**Configuration note:** The backend code's default port (5001) and frontend fallback API URL (port 5000) differ. Set PORT and VITE_API_URL explicitly so they agree. The checked-in backend example uses localhost:5174 as the frontend origin.

## 9. Error handling and security

- Authentication middleware validates the JWT cookie.
- Role middleware protects role-specific routes.
- CORS uses the configured frontend origin allowlist and credentials.
- JSON request parsing and cookie parsing are enabled globally.
- Not-found and centralized error middleware are registered.
- The test routes are mounted only outside production.
- Never expose environment secrets or real administrator credentials in source control or documentation.
