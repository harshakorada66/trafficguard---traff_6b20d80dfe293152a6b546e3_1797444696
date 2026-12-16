# TrafficGuard – Traffic Violation Registration, Fine and Challan Management System

**Complete Project Documentation**  
**Technology Stack:** MERN (MongoDB, Express.js, React.js, Node.js) + Vite + Tailwind CSS

---

## 1. Abstract / Executive Summary

**TrafficGuard** is a full-stack web application designed to modernize traffic rule enforcement, violation reporting, e-challan issuance, online fine settlement, and dispute resolution. The platform connects **Citizens**, **Traffic Officers**, **Supervisors**, **Finance Officers**, and **System Administrators** in a single role-based governance portal.

Citizens can register vehicles, submit traffic violation reports with photo and video evidence, track review progress, download official e-challan PDFs, pay fines online with server-verified receipts, and raise disputes. Traffic Officers review reports strictly within their assigned regional jurisdiction, request additional evidence, reject invalid submissions, escalate complex cases, or issue e-challans (both automatically from approved reports and directly via on-spot issuance). Supervisors oversee regional officers, resolve escalations and disputes, and authorize refunds. Finance Officers monitor receivables, compute overdue late fees, process refunds, and export financial statements. Administrators configure fine schedules, enforcement regions, users, permissions, and system-wide analytics.

---

## 2. Problem Statement & Objectives

### 2.1 Problem Statement
Traditional traffic violation handling relies heavily on manual ticketing, fragmented regional records, delayed challan delivery, opaque fine verification, and slow paper-based dispute resolution. Citizens lack an accessible channel to submit verified violation evidence or track fine settlements transparently, while enforcement agencies lack centralized auditability and financial reconciliation.

### 2.2 Objectives
1. **Citizen Participation:** Provide an intuitive portal for citizens to report 9 categories of traffic violations with image/video evidence and unique report tracking IDs.
2. **Regional Enforcement & Verification:** Route violation reports to jurisdiction-assigned Traffic Officers for evidence verification, clarification requests, approval, or rejection.
3. **Automated & Direct E-Challan Generation:** Automatically issue e-challans upon report approval using Admin-configured fine schedules, and support direct e-challan issuance for on-spot patrol enforcement.
4. **Secure Online Fine Settlement:** Enable UPI, Card, and Net Banking payments with strict backend cryptographic verification (HMAC-SHA256 / Razorpay Test Mode), dynamic late-fee calculation, and downloadable PDF receipts.
5. **Transparent Dispute & Refund Management:** Allow citizens to contest challans with supporting documents while Supervisors and Finance Officers adjudicate disputes and issue refunds.
6. **Role-Based Governance & Analytics:** Enforce strict Role-Based Access Control (RBAC), maintain immutable audit logs, and visualize real-time operational and financial analytics with Recharts.

---

## 3. System Architecture & Technology Stack

### 3.1 Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Frontend (React 18 + Vite + Tailwind CSS)"]
        LP[Landing / Login / Register Pages]
        CD[Citizen Dashboard]
        OD[Traffic Officer Dashboard]
        SD[Supervisor Dashboard]
        FD[Finance Officer Dashboard]
        AD[Administrator Dashboard]
        AX[Axios Client + JWT Interceptor]
        LP --> AX
        CD --> AX
        OD --> AX
        SD --> AX
        FD --> AX
        AD --> AX
    end

    subgraph Server["Backend (Node.js + Express.js REST API)"]
        MW["Security & Middleware\n(Helmet, CORS, Rate Limiter, JWT Auth, RBAC, Multer, Express Validator)"]
        CTRL["Controllers\n(Auth, Users, Vehicles, Reports, Challans, Payments, Disputes, Admin)"]
        SVC["Domain Services\n(ChallanService, PdfService, AuditService, NotificationService, SeedService)"]
        AX -->|HTTPS / JSON / Multipart| MW
        MW --> CTRL
        CTRL --> SVC
    end

    subgraph Storage["Data & Media Storage"]
        DB[(MongoDB / Mongoose ODM\n10 Collections + Indexes)]
        FS[Local Disk Storage\n/uploads/evidence & /uploads/disputes]
        PAY[Payment Gateway\nHMAC Simulated / Razorpay Test Mode]
        SVC --> DB
        MW --> FS
        CTRL --> PAY
    end
