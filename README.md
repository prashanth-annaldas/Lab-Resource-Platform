# Lab Resource Platform

A full-stack campus and cross-institution laboratory resource management platform for equipment scheduling, live utilization tracking, maintenance and calibration workflows, inter-institution sharing, department billing, and real-time notifications.

---

## Architecture & Repository Structure

```text
Lab-Resource-Platform/
├── lab-resource-platform-backend/    # Spring Boot 4 (Java 17) REST & WebSocket API
├── lab-resource-platform-frontend/   # React 19 + Vite SPA
├── ER_Diagrams/                      # Database Entity-Relationship diagrams
└── README.md
```

---

## Tech Stack

### Backend (`lab-resource-platform-backend`)
- **Framework:** Spring Boot 4.1.1 (Java 17, Maven)
- **Database & ORM:** PostgreSQL (Supabase compatible), Spring Data JPA / Hibernate
- **Security & Auth:** Spring Security, JWT (`jjwt`), Clerk JWKS / OAuth2 Resource Server
- **Real-Time & Messaging:** Spring WebSocket (`/ws/utilization`), Apache Kafka (Aiven SASL/SSL)
- **Caching:** Spring Cache (with Redis configuration support)
- **Notifications:** EmailJS REST API, Firebase Admin SDK (push notifications)
- **Reporting & Exports:** Apache POI (Excel `.xlsx`), OpenPDF (`.pdf`)
- **Containerization:** Multi-stage `Dockerfile` (Maven + Eclipse Temurin JRE 25)

### Frontend (`lab-resource-platform-frontend`)
- **Framework:** React 19, Vite 8, React Router 7
- **Authentication:** Clerk (`@clerk/react`) & JWT
- **HTTP & Real-Time:** Axios, WebSocket client
- **Visualization:** Recharts, D3
- **Notifications & UI:** Firebase Web Push, React Toastify, React Icons
- **Deployment:** Vercel (`vercel.json` SPA rewrites) / Render Static Site

---

## Key Features & Modules

- **Role-Based Access Control (RBAC):** Dedicated workflows and dashboards for `RESEARCHER_STUDENT`, `LAB_TECHNICIAN`, `LAB_MANAGER`, `DEPARTMENT_HEAD`, `INSTITUTION_ADMINISTRATOR`, and `SYSTEM_ADMINISTRATOR`.
- **Institution Hierarchy:** Manage institutions, colleges, and departments.
- **Equipment & Bookings:** Equipment catalog, availability schedules, booking requests, approvals, and booking history.
- **Live Utilization:** Real-time equipment utilization monitoring streamed over WebSockets.
- **Maintenance & Calibration:** Maintenance requests, work orders, technician access requests, and calibration tracking.
- **Cross-Institution Sharing:** Equipment discovery across institutions, sharing agreements, external access requests, and sharing analytics.
- **Billing & Chargebacks:** Department budget allocations, usage charges, chargebacks, invoice generation, and financial analytics.
- **Reports & Analytics:** Interactive charts and exportable PDF/Excel reports.
- **Notifications:** Event-driven notifications via Kafka, email delivery via EmailJS, browser push notifications via Firebase, and per-user notification preferences.

---

## Prerequisites

- **Java:** JDK 17+ (or Maven Wrapper `./mvnw` / `mvnw.cmd`)
- **Node.js:** Node 18+ and `npm`
- **Database:** PostgreSQL (local or Supabase)
- **Optional Services:** Clerk account, Kafka cluster (or local broker), Firebase project, EmailJS account, Redis

---

## Local Setup

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd lab-resource-platform-backend
   ```
2. Copy `.env.example` to `.env` and fill in your local credentials:
   ```bash
   cp .env.example .env
   ```
   Configure at minimum:
   - `SPRING_DATASOURCE_URL` / `SUPABASE_DB_URL`, username, and password
   - `JWT_SECRET` (Base64-encoded 256-bit secret)
   - `CLERK_ISSUER` and `CLERK_JWKS_URL` (if using Clerk)
   - `CORS_ALLOWED_ORIGINS` (include `http://localhost:5173`)
   - Optional: `EMAILJS_*`, `KAFKA_*`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
   On Windows PowerShell:
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```
   The backend starts on `http://localhost:8080` by default.

### 2. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd lab-resource-platform-frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env` and configure your environment variables:
   ```bash
   cp .env.example .env
   ```
   - `VITE_API_BASE_URL=http://localhost:8080`
   - `VITE_CLERK_PUBLISHABLE_KEY=...`
   - `VITE_WS_BASE_URL=ws://localhost:8080/ws/utilization`
   - `VITE_FIREBASE_VAPID_KEY=...` (if using push notifications)
4. Start the development server:
   ```bash
   npm run dev
   ```
   The frontend starts on `http://localhost:5173`.

---

## Build & Deployment

### Backend (Docker)
```bash
cd lab-resource-platform-backend
docker build -t lab-resource-platform-backend .
docker run -p 8080:8080 --env-file .env lab-resource-platform-backend
```

### Frontend (Production Build)
```bash
cd lab-resource-platform-frontend
npm run build
```
The production bundle is output to `dist/` and includes `vercel.json` for SPA routing.

---

## ER Diagrams

Entity-relationship diagrams for the core domains are available in `ER_Diagrams/`:
- `ER - Users, Roles & Institutions.jpg`
- `ER - Equipment, Booking & Utilization.jpg`
- `ER - Maintenance, Sharing, Billing & Notification.jpg`
