# Vahana — UI/UX Specification

**Document version:** 1.1 — Current implementation

## 1. Design intent

Vahana provides role-specific workspaces for advertisers, auto owners, and administrators. The interface should make each role's next action clear while reflecting the status returned by the backend.

This document records the routes and page responsibilities present in the current React application. It does not claim that unimplemented product workflows are available in the UI.

## 2. Navigation and page inventory

| Page/route | Audience | Primary responsibility |
|---|---|---|
| Landing — `/` | Visitors | Introduce Vahana and explain the service |
| Login — `/login` | Visitors | Authenticate existing users |
| Register — `/register` | Visitors | Create advertiser or auto-owner account |
| Dashboard — `/dashboard` | All signed-in roles | Role-aware dashboard entry |
| Advertiser Profile — `/advertiser/profile` | Advertiser | Manage business profile |
| Auto Owner Profile — `/auto-owner/profile` | Auto owner | Manage owner and location details |
| Vehicle Management — `/vehicles` | Auto owner | Register and maintain vehicles |
| Vehicle Documents — `/vehicle-documents` | Auto owner | Upload and view vehicle documents |
| Advertiser Campaigns — `/advertiser/campaigns` | Advertiser | Create and manage campaigns |
| Auto Owner Campaigns — `/auto-owner/campaigns` | Auto owner | Discover campaigns and manage participation |
| Admin Users — `/admin/users` | Administrator | Review user overview |
| Admin Campaigns — `/admin/campaigns` | Administrator | Review campaigns |
| Admin Dashboard — `/admin` | Administrator | Platform administration |

## 3. Role-based experience

### 3.1 Advertiser
The advertiser experience should guide the user through business-profile completion and campaign creation. Campaign cards/details should make the campaign's review status, date range, location, requested vehicle count, and participation count understandable.

### 3.2 Auto owner
The auto-owner experience should prioritize profile completion, vehicle registration, document submission, verification status, and campaign participation. A clear distinction should be shown between pending, approved, and rejected records.

### 3.3 Administrator
The administrator experience should make review queues and record details accessible. Review actions should be limited to records that are eligible for review according to backend rules. Document preview/download must use the authenticated API endpoint.

## 4. Authentication and route protection

- Public pages include landing, login, and registration.
- Protected pages use `ProtectedRoute` with an explicit allowed-role list.
- The auth context restores the current session by requesting `/auth/me`.
- While authentication is loading, protected content should not be treated as unauthenticated prematurely.
- Logging out calls the backend logout endpoint before clearing the frontend user state.

## 5. Status communication

Use consistent labels for backend states:

| Domain | States |
|---|---|
| Account | PENDING, ACTIVE, SUSPENDED |
| Owner profile | PENDING, APPROVED, REJECTED |
| Vehicle | PENDING, APPROVED, REJECTED |
| Document | PENDING, APPROVED, REJECTED |
| Campaign | PENDING, APPROVED, REJECTED |
| Participation | ACTIVE, CANCELLED, COMPLETED |

Status labels should use human-readable text in the UI while preserving exact enum values in API requests.

## 6. Forms and validation feedback

- Show field-level validation errors near the relevant inputs.
- Preserve user-entered values when a request fails.
- Disable duplicate submissions while a request is in progress.
- Explain file constraints before upload: PDF/JPEG/PNG and maximum 5 MB.
- Clearly explain that document upload and profile/vehicle review are separate steps.
- Confirm consequential actions such as campaign cancellation/completion and administrator approval/rejection.
- Do not imply that a record is approved until the backend confirms the update.

## 7. Document interaction

The document interface should display document type, original filename, file type/size where available, verification status, and rejection reason where returned. Document bytes must be retrieved through the backend's authenticated download route. Do not expose Cloudinary storage keys or private credentials in browser code.

## 8. Accessibility and responsive behavior

- All form controls need programmatic labels.
- Keyboard focus must be visible.
- Status must not be communicated by color alone.
- Use semantic headings and buttons.
- Tables and review queues should remain usable on narrow screens, with horizontal scrolling or responsive card layouts where appropriate.
- Provide loading, empty, success, and error states for all asynchronous views.

## 9. UX scope not yet represented by the backend

Do not add UI that suggests completed payments, payouts, daily photo verification, OTP confirmation, automated matching, partial fulfilment approval, or analytics until the corresponding backend capability exists.