```

### 3.2 Technology Stack

| Layer | Technologies & Libraries | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React `18.3.1`, Vite `6.0.11`, Tailwind CSS `3.4.17`, React Router DOM `6.28.1` | Responsive SPA, Light/Dark Mode, Protected Role Routing |
| **UI & Charts** | `react-icons` (`5.4.0`), `recharts` (`2.15.0`), `axios` (`1.7.9`) | Government-style UI icons, interactive analytics, HTTP client |
| **Backend** | Node.js, Express.js `4.21.2`, `morgan`, `dotenv` | RESTful API server, logging, environment configuration |
| **Database** | MongoDB, Mongoose `8.9.5`, `mongodb-memory-server` (dev/test fallback) | Schema modeling, validation, indexing, aggregation pipelines |
| **Security** | `jsonwebtoken`, `bcryptjs`, `helmet`, `cors`, `express-rate-limit`, `express-validator` | JWT auth, password hashing, HTTP headers, rate limiting, input validation |
| **Files & PDFs** | `multer` (`1.4.5-lts.1`), `pdfkit` (`0.16.0`) | Evidence/dispute uploads (up to 25 MB), dynamic PDF Challans & Receipts |
| **Payments** | `razorpay` (`2.9.6`) + Node `crypto` HMAC-SHA256 | Razorpay Test Mode & cryptographically verified Simulated Gateway |

---

## 4. User Roles & Dashboards

TrafficGuard implements **5 distinct user roles**, each protected by `ProtectedRoute` on the frontend and `protect`, `authorize(...)`, and `requirePermission(...)` middleware on the backend.

### 4.1 Citizen (`citizen`) — `CitizenDashboard.jsx`
- Register and sign in; update profile and password.
- Add, edit, and delete personal vehicles (`Vehicle` registry).
- Submit traffic violation reports with image (`JPG`, `PNG`, `WebP`) and video (`MP4`, `WebM`, `MOV`) evidence.
- Track report progress across statuses and upload additional evidence when requested by an officer.
- View issued e-challans with live overdue late-fee breakdowns and download Challan PDFs.
- Pay fines via UPI, Card, or Net Banking (plus test failed-transaction simulation) and download Payment Receipt PDFs.
- Raise fine disputes with supporting images/PDFs and track reviewer decisions.
- Receive real-time in-app notifications.

### 4.2 Traffic Officer (`traffic_officer`) — `OfficerDashboard.jsx`
- View violation reports restricted to their `assignedRegions`.
- Inspect uploaded photo and video evidence in a modal viewer.
- Transition report statuses (`Under Review`, `Additional Information Requested`, `Approved`, `Rejected`), add verification comments, or escalate to a Supervisor.
- Automatically generate e-challans upon approval, manually issue challans for approved reports, or directly create new on-spot e-challans (`+ Issue New Challan`).
- View regional e-challan history, download Challan PDFs, and inspect regional analytics.

### 4.3 Supervisor (`supervisor`) — `SupervisorDashboard.jsx`
- Monitor regional Traffic Officers and view officer review/approval/rejection performance metrics.
- Review and resolve reports escalated by field officers (`escalatedToSupervisor`).
- Approve or waive challan fine decisions (`PUT /api/challans/:id/decision`).
- Adjudicate citizen disputes and authorize refunds on paid challans.
- Issue direct e-challans and audit system security logs.

### 4.4 Finance Officer (`finance_officer`) — `FinanceDashboard.jsx`
- Monitor all generated challans and live overdue late-fee accruals.
- Inspect the payment verification ledger (`Verified`, `Failed`, `Refunded`, `Created`) and download receipts.
- Process full or partial refunds on verified transactions (`POST /api/payments/:id/refund`), including supervisor-authorized dispute refunds.
- Review payment-related disputes.
- Export complete financial reconciliation statements as CSV files and analyze payment channel charts.

### 4.5 Administrator (`admin`) — `AdminDashboard.jsx`
- Manage all user accounts, create staff accounts (`traffic_officer`, `supervisor`, `finance_officer`, `admin`), assign badges and regions, and customize granular permissions (`ALL_PERMISSIONS`).
- Create and manage enforcement `Region` zones and assign regional Supervisors.
- Configure `FineSchedule` rules (base fine amount, daily late fee, maximum late fee cap, due window, and penalty points) for all 9 violation categories.
- View the complete vehicle registry, all violation reports, all system challans (including direct issuance), complete Recharts analytics, and security `AuditLog` entries.

---

## 5. Core Functional Workflows

### 5.1 Violation Reporting Workflow
**Supported Categories (9):**
1. Over Speeding
2. No Helmet
3. No Seat Belt
4. Signal Jumping
5. Wrong Parking
6. Driving Without License
7. Using Mobile While Driving
8. Triple Riding
9. Wrong Side Driving

**Report Status State Machine:**
```text
Submitted ──▶ Under Review ──▶ Additional Information Requested ──(Citizen Uploads Media)──▶ Under Review
                   │
                   ├──▶ Approved ──▶ Challan Generated
                   └──▶ Rejected (with mandatory rejectionReason)
