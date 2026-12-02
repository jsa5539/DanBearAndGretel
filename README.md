# DanBear & Gretel (단곰이와 그레텔)

**2026 Spring Semester Capstone Design Project** — A **taxi-sharing mobile application** based on Dankook University email verification.

The application matches users traveling to the same destination or along similar routes and provides BLE-based proximity verification, real-time chat, and distance-based fare splitting.

---

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [System Architecture](#system-architecture)
3. [Core Domains](#core-domains)
4. [Directory Structure](#directory-structure)
5. [Prerequisites](#prerequisites)
6. [Environment Variables](#environment-variables)
7. [Local Setup](#local-setup)
8. [Database Migration](#database-migration)
9. [API Overview](#api-overview)
10. [Related Documentation](#related-documentation)

---

## Technology Stack

| Layer | Technology |
|------|------|
| **Client** | Flutter (Dart 3.11+), `image_picker`, `flutter_blue_plus`, `geolocator` |
| **API Server** | Node.js, Express 5, JWT authentication, `express-rate-limit` |
| **Database** | PostgreSQL 15 (PostGIS Docker image, Docker Compose) |
| **Object Storage** | Supabase Storage (profile and taxi meter images) |
| **External APIs** | TMAP Open API (POI search), Google Gemini (taxi meter OCR) |
| **Real-time Communication** | SSE (Server-Sent Events) — real-time chat reception |
| **Email** | Nodemailer (SMTP, university email verification) |
| **Map / Navigation** | TMAP Mobile SDK (`plugins/tmap_ui_sdk`, `plugins/flutter_navi_sdk`) |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Flutter Mobile App"]
        UI[Feature Screens]
        BLE[BLE Proximity Service]
        IMG[image_picker]
    end

    subgraph API["Express API Server"]
        AUTH[JWT Auth Middleware]
        REST[REST Controllers]
        SSE[SSE Chat Stream]
    end

    subgraph Data["Data & External Services"]
        PG[(PostgreSQL)]
        SB[(Supabase Storage)]
        TMAP[TMAP Open API]
        GEMINI[Google Gemini API]
        SMTP[SMTP Mail Server]
    end

    UI -->|HTTP REST| AUTH --> REST
    UI -->|SSE GET /messages/stream| SSE
    UI -->|Multipart Upload| REST
    BLE -->|Presence API| REST
    IMG -->|Multipart Upload| REST

    REST --> PG
    REST --> SB
    REST --> TMAP
    REST --> GEMINI
    REST --> SMTP
    SSE --> PG
```

### Communication Patterns

| Feature | Client → Server | Server → Client |
|------|-----------------|-----------------|
| Authentication, reservations, settlement | REST (`POST` / `GET` / `PUT`) | JSON response |
| Chat message transmission | `POST /api/chats/.../messages` | — |
| Real-time chat reception | `GET .../messages/stream` (SSE) | `event: message`, `event: presence` |
| Image upload | `multipart/form-data` (`multer`) | Public URL |
| Place search | `GET /places/search?q=` | TMAP POI proxy |

---

## Core Domains

### 1. Authentication (Auth)

- User registration and login using Dankook University email addresses (`@dankook.ac.kr`)
- Email verification code generation, delivery, and validation (hashed storage, TTL, and attempt limits)
- API authorization using JWT Bearer tokens

### 2. Reservation

- Taxi-sharing reservations based on departure location, destination, and departure time
- User matching ranked by estimated detour distance (`detour_meters`) calculated using the Haversine formula
- Reservation lifecycle: `READY` → `MATCHED` → `RUNNING` → `COMPLETED`

### 3. BLE Proximity Matching

- BLE-based proximity verification after the reservation creator selects fellow passengers
- Participant and drop-off information management through the `reservation_bluetooth_participants` table

### 4. Chat

- Reservation-specific chat rooms with persistent message storage in PostgreSQL
- Real-time message and user presence synchronization through unidirectional SSE push communication

### 5. Settlement

- Proportional fare splitting for each travel segment based on straight-line distances calculated using the Haversine formula
- Taxi meter image upload by the last passenger to exit, followed by fare recognition using Google Gemini OCR
- Balance transfers and settlement using in-app user balances (`balance`)

### 6. Media (Image)

- Image selection from the gallery or camera using `image_picker`
- Image uploads to Supabase Storage through `multer` (up to 5 MB, supporting JPG, PNG, HEIC, etc.)

---

## Directory Structure

```text
dangretel/
├── backend/                    # Node.js REST API server
│   ├── db/
│   │   ├── schema.sql          # DDL schema definitions
│   │   └── migrate.js          # Schema migration script
│   └── src/
│       ├── index.js            # Express application entry point
│       ├── controllers/        # HTTP request handlers
│       ├── services/           # Business logic
│       ├── routes/             # Route definitions
│       ├── middleware/         # JWT authentication and middleware
│       ├── db/                 # Database connection and schema management
│       ├── lib/                # Supabase client
│       └── utils/              # Email delivery and utility functions
│
├── frontend/                   # Flutter mobile client
│   └── lib/
│       ├── main.dart           # Application entry point
│       ├── core/               # Authentication tokens and shared widgets
│       ├── data/               # Shared constants (colors, etc.)
│       └── features/           # Feature-first modules
│           ├── auth/           # Login, registration, email verification
│           ├── home/           # Home screen and TMAP integration
│           ├── route_search/   # Place search
│           ├── nearby_mate_list/    # Available passenger list
│           ├── nearby_mate_detail/  # Reservation details and creation
│           ├── bluetooth/      # BLE proximity matching
│           ├── chat/           # Reservation chat (SSE)
│           ├── settle_up/      # Intermediate and final drop-off settlement
│           └── setting/        # Profile, balance top-up, and settings
│
├── plugins/                    # Local Flutter plugins
│   ├── tmap_ui_sdk/            # TMAP Map UI SDK
│   └── flutter_navi_sdk/       # TMAP Navigation SDK
│
├── docker-compose.yml          # Local PostgreSQL (PostGIS) container
├── .env.example                # Docker database environment template
└── README.md
```

### Frontend Feature Module Convention

Each `features/<domain>/` directory is organized according to its responsibilities.

| Subdirectory | Responsibility |
|---------------|------|
| `screens/` | Full-screen UI components for individual routes |
| `widgets/` | Screen-specific and reusable widgets |
| `services/` | REST API clients |
| `models/` | Domain models and calculation logic |

---

## Prerequisites

| Tool | Version / Notes |
|------|-----------|
| Node.js | 18+ |
| Flutter SDK | 3.x (refer to the SDK constraints in `frontend/pubspec.yaml`) |
| Docker Desktop | Required when using a local database |
| TMAP API Key | Separate keys for Open API (backend) and Mobile SDK (frontend) |
| Supabase Project | Image storage bucket |
| Google Gemini API Key | Taxi meter OCR (optional) |

---

## Environment Variables

### Backend (`backend/.env`)

Copy `backend/.env.example` and configure the required environment variables.

| Variable | Description |
|------|------|
| `DATABASE_URL` | PostgreSQL connection string |
| `BASE_URL`, `PORT` | API server address and port (default: `3000`) |
| `JWT_SECRET_KEY`, `JWT_EXPIRES_IN` | JWT signing key and expiration time in seconds |
| `TMAP_API_KEY` | TMAP Open API key for POI search |
| `MAIL_*` | SMTP configuration for email verification |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_PROFILE_BUCKET` | Image storage configuration |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Taxi meter fare recognition using OCR |

### Frontend (`frontend/.env`)

Copy `frontend/.env.example` and configure the required environment variables.

| Variable | Description |
|------|------|
| `BASE_URL` | Backend API base URL |
| `TMAP_API_KEY` | TMAP Mobile SDK key (separate from the backend key) |

**When connecting a physical device**, set `BASE_URL` using the host PC's LAN IPv4 address.

For Android emulators, `http://10.0.2.2:3000` is generally used.

---

## Local Setup

### 1. Database (Docker)

```bash
# Project root directory
cp .env.example .env
docker compose up -d
```

### 2. Backend

```bash
cd backend
cp .env.example .env   # Configure DATABASE_URL and other variables
npm install
node db/migrate.js     # Run on initial setup or after schema changes
npm run dev            # node --watch src/index.js
```

Health check: `GET http://localhost:3000/health`

### 3. Frontend

```bash
cd frontend
cp .env.example .env   # Configure BASE_URL and TMAP_API_KEY
flutter pub get
flutter run            # Run on a connected emulator or physical device
```

To run the web version:

```bash
flutter run -d chrome
```

A mobile environment is recommended for BLE and TMAP SDK functionality.

---

## Database Migration

If table-related errors occur after modifying the database schema, rerun the migration script.

```bash
cd backend
node db/migrate.js
```

The migration script executes `schema.sql` using the `pg` client and maintains idempotency through `CREATE TABLE IF NOT EXISTS` and `ADD COLUMN IF NOT EXISTS` statements.

Additional schema requirements, including columns related to chat, proximity matching, and settlement, are handled by `ensure*Schema` modules during server startup.

### Main Database Tables

| Table | Purpose |
|--------|------|
| `users` | User accounts, profiles, and balances |
| `email_verifications` | Email verification codes |
| `reservations` | Taxi-sharing reservations, coordinates, and status |
| `reservation_bluetooth_participants` | BLE participants, drop-off distances, and settlement information |
| `chat_messages` | Reservation chat messages |
| `reservation_settlements` | Settlement requests and total fares |
| `payments` | Taxi meter image URLs |

---

## API Overview

Base URL: `{BASE_URL}`

Endpoints requiring authentication use the `Authorization: Bearer <JWT>` header.

| Prefix | Main Endpoints | Description |
|--------|-----------------|------|
| `/auth` | `POST /signup`, `/login`, `/email/send-code`, `/email/verify-code` | Authentication |
| `/api/user` | `GET/PUT /profile`, `POST /charge` | Profile and balance top-up |
| `/api/reservations` | `POST /create`, `GET /all`, `GET /active-match` | Reservation CRUD and matching |
| `/api/bluetooth` | `POST /confirm`, `/proximity/:id/*` | BLE proximity matching |
| `/api/chats` | `GET/POST .../messages`, `GET .../stream` | Real-time chat (SSE) |
| `/api/settle` | `POST .../dropoff`, `/request`, `/transfer` | Fare settlement |
| `/api/image` | `POST /profile/upload`, `/taxi_meter/upload`, `/extract` | Image management |
| `/places/search` | `GET ?q=` | TMAP POI search proxy |
| `/health` | `GET` | Server and database health status |

---

## Related Documentation

| File | Description |
|------|------|
| [`backend/.env.example`](backend/.env.example) | Backend environment variable template |
| [`frontend/.env.example`](frontend/.env.example) | Frontend environment variable template |
| [`backend/README_RENDER.md`](backend/README_RENDER.md) | Render deployment and email verification security guide |
| [`backend/db/schema.sql`](backend/db/schema.sql) | Database schema DDL |

---
## Development Team & Personal Contributions

This project was developed by a team of three students
as part of a university capstone design course.

Instead of dividing responsibilities strictly into
frontend and backend development, we adopted a
feature-based approach to task allocation.

### My Responsibilities

- Integration of TMAP API and Mobile SDK
- Implementation of route search functionality
- Storage and management of route information in the database
- Implementation of distance-based fare splitting logic
- Implementation of balance transfer functionality
- Sorting and displaying available taxi-sharing reservations
- Implementation of chat functionality and UI interactions

### Repository & Contribution History

- [Original Repository](https://github.com/kairosdumble/DanBearAndGretel)
- [My Commit History](https://github.com/kairosdumble/DanBearAndGretel/commits/main/?author=jsa5539)

> This repository is a fork of the original team project,
> maintained for personal portfolio purposes.
## License

Capstone Design Project — For academic and non-commercial purposes.
