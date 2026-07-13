# FitQuest - Full Stack Architecture Design

This document details the architectural decisions and directory layouts for **FitQuest**. It is designed to scale from prototype to high-traffic production environments, following the standards of modern startups and product companies.

## Core Pillars
1. **Frontend**: Next.js 15 App Router, React 19, TypeScript, Tailwind CSS v4, and Shadcn UI. It uses a **Modular Feature-based** layout.
2. **Backend**: Node.js Express.js server, TypeScript, and Mongoose (MongoDB). It uses a **Layered Controller-Service-Repository** pattern.
3. **API Contracts & Validation**: Enforced at runtime via **Zod** on both sides.

---

## 1. Frontend Architecture (Next.js 15 App Router)

Located in `frontend/src/`. The frontend uses a hybrid architecture:
- **`app/`**: Used strictly for routing, layouts, and page definitions. Keep pages thin (they just render layout/components).
- **`components/`**: Houses global, highly reusable components:
  - `ui/`: Raw shadcn primitive components (buttons, dialogs, inputs).
  - `common/`: Global shell items (Header, Sidebar, Footer).
  - `feedback/`: Loaders, placeholders, skeletons.
- **`features/`**: Feature-centric modules (e.g. `auth/`, `workouts/`, `quests/`). Each feature encapsulates its own:
  - `components/`: Specific widgets (e.g. `LoginForm.tsx`).
  - `hooks/`: Local hooks (e.g. `useWorkoutTimer.ts`).
  - `services/`: Fetch endpoints (e.g. `authApi.ts`).
  - `store/`: Local Zustand stores or query queries.
  - `schemas/`: Zod payload validation rules.

### Benefits
- **Locality**: Keeps all code for a single feature side-by-side, making refactoring and feature-scoped deletions clean.
- **Minimal Global Pollution**: Prevents global hooks/components directories from turning into "junk drawers".

---

## 2. Backend Architecture (Express.js Layered Architecture)

Located in `backend/src/`. The backend is split into distinct horizontal layers:
1. **Routing Layer (`routes/`)**: Exposes endpoint definitions and registers validators and auth middlewares.
2. **Validator Layer (`validators/`)**: Zod schema middleware validating input bodies and headers before hitting handlers.
3. **Controller Layer (`controllers/`)**: Reads parameters, invokes services, and sends back appropriate HTTP status codes and JSON payloads.
4. **Service Layer (`services/`)**: The core domain logic. Performs calculations, coordinates notifications, and orchestrates workflows.
5. **Repository Layer (`repositories/`)**: Abstract database queries. All direct Mongoose query calls (`User.findOne`, etc.) reside here, ensuring that database implementation details do not leak into the business logic.
6. **Mongoose Models (`models/`)**: Defines database schemas.

### Benefits
- **Testability**: Services and repositories can be unit-tested individually with mocked dependencies.
- **Swapability**: If you decide to migrate from Mongoose/MongoDB to PostgreSQL/Prisma, only the repository layer needs modification.