```
Every submission generates a unique `REP-YYYY-XXXX` identifier, records an entry in `statusHistory`, auto-assigns an active regional Traffic Officer, and sends notifications.

### 5.2 Fine, Challan & Late Fee Management
- **Dual Issuance Modes:**
  1. **Report-Linked Issuance:** Automatic when an officer/supervisor approves a report (with `autoGenerateChallan: true`) or manual via **Issue Challan** on an `Approved` report.
  2. **Direct Issuance:** Authorized staff (`traffic_officer`, `supervisor`, `admin`) can click **`+ Issue New Challan`** to issue an e-challan directly from vehicle plate, violation category, and region.
- **Dynamic Late Fee Calculation (`backend/utils/lateFee.js`):**
  For `Unpaid` or `Disputed` challans past `dueDate`:
  $$\text{LateFee} = \min\big(\text{daysOverdue} \times \text{lateFeePerDay},\; \text{maxLateFee}\big)$$
  $$\text{TotalAmount} = \text{baseAmount} + \text{LateFee}$$
- **PDF Generation (`backend/services/pdfService.js`):** Streams formatted A4 Official E-Challan PDFs (`GET /api/challans/:id/pdf`) and Payment Receipt PDFs (`GET /api/payments/:id/receipt`) using `pdfkit`.

### 5.3 Payment Processing & Backend Verification
1. Frontend calls `POST /api/payments/create` with `{ challanId, paymentMethod }`. The backend recalculates `baseAmount + lateFeeAmount` from database records (never trusting client totals).
2. In **Simulated Mode** (default when Razorpay keys are blank), the server generates an HMAC-SHA256 signed order challenge (`orderId|paymentId|amount`). When **Razorpay Test Mode** keys (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`) are configured, the backend creates a live Razorpay test order and verifies both the HMAC signature and Razorpay payment fetch status (`captured` or `authorized`).
3. `POST /api/payments/verify` uses constant-time comparison (`crypto.timingSafeEqual`). Tampered signatures fail with HTTP `400`, mark the transaction `Failed`, and log `PAYMENT_SIGNATURE_INVALID` to `AuditLog`.
4. Simulated failed payment testing is explicitly supported (`simulateOutcome: 'failed'`) so failure handling and retry flows can be demonstrated safely.

### 5.4 Dispute & Refund Lifecycle
1. Citizen submits a dispute (`DSP-YYYY-XXXX`) on a challan with category (`Wrong Vehicle`, `Already Paid`, `False Violation`, `Incorrect Fine Amount`, `Other`), reason, description, and optional supporting evidence (`JPG`, `PNG`, `WebP`, `PDF`).
2. Unpaid challans transition to `Disputed` while under review.
3. Supervisors or Finance Officers review the dispute:
   - **Approved (Unpaid Challan):** Challan status updates to `Waived`.
   - **Approved (Paid Challan) + `authorizeRefund`:** Marks `refundAuthorized: true` and notifies Finance Officers.
   - **Rejected:** Reverts `Disputed` unpaid challan back to `Unpaid`.
4. Finance Officer processes the refund via `POST /api/payments/:id/refund`, generating `RFND-YYYY-XXXX` and updating the payment and challan to `Refunded` (or `Partially Refunded`).

