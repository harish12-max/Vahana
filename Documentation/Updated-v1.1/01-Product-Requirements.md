# Vahana — Product Requirements Document

**Document version:** 1.1 — Current implementation  
**Repository baseline:** `main` branch reviewed on 4 December 2026  
**Product:** Vahana — Vehicle Advertising Platform

## 1. Product summary

Vahana is a web platform that connects advertisers who want to run vehicle-based advertising campaigns with auto owners who can register vehicles and participate in eligible campaigns. Administrators review users' vehicle-related information, documents, and campaigns.

This document describes the product that exists in the repository today. It distinguishes implemented capabilities from future product direction.

## 2. Problem and product goals

Traditional vehicle advertising can require advertisers to find vehicle owners and coordinate participation manually. Vahana provides a centralized workflow for:

- Creating advertiser and auto-owner accounts.
- Capturing role-specific profile information.
- Registering vehicles and submitting supporting documents.
- Allowing administrators to review submitted information.
- Creating and reviewing advertising campaigns.
- Allowing eligible auto owners to discover and join approved campaigns.

## 3. User roles

### 3.1 Advertiser
- Register and sign in as an advertiser.
- Create and update an advertiser business profile.
- Create, view, and update their own campaigns.
- View the review status of their campaigns.

### 3.2 Auto owner
- Register and sign in as an auto owner.
- Create and update an auto-owner profile.
- Register and update vehicles.
- Upload and view vehicle documents.
- View eligible campaigns and join them using an eligible vehicle.
- View and end their own campaign participations.

### 3.3 Administrator
- Sign in using an account provisioned by the backend admin-creation script.
- View user overview information.
- Review auto-owner profiles, vehicles, and documents.
- Review advertiser campaigns.
- Access document files through protected backend routes.

## 4. Functional requirements and implementation status

| ID | Requirement | Current status |
|---|---|---|
| FR-01 | Register advertiser and auto-owner accounts | Implemented |
| FR-02 | Prevent public registration as administrator | Implemented |
| FR-03 | Sign in/out with an HTTP-only authentication cookie | Implemented |
| FR-04 | Retrieve the currently authenticated user | Implemented |
| FR-05 | Create/read/update advertiser profile | Implemented |
| FR-06 | Create/read/update auto-owner profile | Implemented |
| FR-07 | Register, list, read, and update owned vehicles | Implemented |
| FR-08 | Upload and list vehicle documents | Implemented |
| FR-09 | Retrieve document files through authenticated routes | Implemented |
| FR-10 | Admin review of owner profiles, vehicles, and documents | Implemented |
| FR-11 | Advertiser campaign creation and management | Implemented |
| FR-12 | Admin campaign review | Implemented |
| FR-13 | Auto-owner campaign discovery and participation | Implemented |
| FR-14 | Auto-owner participation history and completion/cancellation | Implemented |
| FR-15 | Campaign payments, advertiser billing, and owner payouts | Not present in current code |
| FR-16 | Daily camera capture and OTP-based vehicle verification | Not present in current code |
| FR-17 | Automated advertiser-to-vehicle matching | Not present in current code |
| FR-18 | Advertiser approval of partial campaign fulfilment | Not present in current code |
| FR-19 | Notifications and campaign analytics | Not present in current code |

## 5. Core business rules currently represented in code

- Public registration accepts only `ADVERTISER` and `AUTO_OWNER` roles.
- User account status supports `PENDING`, `ACTIVE`, and `SUSPENDED`; new accounts default to `PENDING`.
- Vehicle verification supports `PENDING`, `APPROVED`, and `REJECTED`.
- Document verification supports `PENDING`, `APPROVED`, and `REJECTED`.
- A vehicle registration number is normalized by removing spaces and hyphens and converting it to uppercase.
- The document service accepts PDF, JPEG, and PNG files up to 5 MB.
- An active document of a given type cannot be duplicated for the same vehicle while its status is `PENDING` or `APPROVED`.
- Campaign status supports `PENDING`, `APPROVED`, and `REJECTED`.
- A campaign end date must be later than its start date.
- Campaign participation supports `ACTIVE`, `CANCELLED`, and `COMPLETED`.
- Database indexes enforce one active participation per auto-owner at a time and prevent duplicate active participation in the same campaign.

Eligibility checks are enforced by backend controller logic; the API must remain the authority even when the frontend hides unavailable actions.

## 6. High-level user journeys

### Advertiser
1. Register and sign in.
2. Complete the advertiser profile.
3. Create a campaign with its description, objectives, location, dates, and requested vehicle count.
4. Wait for administrator review.
5. View campaign status and manage the campaign.

### Auto owner
1. Register and sign in.
2. Complete the auto-owner profile.
3. Register a vehicle.
4. Upload the required vehicle documents.
5. Wait for profile, vehicle, and document review.
6. Browse available approved campaigns.
7. Join an eligible campaign with a vehicle.
8. View, complete, or cancel an active participation.

### Administrator
1. Sign in using an account created through the backend script.
2. Review owner profiles, vehicles, and documents.
3. Approve or reject pending records.
4. Review advertiser campaigns and approve or reject them.
5. Use the dashboard overview to monitor platform records.

## 7. Non-functional requirements

- Authentication tokens are stored in HTTP-only cookies.
- Production cookies are configured as Secure and SameSite=None to support the separately hosted frontend and backend.
- CORS is restricted to configured frontend origins and allows credentials.
- Passwords are hashed using bcryptjs with a work factor of 12 in the current registration and admin-creation flows.
- Sensitive document files are accessed through authenticated backend endpoints rather than public application routes.
- MongoDB is accessed through Mongoose.
- Uploaded document metadata and storage keys are stored in MongoDB; file content is stored using Cloudinary in the current storage service.
- Configuration secrets must be supplied through environment variables and must not be committed.

## 8. Out of scope for this implementation baseline

The following must not be represented as completed functionality until implemented and tested: payment gateway integration, payout settlement, daily photo evidence, OTP verification, automated campaign matching, partial fulfilment approval, push/email notifications, and campaign analytics.

## 9. Success criteria

The current baseline is considered operational when users can complete their role-specific journeys, administrators can review submissions, document access remains authenticated, campaign capacity and participation constraints are enforced by the backend, and deployed frontend/backend services can communicate successfully.
