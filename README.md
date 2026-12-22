# Loan Portal

A full-stack loan origination portal where **customers** apply for loans and upload documents, and **bankers** review, request documents, approve, or reject applications.

This repository is a monorepo-style umbrella containing two independent Git submodules:

| Submodule | Path | Stack | Description |
|---|---|---|---|
| [loan-application-backend](https://github.com/clivememela/loan-application-backend) | `loan-application-backend/` | Java 21, Spring Boot 4, Spring Security, JWT, PostgreSQL, Gradle | REST API for auth, loan applications, documents, notifications, and audit logging |
| [loan-portal-ui](https://github.com/clivememela/loan-portal-ui) | `loan-portal-ui/` | Angular 22, TypeScript, Tailwind CSS, Angular Material | Customer and banker web UI |

## Repository structure

```
Loan-Portal/
├── .gitmodules                  # submodule definitions
├── loan-application-backend/    # Spring Boot API (submodule)
│   └── src/main/java/za/co/titandynamix/backend/
│       ├── controller/          # Auth, Loan, Document, Notification REST endpoints
│       ├── service/             # Loan application workflow logic
│       ├── entity/              # JPA entities (User, LoanApplication, LoanDocument, ...)
│       ├── repository/          # Spring Data JPA repositories
│       ├── security/            # JWT auth filter, service, user details
│       └── dto/                 # Request/response DTOs
└── loan-portal-ui/              # Angular SPA (submodule)
    └── src/app/
        ├── core/                # API URL config, guards, interceptors, services, models
        ├── features/
        │   ├── auth/            # Login & register pages
        │   ├── customer/        # Customer dashboard & loan application form
        │   ├── banker/          # Banker dashboard & loan review dialog
        │   └── home/            # Landing page
        └── shared/components/   # Navbar, footer, application workflow UI
```

## Cloning

Because the projects are submodules, clone with:

```bash
git clone --recurse-submodules https://github.com/clivememela/Loan-Portal.git
cd Loan-Portal
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

To pull the latest changes across the umbrella repo and all submodules:

```bash
git pull
git submodule update --remote --merge
```

## Prerequisites

- **JDK 21** — for the backend
- **Node.js + npm** — for the UI (see `loan-portal-ui/package.json` for the pinned npm version)
- **PostgreSQL** — database `loan_portal_db`
- **Docker** — optional, for the Testcontainers integration test and containerised deployment

## Quick start

### 1. Database

Create a PostgreSQL database named `loan_portal_db`.

### 2. Backend (`loan-application-backend/`)

```bash
cd loan-application-backend
export DB_URL='jdbc:postgresql://localhost:5432/loan_portal_db'
export DB_USERNAME='postgres'
export DB_PASSWORD='your-local-database-password'
export JWT_SECRET="$(openssl rand -base64 32)"   # must be >= 256 bits
./gradlew bootRun
```

The API listens on `http://localhost:8080`. See the [backend README](loan-application-backend/README.md) for full configuration details.

### 3. Frontend (`loan-portal-ui/`)

```bash
cd loan-portal-ui
npm ci
npm start
```

The app is served at `http://localhost:4200` and talks to the API at `http://localhost:8080/api` by default. See the [UI README](loan-portal-ui/README.md) for how to point it at a different backend.

## Loan workflow

Applications move through these states:

```
SUBMITTED ──► UNDER_REVIEW ──► APPROVED  (terminal)
     │             │
     │             ├──► DOCS_REQUIRED ──► (customer resubmits) ──► UNDER_REVIEW
     │             │
     └─────────────┴──► REJECTED  (terminal)
```

- Customers register, submit loan applications with supporting documents, and can resubmit documents (with remarks) when asked.
- Bankers review submissions, request documents, approve, or reject. Every action is recorded in an audit log visible to both parties.
- Loan documents are visible to the owning customer and the assigned banker; bankers can also access unassigned applications.

## Authentication & security

- JWT-based auth (`io.jsonwebtoken` / JJWT). Tokens expire after `JWT_EXPIRATION_MS` (default 24h).
- Public registration creates **customer** accounts only — banker accounts must be provisioned administratively.
- Spring Security protects all `/api/**` routes except auth endpoints; role-based checks distinguish `CUSTOMER` and `BANKER`.
- Never commit `JWT_SECRET` or database credentials.

## Docker (full app)

The root `docker-compose.yml` runs the full stack (Postgres + backend + frontend) using the submodule build contexts.

```bash
cp .env.example .env          # optional: override defaults
docker compose up --build
```

Services / ports (defaults):
- Frontend (nginx, serves the Angular app and proxies `/api` to backend): `http://localhost:4200`
- Backend (Spring Boot API): `http://localhost:8080` (health: `GET /api/auth/health`)
- Postgres: `localhost:5432` (db `loan_portal_db`)

Notes:
- The frontend uses a relative API base (`/api`). In Docker, nginx proxies `/api/*` to the `backend` service; in local dev (`npm start`) the Angular dev-server proxy (`proxy.conf.json`) does the same.
- Set a real `JWT_SECRET` in `.env` for anything beyond local dev.
- Uploaded document size limit is aligned to 30MB (backend + nginx).

## Development commands

**Backend** (`loan-application-backend/`):

```bash
./gradlew bootRun     # run the API
./gradlew test        # run tests (one test needs Docker for Testcontainers)
```

**Frontend** (`loan-portal-ui/`):

```bash
npm start             # dev server on :4200
npm run build         # production build to dist/
npm run check         # format check + coverage (>=80%) + build
npm run coverage      # unit tests with HTML coverage report
npm run format        # prettier
```

## Submodule workflows

Each submodule is a normal Git repo — commit and push inside it independently:

```bash
cd loan-application-backend   # or loan-portal-ui
git add -A && git commit -m "..." && git push
cd ..
git add loan-application-backend   # record the new submodule pointer
git commit -m "Bump backend submodule"
git push
```

## License

Private / practice project — all rights reserved.