---

## 6. Database Design (10 Mongoose Models)

```mermaid
erDiagram
    USER ||--o{ VEHICLE : owns
    USER ||--o{ VIOLATION_REPORT : submits
    REGION ||--o{ VIOLATION_REPORT : scopes
    VEHICLE ||--o{ VIOLATION_REPORT : referenced_in
    VIOLATION_REPORT ||--o| CHALLAN : generates
    FINE_SCHEDULE ||--o{ CHALLAN : prices
    REGION ||--o{ CHALLAN : belongs_to
    CHALLAN ||--o{ PAYMENT : settled_by
    CHALLAN ||--o{ DISPUTE : contested_by
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ AUDIT_LOG : performs
```

| # | Model (`backend/models/`) | Key Fields & Indexes |
| :--- | :--- | :--- |
| 1 | `User.js` | `name`, `email` (unique), `password` (`select: false`, bcrypt hashed), `phone`, `role` (`citizen`, `traffic_officer`, `supervisor`, `finance_officer`, `admin`), `badgeNumber`, `assignedRegions[]`, `permissions[]`, `isActive`, `lastLoginAt` |
| 2 | `Region.js` | `name` (unique), `code` (unique, uppercase), `city`, `state`, `description`, `supervisor` (`User`), `isActive` |
| 3 | `Vehicle.js` | `registrationNumber` (unique, uppercase regex), `owner` (`User`, indexed), `ownerName`, `vehicleType`, `makeModel`, `color`, `chassisNumber`, `insuranceValidTill`, `isVerified` |
| 4 | `FineSchedule.js` | `category` (unique), `code` (unique), `baseAmount`, `lateFeePerDay`, `maxLateFee`, `dueDays`, `penaltyPoints`, `isActive`, `updatedBy` |
| 5 | `ViolationReport.js` | `reportId` (unique), `reporter`, `vehicleRegistrationNumber`, `vehicle`, `vehicleType`, `violationCategory`, `region`, `location`, `violationDateTime`, `description`, `evidence[]`, `status`, `assignedOfficer`, `reviewedBy`, `escalatedToSupervisor`, `supervisorDecision`, `statusHistory[]`, `challan` |
| 6 | `Challan.js` | `challanNumber` (unique), `report` (unique sparse), `vehicleRegistrationNumber`, `vehicle`, `offenderUser`, `region`, `violationCategory`, `fineSchedule`, `baseAmount`, `lateFeeAmount`, `totalAmount`, `issueDate`, `dueDate`, `paymentStatus`, `paidAt`, `issuedBy`, `supervisorApproval` |
| 7 | `Payment.js` | `transactionId` (unique), `receiptNumber` (unique sparse), `challan`, `payer`, `amount`, `baseAmount`, `lateFeeAmount`, `gateway` (`razorpay_test` / `simulated`), `paymentMethod` (`UPI` / `Card` / `NetBanking`), `gatewayOrderId`, `gatewayPaymentId`, `gatewaySignature`, `status`, `refundStatus`, `refundAmount`, `refundId` |
| 8 | `Dispute.js` | `disputeId` (unique), `challan`, `citizen`, `category`, `reason`, `description`, `supportingEvidence[]`, `status`, `reviewedBy`, `decisionComments`, `refundAuthorized`, `refundProcessed` |
| 9 | `Notification.js` | `recipient` (`User`, indexed), `title`, `message`, `type`, `relatedEntity`, `isRead` |
| 10 | `AuditLog.js` | `actor`, `actorEmail`, `actorRole`, `action`, `resourceType`, `resourceId`, `details`, `ipAddress`, `userAgent` |

---

## 7. Security Implementation

1. **Authentication & Password Hashing:** Passwords hashed via `bcryptjs` (10 salt rounds) in `User.js` pre-save hook; JWT signed with configurable `JWT_SECRET` and `JWT_EXPIRES_IN`.
2. **Privilege Escalation Prevention:** Public registration (`POST /api/auth/register`) hardcodes `role: 'citizen'` regardless of client payload.
3. **Role-Based & Region-Scoped Authorization:**
   - Citizens can only read/modify their own vehicles, reports, challans, payments, and disputes.
   - Traffic Officers are restricted to reports and direct challan issuances inside their `assignedRegions`.
