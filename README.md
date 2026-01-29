# StartupPerks – Startup Benefits & Deals Platform

## Project Overview

StartupPerks is a backend-driven platform designed to provide **exclusive SaaS deals and benefits** to startups, founders, and early-stage teams. The system manages users, deals, claims, and admin operations with strong authentication and authorization rules.

This repository currently contains **only the backend implementation**, but it is architected to support a full-stack application with a Next.js frontend.


## Tech Stack

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose ODM
* JWT Authentication

### Planned Frontend (Not Implemented)

* Next.js (App Router)
* TypeScript
* Tailwind CSS
* Framer Motion / GSAP for animations



## Folder Structure


backend/
│── src/
│   ├── app.js
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── adminAuthController.js
│   │   ├── adminController.js
│   │   └── dealController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── adminMiddleware.js
│   └── models/
│       ├── User.js
│       ├── Deal.js
│       └── Claim.js
│
│── package.json
│── package-lock.json


## Core Entities

### User

* Email
* Password (hashed)
* Verification status
* Role (user / admin)

### Deal

* Title
* Description
* Category
* Access type (public / locked)
* Eligibility requirements

### Claim

* User reference
* Deal reference
* Claim status (pending / approved / rejected)
* Timestamps


## End-to-End Application Flow

1. User registers or logs in
2. JWT token is issued
3. User fetches available deals
4. Locked deals require verified users
5. User claims an eligible deal
6. Claim status is tracked in the dashboard
7. Admin reviews and updates claim status


## Authentication & Authorization

### Authentication

* JWT-based authentication
* Token required in Authorization header

### Authorization Rules

* Only authenticated users can claim deals
* Unverified users cannot claim locked deals
* Admin-only routes protected using admin middleware



## Deal Claim Flow (Internal Logic)

1. User sends claim request
2. Auth middleware validates JWT
3. Deal access level is checked
4. User verification status is validated
5. Claim is created with `pending` status
6. Admin can approve or reject claims

## API Endpoints Overview

### Authentication

* `POST /api/auth/register`
* `POST /api/auth/login`

### Deals

* `GET /api/deals`
* `GET /api/deals/:id`
* `POST /api/deals` (Admin only)

### Claims

* `POST /api/claims`
* `GET /api/claims/user`

### Admin

* `POST /api/admin/login`
* `GET /api/admin/claims`
* `PATCH /api/admin/claims/:id`



## Frontend ↔ Backend Interaction (Planned)

The frontend will communicate with the backend using REST APIs.

Frontend responsibilities:

* UI rendering
* Animations and transitions
* Token storage
* API consumption

Backend responsibilities:

* Business logic
* Authentication & authorization
* Data validation
* Persistence and scalability



## Known Limitations

* Frontend not implemented
* No rate limiting
* No refresh token strategy
* Minimal logging
* Basic role management


## Improvements for Production Readiness

* Add refresh tokens
* Implement role-based access control (RBAC)
* Add request rate limiting
* Improve error logging and monitoring
* Add API documentation (Swagger)
* Deploy using Docker and CI/CD pipeline



## UI & Performance Considerations (Future Scope)

* Skeleton loaders
* Page transitions
* Motion-based feedback
* Optimized API caching
* Lazy loading components


## Setup Instructions

```bash
cd backend
npm install
npm start
```

Make sure MongoDB is running and environment variables are configured.



## Conclusion

This project demonstrates **clean backend architecture**, proper **authentication and authorization**, and **scalable design thinking** suitable for a production-grade startup platform. The backend is ready to be integrated with a modern animated frontend built using Next.js.