4. **HTTP & API Hardening:** `helmet` security headers, `cors` origin handling, `express-rate-limit` (500 req / 15 min global `/api`, 60 req / 15 min on `/api/auth/login` and `/api/auth/register`), and `express-validator` request schema checks.
5. **Upload Protection:** Multer enforces MIME allowlists (`jpeg`, `png`, `webp`, `mp4`, `webm`, `mov`, `avi` for evidence; images + `pdf` for disputes), random hex filenames, and `25 MB` max size limit.
6. **Audit Trail:** `auditService.js` records registrations, logins, profile updates, vehicle CRUD, report submissions/decisions, challan issuances, payment verifications/failures, refunds, disputes, and admin configuration changes.

---

## 8. RESTful API Endpoints Summary

*(Full payload details available in [API_DOCS.md](./API_DOCS.md))*

- **Auth (`/api/auth`):** `POST /register`, `POST /login`, `GET /me`, `PUT /profile`
- **Users (`/api/users`):** `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`
- **Vehicles (`/api/vehicles`):** `POST /`, `GET /`, `PUT /:id`, `DELETE /:id`
- **Reports (`/api/reports`):** `POST /`, `GET /`, `GET /:id`, `PUT /:id/status`, `POST /:id/evidence`
- **Challans (`/api/challans`):** `POST /`, `GET /`, `GET /:id`, `GET /:id/pdf`, `PUT /:id/decision`
- **Payments (`/api/payments`):** `POST /create`, `POST /verify`, `GET /history`, `GET /:id/receipt`, `POST /:id/refund`
- **Disputes (`/api/disputes`):** `POST /`, `GET /`, `PUT /:id/status`
- **Admin & Metadata (`/api/admin`):**
  - Public: `GET /regions/public`, `GET /fine-schedules/public`
  - Regions & Fines: `GET/POST /regions`, `PUT/DELETE /regions/:id`, `GET/POST /fine-schedules`
  - Analytics & Audit: `GET /dashboard`, `GET /analytics`, `GET /users`, `GET /audit-logs`
  - Notifications: `GET /notifications`, `PUT /notifications/:id/read`, `PUT /notifications/read-all`

---

## 9. Project File Inventory

### 9.1 Backend (`trafficguard/backend/`)
- **Server Entry:** `server.js`, `app.js`, `.env.example`
- **Config:** `config/db.js`, `config/constants.js`
- **Models:** `User.js`, `Vehicle.js`, `ViolationReport.js`, `Challan.js`, `FineSchedule.js`, `Payment.js`, `Dispute.js`, `Region.js`, `Notification.js`, `AuditLog.js`
- **Middleware:** `auth.js`, `upload.js`, `validate.js`, `errorHandler.js`
- **Routes & Controllers:** `auth`, `user`, `vehicle`, `report`, `challan`, `payment`, `dispute`, `admin`
- **Services & Utils:** `challanService.js`, `pdfService.js`, `auditService.js`, `notificationService.js`, `seedService.js`, `idGenerator.js`, `lateFee.js`
- **Scripts:** `scripts/seed.js`, `scripts/apiTest.js`

### 9.2 Frontend (`trafficguard/frontend/src/`)
- **Core:** `main.jsx`, `App.jsx`, `index.css`
- **Contexts:** `AuthContext.jsx`, `ThemeContext.jsx`, `ToastContext.jsx`
- **Services:** `api.js` (Axios + JWT interceptor + PDF blob downloader), `constants.js`
- **Layout & Pages:** `DashboardLayout.jsx`, `LandingPage.jsx`, `LoginPage.jsx`, `RegisterPage.jsx`
- **Dashboards:** `CitizenDashboard.jsx`, `OfficerDashboard.jsx`, `SupervisorDashboard.jsx`, `FinanceDashboard.jsx`, `AdminDashboard.jsx`
- **Reusable Components:** `AnalyticsCharts.jsx`, `ConfirmDialog.jsx`, `CreateChallanModal.jsx`, `EmptyState.jsx`, `EvidenceViewer.jsx`, `LoadingSpinner.jsx`, `Logo.jsx`, `Modal.jsx`, `PaymentModal.jsx`, `ProtectedRoute.jsx`, `StatCard.jsx`, `StatusBadge.jsx`

### 9.3 Workspace & VS Code Tooling
- `.vscode/tasks.json` (Build Frontend, Run Backend API Tests, Start Backend, Start Frontend, Parallel Start)
- `.vscode/launch.json` (Node.js debugger for `server.js`)

---

## 10. Setup, Compilation & Execution Guide (macOS & VS Code)

### 10.1 Environment Setup
```bash
cd trafficguard/backend
cp .env.example .env
```
Key `.env` variables:
- `PORT=5001`, `CLIENT_URL=http://localhost:5173`
- `MONGO_URI=mongodb://127.0.0.1:27017/trafficguard`
- `ALLOW_IN_MEMORY_DB=true` & `AUTO_SEED_IF_EMPTY=true` (enables automatic in-memory MongoDB + sample seed data when no local `mongod` service is running)
- `JWT_SECRET`, `PAYMENT_HMAC_SECRET`, optional `RAZORPAY_KEY_ID` & `RAZORPAY_KEY_SECRET`

### 10.2 Compiling & Running
- **Compile Frontend Production Bundle:**
  ```bash
  cd trafficguard/frontend
  npm run build
  ```
- **Run in VS Code:**
  - Press `Cmd + Shift + P` → **Tasks: Run Task** → **Start TrafficGuard (Backend + Frontend)**, **or**
  - Open two split terminals (`Ctrl + ~` then `Cmd + \`) and run `npm run dev` in `trafficguard/backend` and `npm run dev` in `trafficguard/frontend`.
  - Access the application at **http://localhost:5173**.

### 10.3 Seeded Demo Credentials (Password: `Traffic@123`)

| Role | Email | Dashboard Route |
| :--- | :--- | :--- |
| Citizen | `citizen@trafficguard.gov` | `/dashboard/citizen` |
| Traffic Officer (Central/South) | `officer@trafficguard.gov` | `/dashboard/officer` |
| Traffic Officer (North/East) | `officer.north@trafficguard.gov` | `/dashboard/officer` |
| Supervisor | `supervisor@trafficguard.gov` | `/dashboard/supervisor` |
| Finance Officer | `finance@trafficguard.gov` | `/dashboard/finance` |
| Administrator | `admin@trafficguard.gov` | `/dashboard/admin` |

---

## 11. Testing & Verification Results

### 11.1 Automated Backend Integration Suite (`npm test` in `trafficguard/backend`)
Verified **13 end-to-end test scenarios** against an isolated in-memory MongoDB database:
1. Health check & public metadata endpoints
2. Citizen registration & privilege-escalation prevention (forced `citizen` role)
3. JWT login across all 5 roles
4. Role-based authorization guards (HTTP `403` on unauthorized routes)
5. Vehicle registration & ownership association
6. Violation report submission with multipart PNG evidence upload
7. Regional officer isolation (officer outside region blocked with `403`)
8. Officer verification → Additional info request → Citizen evidence upload → Approval & auto-challan generation
9. Challan PDF streaming (`%PDF` header validation)
10. Payment order creation → Tampered HMAC signature rejection (`400`) → Valid backend payment verification → Receipt PDF streaming (`%PDF`)
11. Dispute submission → Supervisor approval + refund authorization → Finance Officer refund processing
12. Administrator dashboard & Recharts analytics aggregation
13. Direct challan issuance (without prior report) & regional officer jurisdiction enforcement

### 11.2 Frontend Build (`npm run build` in `trafficguard/frontend`)
- Vite production build completed with **536 modules transformed** and **0 errors**, generating `dist/index.html` and bundled JS/CSS assets.

---

## 12. Future Enhancements
- Cloud object storage integration (AWS S3 / Cloudinary) for multi-instance media scaling.
- Automatic Number Plate Recognition (ANPR) using OCR/vision models on uploaded evidence.
- SMS / Email / WhatsApp alert integration (Twilio / SendGrid) alongside in-app notifications.
- Map-based violation heatmaps using Leaflet or Google Maps API.
- Automated daily cron jobs for overdue challan reminders.
