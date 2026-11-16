# FrontDesk

**The business-to-digital platform for small and local businesses.**

> Import your business → structure it → publish it → connect with customers → run it from one place.

<!-- Badges -->
![Version](https://img.shields.io/badge/version-v0.1.0-0f172a?style=flat-square)
![API](https://img.shields.io/badge/API-v1-2563eb?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-61dafb?style=flat-square&logo=react)
![Fastify](https://img.shields.io/badge/Fastify-5-000000?style=flat-square&logo=fastify)
![Prisma](https://img.shields.io/badge/Prisma-5.14-2d3748?style=flat-square&logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql)
![TypeScript](https://img.shields.io/badge/TypeScript-5.4-3178c6?style=flat-square&logo=typescript)
![Tests](https://img.shields.io/badge/tests-Vitest%20%2B%20Playwright-6e9f18?style=flat-square)

FrontDesk is a **modular monolith** with a **Next.js dashboard and storefront** on the front and a **Fastify + Prisma API** on the back. It combines a business importer, catalog, visual website builder, public storefront, QR entry points, enquiries, customers, orders, payments, bookings, media, knowledge, AI copiloting, proactive insights, automations, and notifications into one multi-tenant product.

The core idea is simple: **business data is the source of truth, and every surface — website, QR, storefront, AI, automations — reads from it.** The website is not a separate copy of the business.

---

## Table of contents

- [1. What FrontDesk is](#1-what-frontdesk-is)
- [2. Product at a glance](#2-product-at-a-glance)
- [3. Core concepts](#3-core-concepts)
- [4. System architecture](#4-system-architecture)
- [5. Feature catalog](#5-feature-catalog)
- [6. Features in detail](#6-features-in-detail)
  - [6.1 Accounts, workspaces, and tenant isolation](#61-accounts-workspaces-and-tenant-isolation)
  - [6.2 Business profiles and capabilities](#62-business-profiles-and-capabilities)
  - [6.3 Onboarding and first-time setup](#63-onboarding-and-first-time-setup)
  - [6.4 Owner dashboard](#64-owner-dashboard)
  - [6.5 Business importer](#65-business-importer)
  - [6.6 Catalog and inventory](#66-catalog-and-inventory)
  - [6.7 Services and offers](#67-services-and-offers)
  - [6.8 Website designer](#68-website-designer)
  - [6.9 Theme engine](#69-theme-engine)
  - [6.10 Website templates and section packs](#610-website-templates-and-section-packs)
  - [6.11 Creator studio for design assets](#611-creator-studio-for-design-assets)
  - [6.12 Publishing and versioning](#612-publishing-and-versioning)
  - [6.13 Media and asset management](#613-media-and-asset-management)
  - [6.14 Public storefront and QR](#614-public-storefront-and-qr)
  - [6.15 Enquiries and inbox](#615-enquiries-and-inbox)
  - [6.16 Customers and CRM](#616-customers-and-crm)
  - [6.17 Orders](#617-orders)
  - [6.18 Payments](#618-payments)
  - [6.19 Bookings and appointments](#619-bookings-and-appointments)
  - [6.20 Notifications and preferences](#620-notifications-and-preferences)
  - [6.21 Business memory](#621-business-memory)
  - [6.22 Knowledge base and RAG](#622-knowledge-base-and-rag)
  - [6.23 AI copilot, Action Registry, and approvals](#623-ai-copilot-action-registry-and-approvals)
  - [6.24 Proactive insights](#624-proactive-insights)
  - [6.25 Automations](#625-automations)
  - [6.26 Analytics and activity](#626-analytics-and-activity)
- [7. End-to-end journey](#7-end-to-end-journey)
- [8. Versions](#8-versions)
- [9. Getting started](#9-getting-started)
- [10. Environment variables](#10-environment-variables)
- [11. Scripts](#11-scripts)
- [12. API reference](#12-api-reference)
- [13. Data model](#13-data-model)
- [14. Testing and CI](#14-testing-and-ci)
- [15. Deployment and operations](#15-deployment-and-operations)
- [16. Security model](#16-security-model)
- [17. Roadmap](#17-roadmap)
- [18. Documentation index](#18-documentation-index)
- [19. Known limitations and non-goals](#19-known-limitations-and-non-goals)
- [20. Contributing](#20-contributing)

---

## 1. What FrontDesk is

### The problem

A small business usually has its information scattered across a website, a PDF menu, a spreadsheet, Instagram, WhatsApp, printed cards, and the owner's memory. Traditional website builders make the owner **recreate** all of that inside a visual editor. The result is duplicated data, stale menus, abandoned sites, and a website that does not actually help run the business.

### The v0.1 promise

FrontDesk v0.1 proves one loop end to end:

```text
Existing business information
        ↓
Import and structure it
        ↓
Review and approve it
        ↓
Generate a digital presence
        ↓
Publish + QR + WhatsApp
        ↓
Receive enquiries and orders
        ↓
Manage the customer relationship
        ↓
Come back and update the business
```

### Who it is for

- Bakeries, cafés, restaurants, and food businesses
- Salons, barbershops, clinics, and appointment-based services
- Retail stores, boutiques, and local shops
- Agencies, freelancers, consultants, and portfolio businesses
- Any local business that needs a credible digital presence without hiring a developer

### Product principles

1. **Business data first.** The website is a presentation layer over structured business data.
2. **Nothing is published by accident.** Imported data is untrusted until reviewed; edits are separate from the published version.
3. **AI proposes, the owner decides.** AI actions go through the Action Registry; risky actions require approval.
4. **Multi-tenant by construction.** Every query is scoped to a business the authenticated user belongs to.
5. **Zero-cost local development.** SQLite, a local storage adapter, and a deterministic mock AI provider make the whole stack runnable offline.
6. **Progressive capability.** A restaurant, a salon, and a consultancy see different modules based on their business type and enabled capabilities.

---

## 2. Product at a glance

| Item | Value |
| --- | --- |
| Product version | **v0.1 (Validation MVP)** |
| Package version | **0.1.0** |
| API version | **/api/v1** |
| Status | Stable v0.1 MVP + production-foundation P0 slices + visual website builder increments + UX foundation |
| Architecture | Modular monolith + separate frontend |
| Frontend | Next.js 14.2 App Router, React 18, TypeScript 5.4, Tailwind CSS 3.4, shadcn/ui, TanStack Query |
| Backend | Fastify 5.12, TypeScript, Zod, Prisma 5.14, JWT, Pino |
| Database | SQLite for local development; PostgreSQL 16 + pgvector for production |
| Storage | Local filesystem adapter with tenant-scoped keys and HMAC signed URLs |
| AI | Provider-neutral abstraction: deterministic mock by default, Groq optional |
| Tests | Vitest backend suites + Playwright E2E (desktop, mobile, tablet projects) |
| CI | GitHub Actions: backend, frontend, PostgreSQL verification, Docker build and push |
| Documentation | 60 specification documents in `documentation/` |
| Data model | 60 Prisma models |

---

## 3. Core concepts

### 3.1 Workspace → Business

A **User** owns or joins a **Workspace**. A workspace contains one or more **Businesses**. Almost every domain record — products, orders, bookings, media, knowledge, notifications — belongs to a `businessId`. The frontend resolves the selected business and sends it in every request.

```mermaid
flowchart TD
    U["User"] --> WM["Workspace Member"]
    U --> W["Workspace (owner)"]
    W --> WM
    W --> B1["Business A"]
    W --> B2["Business B"]
    B1 --> D1["Products, orders, bookings, site, media, knowledge, AI"]
    B2 --> D2["Separate tenant data"]
```

Tenant isolation is enforced by `assertBusinessAccess` / `getOwnedWebsite` style guards on the server: the user must be a workspace member or the workspace owner. Cross-tenant access returns `403`, not an empty result.

### 3.2 Business Knowledge vs Business Memory

| Concept | Answers | Example |
| --- | --- | --- |
| **Business Knowledge** | What is true about the business? | "Chocolate cake costs ₹650. Open 9am–9pm." |
| **Business Memory** | What has the owner asked FrontDesk to remember? | "Never discount premium cakes." |

Knowledge is retrieved for RAG. Memory is injected into AI context as persistent instructions. They are separate models and separate pages.

### 3.3 Draft vs published

The website has a **draft** editing state and a **published** snapshot. Customers only see published content. Publishing creates an immutable `WebsiteVersion` snapshot; restoring a version creates a new draft version instead of rewriting history.

### 3.4 Domain events

Business operations emit `DomainEvent` rows (for example `ORDER_CREATED`, `PAYMENT_PAID`, `BOOKING_CREATED`, `ENQUIRY_CREATED`, `WEBSITE_PUBLISHED`). Events feed notifications and automations. Each event carries `businessId`, `aggregateType`, `aggregateId`, and a JSON payload.

### 3.5 Action Registry

AI never writes directly to the database. It produces an action request that is validated against the **Action Registry**. Each action declares whether it is safe (`CREATE_PRODUCT`, `CREATE_OFFER`, `CREATE_NOTIFICATION`, `PUBLISH_WEBSITE`) or requires owner approval (`UPDATE_PRODUCT`, `DELETE_PRODUCT`). Approved executions create `ActionExecution` and `AuditLog` records.

### 3.6 Capabilities

Capabilities decide which modules a business can use. Each business type has recommended and optional capabilities. The owner can toggle them during onboarding or later in Settings, and navigation adapts.

```text
website · catalog · menu · orders · bookings · services · customers
inbox · leads · payments · knowledge · ai_assistant · automations
insights · importer
```

---

## 4. System architecture

### 4.1 High-level architecture

```mermaid
flowchart TD
    subgraph Clients
        Owner["Owner Dashboard / Designer"]
        Public["Public Storefront / QR"]
    end

    subgraph Frontend["Next.js 14 App Router"]
        Pages["Dashboard pages"]
        Store["Storefront renderer"]
        Query["TanStack Query + API client"]
    end

    subgraph Backend["Fastify 5 Modular Monolith"]
        Routes["Route modules"]
        Guards["JWT auth + tenant guards"]
        Domain["Domain services"]
        Registry["Action Registry + approvals"]
        Events["Domain events + dispatcher"]
    end

    subgraph Infra
        DB[("SQLite dev / PostgreSQL 16 prod")]
        Vector[("pgvector HNSW index")]
        Storage[("Local storage adapter / signed URLs")]
        AI["Mock or Groq AI provider"]
    end

    Owner --> Pages --> Query
    Public --> Store --> Query
    Query -->|"/api/v1"| Routes
    Routes --> Guards --> Domain
    Domain --> DB
    Domain --> Storage
    Domain --> Registry
    Domain --> Events
    Domain --> AI
    AI --> Vector
    DB --> Vector
    Events --> Domain
```

### 4.2 Request lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Fastify
    participant A as JWT + Tenant Guard
    participant V as Zod Validation
    participant S as Module Logic
    participant P as Prisma
    participant E as Event + Audit

    C->>F: HTTP request to /api/v1
    F->>F: Attach request id
    F->>A: Verify Bearer token
    A-->>F: userId or 401
    A->>A: Verify business membership
    A-->>F: allowed or 403
    F->>V: Parse and validate body/query
    V-->>F: typed input or 422
    F->>S: Execute domain operation
    S->>P: Transactional read/write
    P-->>S: Result
    S->>E: AuditLog + DomainEvent
    S-->>F: Domain result
    F-->>C: success envelope or typed error
```

### 4.3 Repository layout

```text
FrontDesk/
├── frontend/                  # Next.js 14 App Router
│   ├── app/
│   │   ├── (auth)/            # login, signup
│   │   ├── (dashboard)/       # dashboard, catalog, orders, bookings, website,
│   │   │                      # inbox, customers, knowledge, memory, copilot,
│   │   │                      # insights, automations, notifications, activity, settings
│   │   ├── onboarding/        # 5-step first-time setup
│   │   ├── b/[slug]/          # public storefront (home)
│   │   └── b/[slug]/[page]/   # public multi-page site
│   ├── components/
│   │   ├── ui/                # shadcn/ui primitives
│   │   ├── layout/            # Sidebar, Topbar
│   │   ├── website/           # designer, storefront, template components
│   │   ├── dashboard/         # command-center widgets
│   │   └── notifications/     # bell and preferences UI
│   ├── providers/             # Auth, Business, Theme, Query
│   ├── lib/                   # API client, designer document model
│   ├── hooks/                 # useBusiness
│   ├── types/                 # shared frontend types
│   ├── e2e/                   # Playwright specs
│   └── config/                # app navigation and business profiles
├── backend/
│   ├── src/app/               # Fastify app assembly, auth plugin
│   ├── src/config/            # Zod-validated environment
│   ├── src/infrastructure/    # Prisma client, AI providers, storage adapter
│   ├── src/modules/           # 20 domain modules
│   ├── src/shared/            # errors, schemas, capability config
│   ├── prisma/
│   │   ├── schema.prisma      # SQLite development schema
│   │   ├── schema.pg.prisma   # PostgreSQL production schema
│   │   ├── migrations/        # SQLite migration history
│   │   ├── pg-migrations/     # PostgreSQL-only SQL (indexes, extensions)
│   │   ├── seed.ts            # Royal Bakes demo data
│   │   ├── seed-templates.ts  # website templates and section packs
│   │   └── setup-pg.ts        # idempotent PG setup runner
│   └── tests/                 # Vitest integration suites
├── documentation/             # 60 product, architecture, security, and ops specs
├── docker-compose.yml         # PostgreSQL 16 for local production-parity work
├── start.bat                  # Windows one-click dev launcher
└── MEMORY.md                  # Developer handoff / AI project memory
```

### 4.4 Backend modules

`auth` · `businesses` (+ `capabilities`) · `catalog` · `importer` · `websites` (+ `templates`, `creator`) · `enquiries` · `customers` · `memory` · `knowledge` · `ai` · `qr` · `analytics` · `media` · `orders` · `payments` · `bookings` · `services` · `insights` · `automations` · `notifications`

Each module follows the same shape: routes → guards → Zod validation → domain logic → Prisma → audit + domain event.

---

## 5. Feature catalog

**Status legend**

| Status | Meaning |
| --- | --- |
| **Live** | Implemented end to end (API + UI) and covered by tests |
| **Foundation** | Implemented with a deliberately scoped P0 surface |
| **Adapter** | Provider-neutral abstraction with a local/mock default |
| **Preview** | Schema and API exist; management UI or automation is partial |

| # | Feature | What it does | Status | Introduced |
| --- | --- | --- | --- | --- |
| 1 | Accounts and workspaces | Signup, login, JWT, workspace membership, tenant isolation | Live | v0.1 MVP |
| 2 | Business profiles and capabilities | 16 business types with recommended/optional modules | Live | UX-01 |
| 3 | Onboarding | 5-step guided first-time setup | Live | UX-02 |
| 4 | Owner dashboard | Command center with metrics, attention items, quick actions | Live | UX-02 |
| 5 | Business importer | Import website/PDF/CSV/image/manual data with review and conflicts | Foundation | v0.1 MVP |
| 6 | Catalog and inventory | Categories, products, pricing, availability, stock fields | Live | v0.1 MVP |
| 7 | Services and offers | Service catalog with duration and price; offers model | Live / Foundation | v0.1 MVP |
| 8 | Website designer | Pages, sections, components, drag ordering, responsive editing | Live | Inc 1–18 |
| 9 | Theme engine | Typography, colors, spacing, button and layout tokens | Live | Inc 4 |
| 10 | Templates and section packs | 13 built-in templates and 3 section packs | Live | Inc 7 |
| 11 | Creator studio | Creator profile and owned templates/section packs | Foundation | Inc 15 |
| 12 | Publishing and versioning | Draft, preview, publish, immutable snapshots, restore | Live | v0.1 MVP / Inc 3–6 |
| 13 | Media and assets | Images, video, documents, signed URLs, tenant-scoped storage | Adapter | v0.1 MVP / Inc 16 |
| 14 | Public storefront and QR | Multi-page public site, products, services, enquiry form, QR destination API | Live / Foundation | v0.1 MVP |
| 15 | Enquiries and inbox | Enquiry capture, status workflow, conversation messages | Live | v0.1 MVP |
| 16 | Customers and CRM | Reusable customer profiles linked to enquiries/orders/bookings | Live | v0.1 MVP |
| 17 | Orders | Server-priced orders, lifecycle, line items, history | Live | Orders P0 |
| 18 | Payments | Manual payment records, idempotency, amount integrity, transitions | Live | Payments P0 |
| 19 | Bookings and appointments | Conflict-safe scheduling, services, lifecycle states | Live | Bookings P0 |
| 20 | Notifications | In-app notifications, bell, preferences, idempotent delivery | Live | Notifications P0 |
| 21 | Business memory | Persistent owner instructions and preferences | Live | v0.1 MVP |
| 22 | Knowledge base and RAG | Chunking, embeddings, retrieval, prompt construction | Live | Knowledge P0 / pgvector |
| 23 | AI copilot and Action Registry | Provider-neutral chat, guarded actions, approvals | Live | AI P0 |
| 24 | Proactive insights | Deterministic business signals, severity, dismiss/refresh | Live | Insights P0 |
| 25 | Automations | Event-triggered, condition-gated, human-approved actions | Live | Automations P0 |
| 26 | Analytics and activity | Counts, revenue, website status, audit timeline | Live | v0.1 MVP |

---

## 6. Features in detail

Each feature below explains what it does, how it works, where it lives, and includes a workflow diagram.

### 6.1 Accounts, workspaces, and tenant isolation

**What it does**

- Email + password signup and login with bcrypt hashing.
- JWT access tokens signed by `@fastify/jwt`.
- `GET /auth/me` for session bootstrap.
- A personal workspace is created on demand when the user creates their first business.
- Workspace membership and ownership determine access to every business.
- Every business-scoped route verifies membership before doing any work.

**Workflow**

```mermaid
flowchart TD
    A["User signs up"] --> B["Password hashed with bcrypt"]
    B --> C["User row created"]
    C --> D["JWT issued"]
    D --> E["User creates a business"]
    E --> F{"Workspace exists?"}
    F -->|No| G["Create personal workspace + membership"]
    F -->|Yes| H["Reuse workspace"]
    G --> I["Create business + default website draft"]
    H --> I
    I --> J["Every request: JWT → userId → business membership check"]
    J --> K{"Member or owner?"}
    K -->|Yes| L["Scoped query executes"]
    K -->|No| M["403 FORBIDDEN"]
```

**Key endpoints**

```text
POST /api/v1/auth/signup
POST /api/v1/auth/login
GET  /api/v1/auth/me
GET  /api/v1/businesses
POST /api/v1/businesses
GET  /api/v1/businesses/:businessId
PATCH /api/v1/businesses/:businessId
PUT  /api/v1/businesses/:businessId/hours
PUT  /api/v1/businesses/:businessId/location
PATCH /api/v1/businesses/:businessId/complete-setup
```

**Where it lives**

`backend/src/modules/auth/`, `backend/src/app/plugins/auth.ts`, `backend/src/modules/businesses/`, `frontend/providers/AuthProvider.tsx`, `frontend/app/(auth)/`.

---

### 6.2 Business profiles and capabilities

**What it does**

- Defines 16 business types: restaurant, cafe, bakery, salon, barbershop, clinic, retail, ecommerce, agency, freelancer, consultant, education, real estate, service business, portfolio, and other.
- Each type has **recommended** and **optional** capabilities.
- Capabilities control which navigation items, dashboard actions, and setup suggestions appear.
- Legacy and alias business types are normalized (for example `coffee_shop` → `cafe`, `hair_salon` → `salon`).
- Owners can enable or disable capabilities later; changes are audited and emit `CAPABILITIES_UPDATED`.
- Onboarding pre-selects recommendations but lets the owner toggle them.

**Capability matrix (recommended defaults)**

| Business type | Recommended capabilities |
| --- | --- |
| Restaurant / Cafe | website, menu, orders, bookings, customers, inbox, insights |
| Bakery | website, catalog, orders, bookings, customers, inbox, insights |
| Salon / Barbershop | website, services, bookings, customers, inbox, insights |
| Clinic | website, services, bookings, customers, inbox, insights |
| Retail | website, catalog, orders, customers, inbox, insights |
| E-commerce | website, catalog, orders, payments, customers, inbox, insights |
| Agency / Freelancer | website, services, leads, customers, inbox, insights |
| Portfolio | website, services, leads, inbox, insights |
| Consultant | website, services, bookings, leads, customers, inbox, insights |
| Education | website, services, bookings, customers, inbox, insights |
| Real estate | website, catalog, leads, customers, inbox, insights |
| Service business | website, services, bookings, customers, inbox, insights |
| Other | website, customers, inbox, insights |

**Workflow**

```mermaid
flowchart TD
    A["Owner selects business type"] --> B["Normalize legacy/alias type"]
    B --> C["Load business profile"]
    C --> D["Recommended + optional capabilities"]
    D --> E["Owner toggles modules"]
    E --> F["Validate against ALL_CAPABILITIES"]
    F --> G["Save enabledModules JSON on Business"]
    G --> H["Audit CAPABILITIES_UPDATED"]
    H --> I["Domain event CAPABILITIES_UPDATED"]
    I --> J["Sidebar, dashboard, and onboarding adapt"]
```

**Key endpoints**

```text
GET   /api/v1/business-types
GET   /api/v1/businesses/:businessId/capabilities
PATCH /api/v1/businesses/:businessId/capabilities
```

**Where it lives**

`backend/src/shared/config/capabilities.ts`, `backend/src/modules/businesses/capabilities.routes.ts`, `frontend/config/business.ts`, `frontend/providers/BusinessProvider.tsx`.

---

### 6.3 Onboarding and first-time setup

**What it does**

- A dedicated `/onboarding` flow with five steps: welcome → business type → basics → features → summary.
- Creates the business and its default website scaffold.
- Pre-selects capabilities for the chosen business type.
- Shows a review screen before completion.
- Marks setup complete with `PATCH /businesses/:id/complete-setup`.
- If setup is already complete, the user is redirected to the dashboard.
- The layout and auth provider understand the onboarding state, so a new owner is guided before seeing an empty dashboard.

**Workflow**

```mermaid
flowchart TD
    A["New account"] --> B["Step 1: Welcome"]
    B --> C["Step 2: Choose business type"]
    C --> D["Step 3: Business name, phone, email"]
    D --> E["Step 4: Review and toggle capabilities"]
    E --> F["Step 5: Summary"]
    F --> G["POST /businesses"]
    G --> H["Create workspace membership if needed"]
    H --> I["Create default website + home page + hero/products/contact sections"]
    I --> J["PATCH /complete-setup"]
    J --> K["Audit + setupComplete = true"]
    K --> L["Redirect to /dashboard"]
```

**Where it lives**

`frontend/app/onboarding/`, `frontend/providers/AuthProvider.tsx`, `backend/tests/onboarding.test.ts`, `frontend/e2e/onboarding.spec.ts`.

---

### 6.4 Owner dashboard

**What it does**

The dashboard is a business-owner command center, not a vanity metrics page. It uses real data only.

- **Welcome block** with business context.
- **Attention panel** for items that need action (new enquiries, pending orders, pending bookings, and an unpublished website or unpublished changes).
- **At-a-glance metrics**: products, enquiries, customers, orders, bookings, paid revenue, pending revenue.
- **Website status** card with draft/published state and a shortcut to the designer.
- **Quick actions** filtered by enabled capabilities.
- **Recent activity** from domain events and audit logs.
- **Empty business state** when there is nothing to show yet.
- Business switching re-fetches everything for the selected tenant.

**Data sources**

```text
GET /businesses/:id/analytics/overview
GET /businesses/:id/orders?status=pending
GET /businesses/:id/bookings?status=pending
BusinessProvider → capabilities and hasCapability()
```

**Workflow**

```mermaid
flowchart TD
    A["Owner opens /dashboard"] --> B["Resolve selected business"]
    B --> C["Load analytics overview"]
    C --> D["Load pending orders + pending bookings"]
    D --> E["Load capabilities from BusinessProvider"]
    E --> F{"Business has data?"}
    F -->|No| G["EmptyBusinessState + setup actions"]
    F -->|Yes| H["Welcome + metrics"]
    H --> I["Build attention items"]
    I --> J["Website status + recent activity"]
    J --> K["Quick actions filtered by capability"]
    K --> L["Owner clicks through to the exact module"]
```

**Where it lives**

`frontend/app/(dashboard)/dashboard/page.tsx`, `frontend/components/dashboard/`, `frontend/lib/dashboard/events.ts`.

---

### 6.5 Business importer

**What it does**

- Accepts a source type: `website`, `pdf`, `csv`, `image`, or `manual`.
- Creates an `ImportJob` with progress and source metadata.
- Extracts candidate products, categories, and business facts into `ImportItem` rows with confidence scores.
- Runs conflict detection into `ImportConflict`.
- Requires the owner to review and confirm before anything becomes authoritative.
- Confirmed items are written into the real catalog and business data.
- Never auto-publishes imported information.

**Important scope note:** v0.1 extraction is deterministic and zero-cost. CSV is parsed from supplied rows; website/PDF/image extraction uses a mock extractor that demonstrates the pipeline without calling a paid model. The review/approval contract is real, so a production extractor can replace the mock without changing the rest of the flow.

**Workflow**

```mermaid
flowchart TD
    A["Owner chooses source"] --> B{"Source type"}
    B -->|Website| C["Store URL"]
    B -->|PDF / Image| D["Store file metadata"]
    B -->|CSV| E["Parse supplied rows"]
    B -->|Manual| F["Start empty draft"]
    C --> G["Create ImportJob: processing"]
    D --> G
    E --> G
    F --> G
    G --> H["Extraction + normalization"]
    H --> I["ImportItem rows with confidence"]
    I --> J["Conflict detection"]
    J --> K["Preview import"]
    K --> L{"Owner approves?"}
    L -->|Edit| K
    L -->|Reject| M["Job rejected — no catalog changes"]
    L -->|Confirm| N["Write approved entities"]
    N --> O["Job completed + audit"]
    O --> P["Catalog and knowledge updated"]
```

**Key endpoints**

```text
POST /api/v1/businesses/:businessId/imports
GET  /api/v1/businesses/:businessId/imports
GET  /api/v1/businesses/:businessId/imports/:importId
GET  /api/v1/businesses/:businessId/imports/:importId/preview
POST /api/v1/businesses/:businessId/imports/:importId/confirm
```

**Where it lives**

`backend/src/modules/importer/`, `frontend/app/(dashboard)/dashboard/importer/`, `documentation/BUSINESS-IMPORTER.md`.

---

### 6.6 Catalog and inventory

**What it does**

- Categories and products with slug uniqueness inside a business.
- Product fields include name, description, price, cost price, currency, availability, featured flag, images, variants, and stock-related metadata.
- Soft delete (`deletedAt`) keeps history and prevents broken references.
- Public projection hides private fields such as `costPrice`.
- Search, status filters, and pagination on the owner side.
- Products feed the website, storefront, orders, and AI context.
- Inventory operations are intentionally lightweight in v0.1: availability state and stock-oriented fields, not a full warehouse system.

**Workflow**

```mermaid
flowchart TD
    A["Owner adds or edits a product"] --> B["Zod validation"]
    B --> C["Verify business access"]
    C --> D{"Slug unique in business?"}
    D -->|No| E["Suffix the slug"]
    D -->|Yes| F["Keep slug"]
    E --> G["Write Product + optional images/variants"]
    F --> G
    G --> H["Audit PRODUCT_CREATED or PRODUCT_UPDATED"]
    H --> I["Domain event for automations/AI context"]
    I --> J["Catalog list, website products block, and storefront update"]
    J --> K["Public projection strips costPrice and private data"]
```

**Key endpoints**

```text
GET    /api/v1/businesses/:businessId/categories
POST   /api/v1/businesses/:businessId/categories
PATCH  /api/v1/businesses/:businessId/categories/:categoryId
DELETE /api/v1/businesses/:businessId/categories/:categoryId

GET    /api/v1/businesses/:businessId/products
POST   /api/v1/businesses/:businessId/products
GET    /api/v1/businesses/:businessId/products/:productId
PATCH  /api/v1/businesses/:businessId/products/:productId
DELETE /api/v1/businesses/:businessId/products/:productId

GET    /api/v1/public/businesses/:slug/products
```

**Where it lives**

`backend/src/modules/catalog/`, `frontend/app/(dashboard)/dashboard/catalog/`.

---

### 6.7 Services and offers

**What it does**

- A service catalog separate from physical products: name, slug, price, duration in minutes, and active status.
- Services are used by bookings (duration fallback, price display) and by the website services component.
- Offers are represented in the schema and can be created by AI or automations through the `CREATE_OFFER` action.
- The v0.1 UI focuses on services; offer management is deliberately minimal.

**Workflow**

```mermaid
flowchart TD
    A["Owner creates a service"] --> B["Validate price + duration"]
    B --> C["Unique slug within business"]
    C --> D["Create Service row"]
    D --> E["Audit SERVICE_CREATED"]
    E --> F["Available to bookings"]
    F --> G["Duration default + price display"]
    G --> H["Rendered in website services blocks"]
    I["AI or automation action"] --> J["CREATE_OFFER"]
    J --> K["Action Registry validation"]
    K --> L["Offer record + audit"]
```

**Key endpoints**

```text
POST /api/v1/businesses/:businessId/services
GET  /api/v1/businesses/:businessId/services
GET  /api/v1/businesses/:businessId/services/:serviceId
```

**Where it lives**

`backend/src/modules/services/`, `frontend/app/(dashboard)/dashboard/bookings/`.

---

### 6.8 Website designer

**What it does**

A constrained but genuinely usable visual website builder for non-technical owners.

- **Pages**: create, rename, reorder, delete, and edit page slugs and SEO settings.
- **Sections**: hero, about, features, services, products, gallery, testimonials, contact, call to action, FAQ, image + text, text block, footer.
- **Elements**: text and headings, photos, buttons, galleries, services, products, booking, and enquiry forms.
- **Canvas**: select a section or component, reorder by sort order, edit inline, duplicate, and delete.
- **Left panel**: Add, Sections, Elements, Templates, Pages, and Style.
- **Right panel**: content, layout, typography, colors, background, border, spacing, visibility, video backgrounds, and responsive overrides.
- **Top bar**: device preview (desktop, laptop, tablet, mobile), zoom, undo/redo, save, preview, publish, and save state.
- **History**: local document history for undo/redo.
- **Autosave awareness**: unsaved-change indicator and explicit save.
- **Responsive design**: tablet and mobile overrides for size, alignment, columns, direction, gap, padding, margin, width, visibility, object fit, and button sizing.
- **Theme integration**: the theme editor is available from the designer.
- **Import**: templates and section packs can be imported into the current site with confirmation.

**Workflow**

```mermaid
flowchart TD
    A["Owner opens website designer"] --> B["Load website tree: pages → sections → components"]
    B --> C{"Existing site?"}
    C -->|No| D["Create website + home page"]
    C -->|Yes| E["Select page"]
    D --> E
    E --> F["Add section or element"]
    F --> G["Edit content and style in right panel"]
    G --> H{"Preview device"}
    H -->|Desktop| I["Desktop styles"]
    H -->|Tablet| J["Tablet overrides"]
    H -->|Mobile| K["Mobile overrides"]
    I --> L["Save changes"]
    J --> L
    K --> L
    L --> M["PATCH page / section / component"]
    M --> N["Audit + preserve draft state"]
    N --> O{"Ready?"}
    O -->|Preview| P["Preview website"]
    O -->|Publish| Q["Create WebsiteVersion snapshot"]
    Q --> R["Status published + public storefront updates"]
```

**Key endpoints**

```text
GET    /api/v1/businesses/:businessId/website
GET    /api/v1/businesses/:businessId/website/pages
POST   /api/v1/businesses/:businessId/website/pages
PATCH  /api/v1/businesses/:businessId/website/pages/:pageId
DELETE /api/v1/businesses/:businessId/website/pages/:pageId
PATCH  /api/v1/businesses/:businessId/website
DELETE /api/v1/businesses/:businessId/website/components/:componentId
DELETE /api/v1/businesses/:businessId/website/sections/:sectionId
GET    /api/v1/businesses/:businessId/website/preview
```

**Where it lives**

`frontend/app/(dashboard)/dashboard/website/`, `frontend/components/website/designer/`, `frontend/lib/designer/`, `frontend/components/website/storefront/`, `backend/src/modules/websites/websites.routes.ts`.

---

### 6.9 Theme engine

**What it does**

- Central design tokens for the website instead of hard-coded per-section styles.
- Colors: primary, secondary, surface, text, muted, and related tokens.
- Typography: heading and body families, sizes, weights, and line heights.
- Spacing, radius, button styles, and layout width.
- Theme changes update the whole site consistently.
- Theme updates preserve any already-published snapshot before changing the draft.
- Theme configuration is validated server-side with a Zod schema.
- The storefront renders tokens as CSS variables, so public pages stay consistent.

**Workflow**

```mermaid
flowchart TD
    A["Owner opens Theme editor"] --> B["Edit colors, type, spacing, buttons"]
    B --> C["Live preview"]
    C --> D["PATCH /website/theme"]
    D --> E["Validate theme schema"]
    E --> F{"Valid?"}
    F -->|No| G["422 with validation details"]
    F -->|Yes| H["Preserve published snapshot if needed"]
    H --> I["Save themeConfig JSON"]
    I --> J["Audit WEBSITE_THEME_UPDATED"]
    J --> K["Storefront CSS variables update"]
```

**Key endpoints**

```text
GET   /api/v1/businesses/:businessId/website/theme
PATCH /api/v1/businesses/:businessId/website/theme
```

**Where it lives**

`backend/src/shared/schemas/theme.ts`, `frontend/providers/ThemeProvider.tsx`, `frontend/components/website/ThemeEditor.tsx`.

---

### 6.10 Website templates and section packs

**What it does**

- **13 built-in templates**: Restaurant Modern, Cafe & Bakery, Salon Beauty, Healthcare Clinic, Professional Agency, Creative Portfolio, Retail Store, Freelancer Pro, Real Estate Agency, Education Academy, Restaurant Starter, Salon Starter, and Business Starter.
- Templates include pages, sections, components, and a theme.
- **3 built-in section packs**: Restaurant Starter, Salon Starter, and Business Starter.
- Importing a template replaces or augments the draft site after an explicit confirmation.
- Importing a section pack appends a curated set of sections.
- Built-in assets are marked `isBuiltIn`, `ownerType: system`, `visibility: public`, and `status: published`.
- Templates never hard-code authoritative business facts; they carry layout and sample presentation content that the owner replaces.

**Workflow**

```mermaid
flowchart TD
    A["Owner opens Templates tab"] --> B["GET /templates"]
    B --> C["Browse categories and previews"]
    C --> D["Preview with template dialog"]
    D --> E{"Import this template?"}
    E -->|Cancel| F["No changes"]
    E -->|Confirm| G["POST /templates/:id/import"]
    G --> H["Validate business + template visibility"]
    H --> I["Copy template pages, sections, components, theme"]
    I --> J["Draft site updated"]
    J --> K["Owner customizes content"]
    K --> L["Publish when ready"]
```

**Key endpoints**

```text
GET  /api/v1/templates
GET  /api/v1/templates/:templateId
POST /api/v1/templates/:templateId/import
GET  /api/v1/section-packs
GET  /api/v1/section-packs/:packId
POST /api/v1/section-packs/:packId/import
```

**Where it lives**

`backend/prisma/seed-templates.data.ts`, `backend/prisma/seed-templates.ts`, `backend/src/modules/websites/templates.routes.ts`, `frontend/components/website/template/`, `frontend/app/(dashboard)/dashboard/website/`.

Run `npm run seed:templates` to seed or refresh the built-in templates and packs.

---

### 6.11 Creator studio for design assets

**What it does**

- A `CreatorProfile` for users who author reusable design assets.
- Creators can create, update, delete, publish, and archive their own templates and section packs.
- Assets have `ownerType` (`system` or `creator`), visibility, status, and version.
- Built-in system assets cannot be edited or deleted by creators.
- Publishing increments the asset version and makes it public.
- This is an API-first foundation with no dedicated creator UI page yet; payouts and licensing are not implemented.

**Workflow**

```mermaid
flowchart TD
    A["User creates creator profile"] --> B["Unique creator slug"]
    B --> C["Create template or section pack"]
    C --> D["Start private + draft"]
    D --> E["Author pages, sections, components"]
    E --> F{"Publish?"}
    F -->|No| G["Keep private draft"]
    F -->|Yes| H["Validate ownership"]
    H --> I["status published + visibility public"]
    I --> J["Version incremented + audit"]
    J --> K["Asset appears in template/pack listings"]
    L["Archive"] --> M["status archived — no new imports"]
```

**Key endpoints**

```text
GET   /api/v1/creator/profile
POST  /api/v1/creator/profile
PATCH /api/v1/creator/profile
GET   /api/v1/creator/templates
POST  /api/v1/creator/templates
GET   /api/v1/creator/templates/:templateId
PATCH /api/v1/creator/templates/:templateId
DELETE /api/v1/creator/templates/:templateId
POST  /api/v1/creator/templates/:templateId/publish
POST  /api/v1/creator/templates/:templateId/archive
GET   /api/v1/creator/section-packs
POST  /api/v1/creator/section-packs
GET   /api/v1/creator/section-packs/:packId
PATCH /api/v1/creator/section-packs/:packId
DELETE /api/v1/creator/section-packs/:packId
POST  /api/v1/creator/section-packs/:packId/publish
POST  /api/v1/creator/section-packs/:packId/archive
```

**Where it lives**

`backend/src/modules/websites/creator.routes.ts`, `backend/tests/creator.test.ts`.

---

### 6.12 Publishing and versioning

**What it does**

- Draft editing is separate from the live public site.
- Preview renders the current draft or published tree depending on context.
- Publishing validates that the site has at least one page.
- Each publish creates an immutable `WebsiteVersion` snapshot with an incremented version number.
- The website stores `publishedVersionId` and `draftVersionId`.
- Restoring a version copies the old snapshot into a **new** version, preserving history.
- Publishing emits `WEBSITE_PUBLISHED` for automations and notifications.
- Theme and other edits preserve existing published snapshots where required.

**Workflow**

```mermaid
flowchart TD
    A["Owner edits draft"] --> B["Preview draft"]
    B --> C{"Publish?"}
    C -->|No| D["Continue editing"]
    C -->|Yes| E["Validate at least one page"]
    E -->|Fail| F["422 — nothing published"]
    E -->|Pass| G["Read latest version number"]
    G --> H["Create WebsiteVersion snapshot N+1"]
    H --> I["Set publishedVersionId + draftVersionId"]
    I --> J["status = published"]
    J --> K["Audit WEBSITE_PUBLISHED"]
    K --> L["Domain event WEBSITE_PUBLISHED"]
    L --> M["Public storefront serves published content"]
    N["Restore old version"] --> O["Copy snapshot into new version N+1"]
    O --> P["Set as draft version"]
    P --> Q["Owner reviews and publishes"]
```

**Key endpoints**

```text
GET  /api/v1/businesses/:businessId/website/preview
GET  /api/v1/businesses/:businessId/website/versions
POST /api/v1/businesses/:businessId/website/publish
POST /api/v1/businesses/:businessId/website/versions/:versionId/restore
GET  /api/v1/public/businesses/:slug/website
```

**Where it lives**

`backend/src/modules/websites/websites.routes.ts`, `documentation/PUBLISHING-AND-VERSIONING.md`.

---

### 6.13 Media and asset management

**What it does**

- Provider-neutral `StorageAdapter` with a local filesystem implementation.
- Tenant-scoped storage keys: `business/{businessId}/media/{mediaId}/{safeFilename}`.
- Filename sanitization and path-traversal protection.
- Supported types:
  - Images: JPEG, PNG, WebP, GIF, SVG — max 5 MB
  - Video: MP4, WebM, QuickTime — max 50 MB
  - Documents: PDF, CSV — max 10 MB
- Media type classification (`IMAGE`, `VIDEO`, `DOCUMENT`).
- HMAC-SHA256 signed URLs with expiry and timing-safe signature comparison.
- Authenticated owner endpoints plus a public storefront endpoint that only serves assets attached to a published site or product.
- Reference-aware deletion: if an asset is still referenced by a product image or a published website, the API writes a `MEDIA_DELETE_BLOCKED` audit marker before proceeding. It does not hard-block the delete in v0.1.
- Soft delete plus storage deletion.
- Audit events for upload, referenced delete, and delete.
- No standalone media library page yet; assets are uploaded through the API and consumed by products and the storefront.

**Workflow**

```mermaid
flowchart TD
    A["Owner uploads a file"] --> B["Validate size and MIME/extension"]
    B -->|Invalid| C["400 INVALID_FILE_TYPE or FILE_TOO_LARGE"]
    B -->|Valid| D["Sanitize filename + classify media type"]
    D --> E["Build tenant-scoped storage key"]
    E --> F["Write to storage adapter"]
    F --> G["Create MediaAsset row"]
    G --> H["Audit MEDIA_UPLOADED"]
    H --> I["Return signed URL + public URL"]
    I --> J["Use in products or website"]
    J --> K{"Delete requested?"}
    K -->|Referenced| L["Write MEDIA_DELETE_BLOCKED audit marker"]
    K -->|Unreferenced| M["Delete file + soft delete row"]
    L --> M
    M --> N["Audit MEDIA_DELETED + domain event"]
```

**Key endpoints**

```text
POST   /api/v1/businesses/:businessId/media
GET    /api/v1/businesses/:businessId/media
GET    /api/v1/businesses/:businessId/media/:mediaId
PATCH  /api/v1/businesses/:businessId/media/:mediaId
GET    /api/v1/businesses/:businessId/media/:mediaId/file
GET    /api/v1/media/signed/:key?exp=...&sig=...
GET    /api/v1/public/business/:slug/media/:mediaId/file
DELETE /api/v1/businesses/:businessId/media/:mediaId
```

**Where it lives**

`backend/src/infrastructure/storage/`, `backend/src/modules/media/`, `documentation/MEDIA-AND-ASSET-MANAGEMENT.md`.

---

### 6.14 Public storefront and QR

**What it does**

- Public, mobile-first storefront at `/b/{slug}` and multi-page routes at `/b/{slug}/{page}`.
- Renders the published website tree, not drafts.
- Shows business name, description, hours, location, contact details, products, services, testimonials, gallery, FAQ, and enquiry forms.
- Booking blocks are contact-to-book CTAs (phone link) in v0.1; the public site does not create bookings or orders directly.
- Products and services come from live business data; prices are formatted with the business locale and currency.
- Public media URLs resolve through the public media endpoint.
- **QR**: the backend returns the canonical public URL and destinations for the business site, menu/products, and contact. There is no dedicated QR image UI yet; wire the returned URL into a QR library or external generator. The QR is an entry point, not the product.
- **WhatsApp**: the website CTA can deep-link to `wa.me` with the business phone. WhatsApp Business API integration is not part of v0.1.
- Storefront unavailable states handle missing or inactive businesses.

**Workflow**

```mermaid
flowchart TD
    A["Customer scans QR or opens link"] --> B["GET /b/:slug"]
    B --> C{"Business exists and is active?"}
    C -->|No| D["StorefrontUnavailable"]
    C -->|Yes| E["GET /public/businesses/:slug/website"]
    E --> F["Load published pages, sections, components"]
    F --> G["Load public products and services"]
    G --> H["Render storefront with theme tokens"]
    H --> I{"Customer action"}
    I -->|Browse| J["View menu, services, gallery, hours"]
    I -->|Enquire| K["EnquiryForm → POST public enquiries"]
    I -->|WhatsApp| L["Open wa.me deep link"]
    I -->|Book| M["Call-to-book phone link"]
    K --> N["Enquiry + customer + conversation created"]
    N --> O["Owner sees it in Inbox"]
```

**Key endpoints**

```text
GET  /api/v1/public/businesses/:slug
GET  /api/v1/public/businesses/:slug/website
GET  /api/v1/public/businesses/:slug/products
GET  /api/v1/public/businesses/:slug/qr
GET  /api/v1/businesses/:businessId/qr
GET  /api/v1/public/business/:slug/media/:mediaId/file
```

**Where it lives**

`frontend/app/b/[slug]/`, `frontend/components/website/storefront/`, `backend/src/modules/qr/`, `documentation/QR-AND-PUBLIC-PRESENCE.md`, `documentation/WHATSAPP-ENQUIRY.md`.

---

### 6.15 Enquiries and inbox

**What it does**

- Public and authenticated enquiry creation.
- An enquiry creates or reuses a customer and opens a conversation.
- Fields include subject, message, priority, source, status, and assignment.
- Status workflow: `new` → `contacted` → `in_progress` → `waiting` → `resolved` → `closed`.
- Conversation messages are stored separately from the enquiry.
- Inbox UI supports search, status filters, detail view, and message threads.
- `ENQUIRY_CREATED` is emitted as a domain event, which can trigger notifications and automations.
- Public enquiries resolve the business by slug, so a customer cannot target another tenant.

**Workflow**

```mermaid
flowchart TD
    A["Customer submits enquiry"] --> B["Resolve business by public slug"]
    B --> C["Validate name, contact, message"]
    C --> D["Find existing customer or create one"]
    D --> E["Find or create open website conversation"]
    E --> F["Create Enquiry status new"]
    F --> G["Emit ENQUIRY_CREATED"]
    G --> H["Notification handler + automation dispatcher"]
    H --> I["Owner sees enquiry in Inbox"]
    I --> J["Owner replies / adds message"]
    J --> K["Update status: contacted, in progress, waiting"]
    K --> L{"Resolved?"}
    L -->|Yes| M["Status resolved or closed"]
    L -->|No| J
    M --> N["Customer history retained"]
```

**Key endpoints**

```text
GET   /api/v1/businesses/:businessId/enquiries
POST  /api/v1/businesses/:businessId/enquiries
GET   /api/v1/businesses/:businessId/enquiries/:enquiryId
PATCH /api/v1/businesses/:businessId/enquiries/:enquiryId
POST  /api/v1/public/businesses/:slug/enquiries
GET   /api/v1/businesses/:businessId/conversations
GET   /api/v1/businesses/:businessId/conversations/:conversationId/messages
POST  /api/v1/businesses/:businessId/conversations/:conversationId/messages
```

**Where it lives**

`backend/src/modules/enquiries/`, `frontend/app/(dashboard)/dashboard/inbox/`, `documentation/ENQUIRY-AND-INBOX.md`.

---

### 6.16 Customers and CRM

**What it does**

- One reusable customer profile per business.
- Customers are linked to enquiries, conversations, orders, bookings, payments, and consent records in the schema.
- Search by name, phone, or email.
- Create, view, update, and soft-delete customer records.
- Customers can be created inline from orders and bookings.
- Inactive customers are blocked from new bookings.
- Customer counts feed the dashboard and analytics.
- A `CustomerConsent` model exists as a foundation; loyalty and rewards are specification-only in v0.1.

**Workflow**

```mermaid
flowchart TD
    A["First interaction"] --> B{"Customer exists for this business?"}
    B -->|No| C["Create Customer with source"]
    B -->|Yes| D["Reuse existing profile"]
    C --> E["Link enquiry / order / booking / payment"]
    D --> E
    E --> F["Customer timeline and history"]
    F --> G["Owner searches and filters customers"]
    G --> H["Edit details or status"]
    H --> I{"Inactive?"}
    I -->|Yes| J["Blocked from new bookings"]
    I -->|No| K["Eligible for new activity"]
```

**Key endpoints**

```text
GET    /api/v1/businesses/:businessId/customers
POST   /api/v1/businesses/:businessId/customers
GET    /api/v1/businesses/:businessId/customers/:customerId
PATCH  /api/v1/businesses/:businessId/customers/:customerId
DELETE /api/v1/businesses/:businessId/customers/:customerId
```

**Where it lives**

`backend/src/modules/customers/`, `frontend/app/(dashboard)/dashboard/customers/`, `documentation/CUSTOMER-PROFILES-AND-CRM.md`.

---

### 6.17 Orders

**What it does**

- Order creation is transactional.
- The server derives subtotal, discount, tax, delivery, and total. Client-supplied unit prices are ignored.
- Order numbers are generated per business (`ORD-<timestamp>-<random>`).
- Line items reference products owned by the same business; cross-tenant product injection is rejected.
- Quantity must be positive.
- Lifecycle state machine: `pending` → `confirmed` → `completed`; `pending` or `confirmed` → `cancelled`.
- Payment status is tracked independently from order status.
- Search, status filters, payment-status filters, pagination, and a detail view.
- Audit and domain events for creation and each transition.
- A lightweight `POST /orders/:id/payment` exists for legacy compatibility; the canonical path is the Payments module.

**Workflow**

```mermaid
flowchart TD
    A["Owner creates an order"] --> B["Validate customer + items"]
    B --> C{"Products belong to this business?"}
    C -->|No| D["422 — cross-tenant or invalid product"]
    C -->|Yes| E["Load authoritative product prices"]
    E --> F["Compute totals on the server"]
    F --> G["Transaction: Order + OrderItems"]
    G --> H["Order number + audit + ORDER_CREATED"]
    H --> I{"Confirm?"}
    I -->|Yes| J["pending → confirmed"]
    J --> K{"Complete?"}
    K -->|Yes| L["confirmed → completed"]
    K -->|No| M["Remain confirmed"]
    I -->|Cancel| N["pending/confirmed → cancelled"]
    L --> O["Record payment independently"]
    O --> P["Order paymentStatus updates"]
```

**Key endpoints**

```text
POST  /api/v1/businesses/:businessId/orders
GET   /api/v1/businesses/:businessId/orders
GET   /api/v1/businesses/:businessId/orders/:orderId
PATCH /api/v1/businesses/:businessId/orders/:orderId
POST  /api/v1/businesses/:businessId/orders/:orderId/confirm
POST  /api/v1/businesses/:businessId/orders/:orderId/cancel
POST  /api/v1/businesses/:businessId/orders/:orderId/complete
POST  /api/v1/businesses/:businessId/orders/:orderId/payment
```

**Where it lives**

`backend/src/modules/orders/`, `frontend/app/(dashboard)/dashboard/orders/`, `documentation/ORDERS-AND-ORDER-MANAGEMENT.md`.

---

### 6.18 Payments

**What it does**

- A `Payment` record is separate from the order.
- Amounts are server-derived from the order total; tampered amounts are rejected.
- Payment numbers are generated per business (`PAY-...`).
- Idempotency via `Idempotency-Key` header or body key, unique per business.
- Status state machine: `unpaid` → `pending` / `paid` / `failed`; `pending` → `paid` / `failed`; `paid` → `refunded` / `partially_refunded`; `partially_refunded` → `refunded`.
- Payment status is independent from order status.
- Methods: cash, UPI, card, bank transfer, online, other.
- Payment history is shown in the order detail view.
- Audit and domain events (`PAYMENT_CREATED`, `PAYMENT_PAID`, `PAYMENT_STATUS_UPDATED`).
- Refunds return `422 NOT_IMPLEMENTED` in v0.1 by design; no provider integration yet.

**Workflow**

```mermaid
flowchart TD
    A["Owner records a payment"] --> B["Check Idempotency-Key"]
    B --> C{"Key already used in this business?"}
    C -->|Yes| D["Return existing payment — no duplicate"]
    C -->|No| E["Load order and authoritative total"]
    E --> F{"Client amount matches?"}
    F -->|No| G["422 — amount tampering rejected"]
    F -->|Yes| H["Create Payment PAY-xxx"]
    H --> I["Create audit + PAYMENT_CREATED"]
    I --> J["Sync order paymentStatus"]
    J --> K{"Payment status transition"}
    K -->|pending| L["Await payment"]
    K -->|paid| M["paidAt set + PAYMENT_PAID"]
    K -->|failed| N["Remain recorded, retry possible"]
    L --> M
    M --> O["Order detail shows payment history"]
    O --> P{"Refund requested?"}
    P -->|Yes| Q["422 NOT_IMPLEMENTED in v0.1"]
```

**Key endpoints**

```text
POST /api/v1/businesses/:businessId/orders/:orderId/payments
GET  /api/v1/businesses/:businessId/payments
GET  /api/v1/businesses/:businessId/orders/:orderId/payments
GET  /api/v1/businesses/:businessId/payments/:paymentId
POST /api/v1/businesses/:businessId/payments/:paymentId/status
POST /api/v1/businesses/:businessId/payments/:paymentId/refund
```

**Where it lives**

`backend/src/modules/payments/`, `frontend/app/(dashboard)/dashboard/orders/`, `documentation/PAYMENTS-AND-TRANSACTIONS.md`.

---

### 6.19 Bookings and appointments

**What it does**

- Booking records with a per-business booking number (`BK-...`).
- Links to customer, service, staff (schema), and location (schema).
- Start and end time, customer notes, internal notes, source, and lifecycle timestamps.
- Duration can be supplied or inferred from the service.
- Conflict detection is concurrency-safe: overlapping pending/confirmed bookings for the same business are rejected with `409`. Adjacent bookings are allowed.
- State machine: `pending` → `confirmed` → `completed`; `pending`/`confirmed` → `cancelled`; `confirmed` → `no_show`.
- Invalid transitions are rejected.
- Audit + domain events for creation and lifecycle changes.
- Booking confirmations generate notifications with lifecycle-specific idempotency.
- Inactive customers cannot be booked.
- UI: list, search, status/date filters, create dialog with inline customer, detail dialog with valid actions only.

**Workflow**

```mermaid
flowchart TD
    A["Owner creates a booking"] --> B["Validate customer is active"]
    B --> C["Validate service belongs to this business"]
    C --> D{"Duration supplied?"}
    D -->|No| E["Use service duration"]
    D -->|Yes| F["Use supplied duration"]
    E --> G["Check overlap for pending/confirmed"]
    F --> G
    G --> H{"Conflict?"}
    H -->|Yes| I["409 — choose another time"]
    H -->|No| J["Create Booking BK-xxx"]
    J --> K["Audit + BOOKING_CREATED"]
    K --> L{"Confirm?"}
    L -->|Yes| M["pending → confirmed + notification"]
    M --> N{"Outcome"}
    N -->|Completed| O["confirmed → completed"]
    N -->|No-show| P["confirmed → no_show"]
    N -->|Cancelled| Q["pending/confirmed → cancelled"]
```

**Key endpoints**

```text
POST  /api/v1/businesses/:businessId/bookings
GET   /api/v1/businesses/:businessId/bookings
GET   /api/v1/businesses/:businessId/bookings/:bookingId
PATCH /api/v1/businesses/:businessId/bookings/:bookingId
POST  /api/v1/businesses/:businessId/bookings/:bookingId/confirm
POST  /api/v1/businesses/:businessId/bookings/:bookingId/cancel
POST  /api/v1/businesses/:businessId/bookings/:bookingId/complete
POST  /api/v1/businesses/:businessId/bookings/:bookingId/no-show
```

**Where it lives**

`backend/src/modules/bookings/`, `frontend/app/(dashboard)/dashboard/bookings/`, `documentation/BOOKINGS-AND-APPOINTMENTS.md`.

---

### 6.20 Notifications and preferences

**What it does**

- In-app notifications scoped to a business and recipient.
- Types: `INSIGHT`, `BOOKING`, `ORDER`, `PAYMENT`, `SYSTEM`, `AUTOMATION`.
- Severity levels, read/unread state, archive state, search, and filtering.
- Bell in the top bar with unread count (`99+` cap), recent items, polling every 30 seconds, mark-read, and mark-all-read.
- Full notifications page with filters and bulk actions.
- Per-type notification preferences per user per business; defaults are created lazily and enabled.
- Recipient-aware idempotency: the same source can notify different recipients, but the same business + recipient + source is deduplicated.
- Database unique constraint plus race-safe `P2002` recovery.
- Failures in the notification handler are sanitized, logged, and audited as `NOTIFICATION_HANDLER_FAILED` without breaking the originating business operation.
- No email, SMS, WhatsApp, push, WebSocket, or queue in v0.1.

**Workflow**

```mermaid
flowchart TD
    A["Domain event occurs"] --> B["Dispatcher receives event"]
    B --> C["Notification handler maps event → type + recipients"]
    C --> D{"Preference enabled for recipient?"}
    D -->|No| E["Skip recipient"]
    D -->|Yes| F["Compute business + recipient + source key"]
    F --> G{"Existing notification?"}
    G -->|Yes| H["Reuse — no duplicate"]
    G -->|No| I["Create Notification"]
    I --> J["Unique constraint protects race"]
    J --> K{"P2002 conflict?"}
    K -->|Yes| H
    K -->|No| L["Audit NOTIFICATION_CREATED"]
    L --> M["Bell unread count + list update"]
    M --> N{"Owner action"}
    N -->|Read| O["Mark read"]
    N -->|Read all| P["Mark all read"]
    N -->|Archive| Q["Archive"]
```

**Key endpoints**

```text
GET   /api/v1/businesses/:businessId/notifications
GET   /api/v1/businesses/:businessId/notifications/unread-count
GET   /api/v1/businesses/:businessId/notifications/:notificationId
POST  /api/v1/businesses/:businessId/notifications/:notificationId/read
POST  /api/v1/businesses/:businessId/notifications/read-all
POST  /api/v1/businesses/:businessId/notifications/batch-read
POST  /api/v1/businesses/:businessId/notifications/batch-unread
POST  /api/v1/businesses/:businessId/notifications/batch-archive
POST  /api/v1/businesses/:businessId/notifications/batch-unarchive
POST  /api/v1/businesses/:businessId/notifications/:notificationId/archive
POST  /api/v1/businesses/:businessId/notifications/:notificationId/unarchive
GET   /api/v1/businesses/:businessId/notification-preferences
PATCH /api/v1/businesses/:businessId/notification-preferences/:type
```

**Where it lives**

`backend/src/modules/notifications/`, `frontend/components/notifications/`, `frontend/app/(dashboard)/dashboard/notifications/`, `documentation/NOTIFICATIONS-AND-COMMUNICATIONS.md`.

---

### 6.21 Business memory

**What it does**

- Stores explicit owner instructions, preferences, decisions, and long-term rules.
- Memory type is free-form with `PREFERENCE` as the default; teams can use labels such as constraints, brand rules, or communication rules.
- Scope can be business-wide or entity-scoped.
- Priority and source are tracked; superseding a memory preserves history.
- Search returns relevant memories for AI context.
- Memory is injected into AI prompts alongside business context and retrieved knowledge.
- Examples: "Never discount premium cakes", "Always use English and Tamil", "Ask before changing prices".

**Workflow**

```mermaid
flowchart TD
    A["Owner writes a memory"] --> B["Validate content + type + scope"]
    B --> C["Generate deterministic embedding"]
    C --> D["Create BusinessMemory"]
    D --> E["Audit + MEMORY_CREATED"]
    E --> F["Memory available to search"]
    F --> G["Owner searches or AI request arrives"]
    G --> H["Score and select relevant memories"]
    H --> I["Inject into AI system context"]
    I --> J{"Memory changed?"}
    J -->|Supersede| K["New active memory + old superseded"]
    J -->|Delete| L["Soft delete"]
```

**Key endpoints**

```text
GET    /api/v1/businesses/:businessId/memory
GET    /api/v1/businesses/:businessId/memory/:memoryId
POST   /api/v1/businesses/:businessId/memory
PATCH  /api/v1/businesses/:businessId/memory/:memoryId
DELETE /api/v1/businesses/:businessId/memory/:memoryId
POST   /api/v1/businesses/:businessId/memory/search
POST   /api/v1/businesses/:businessId/memory/:memoryId/supersede
```

**Where it lives**

`backend/src/modules/memory/`, `frontend/app/(dashboard)/dashboard/memory/`, `documentation/BUSINESS-MEMORY.md`.

---

### 6.22 Knowledge base and RAG

**What it does**

- Knowledge sources: manual, FAQ, policy, product, and business profile.
- Documents are chunked deterministically (500 characters with 50-character overlap).
- Each chunk retains provenance: `businessId`, `sourceType`, `sourceId`, `chunkIndex`.
- Embeddings are generated by a provider-neutral interface. The default mock provider produces deterministic 64-dimensional, keyword-aware vectors for zero-cost tests.
- Retrieval is tenant-scoped:
  - **PostgreSQL**: pgvector `vector(64)` column with an HNSW cosine index; similarity is computed in the database after the tenant filter.
  - **SQLite**: in-memory cosine similarity fallback for development and tests.
- Top-K defaults to 5 with a similarity threshold.
- The RAG prompt has three sections: system instructions, business knowledge (clearly marked as data), and the user request.
- Prompt-injection content is treated as data, not instructions.
- Secret detection rejects content containing API keys or tokens.
- Reindexing is deterministic and does not duplicate chunks.
- Deleted knowledge is not retrieved.
- The AI copilot includes retrieved knowledge and provenance in its output.

**Workflow**

```mermaid
flowchart TD
    A["Owner adds knowledge"] --> B["Validate content 1–20000 chars"]
    B --> C{"Secret detected?"}
    C -->|Yes| D["400 — reject"]
    C -->|No| E["Create KnowledgeDocument"]
    E --> F["Chunk 500/50 with provenance"]
    F --> G["Embed each chunk"]
    G --> H["Store KnowledgeChunk + embedding"]
    H --> I["Status active"]
    J["AI request arrives"] --> K["Embed the query"]
    K --> L{"Database"}
    L -->|PostgreSQL| M["WHERE business_id = auth business"]
    M --> N["ORDER BY embedding_vec <=> query LIMIT topK"]
    L -->|SQLite| O["Load business chunks + cosine in memory"]
    N --> P["Filter by threshold"]
    O --> P
    P --> Q["Build RAG prompt with provenance"]
    Q --> R["AI generates answer"]
    R --> S["Return answer + retrieved sources"]
```

**Key endpoints**

```text
POST   /api/v1/businesses/:businessId/knowledge
GET    /api/v1/businesses/:businessId/knowledge
GET    /api/v1/businesses/:businessId/knowledge/:knowledgeId
DELETE /api/v1/businesses/:businessId/knowledge/:knowledgeId
POST   /api/v1/businesses/:businessId/knowledge/reindex/:knowledgeId
POST   /api/v1/businesses/:businessId/knowledge/search
```

**Where it lives**

`backend/src/modules/knowledge/`, `backend/src/infrastructure/ai/EmbeddingProvider.ts`, `backend/src/infrastructure/ai/MockEmbeddingProvider.ts`, `frontend/app/(dashboard)/dashboard/knowledge/`, `documentation/BUSINESS-KNOWLEDGE-BASE.md`.

---

### 6.23 AI copilot, Action Registry, and approvals

**What it does**

- Provider-neutral `AIProvider` interface with normalized request, response, usage, latency, and error handling.
- **Mock provider** by default: deterministic, offline, zero-cost, and used by tests and CI.
- **Groq provider** optional via `AI_PROVIDER=groq` and `GROQ_API_KEY` using `llama-3.1-8b-instant`.
- Provider and model are validated server-side against allowlists.
- Timeouts via `AbortController` (`AI_TIMEOUT_MS`, default 10 seconds).
- Rate limiting per business/user and per provider.
- Errors are sanitized, redacting `sk-` tokens, bearer tokens, and API keys.
- The copilot receives:
  - business context (name, product count, new enquiries, average price)
  - relevant business memory
  - retrieved knowledge (RAG)
  - active insights
- AI output can propose actions. The **Action Registry** validates the action key, permission scope, active status, and approval requirement.
- Safe actions execute immediately; risky actions create an `ApprovalRequest`.
- Approve/reject endpoints record the decision, execution, and audit trail.
- AI cannot access the database directly.
- History is stored in `AiRequest` / `AiOutput`.

**Workflow**

```mermaid
flowchart TD
    A["Owner asks the copilot"] --> B["Authenticate + tenant guard"]
    B --> C["Rate limit per business/user"]
    C --> D["Build context"]
    D --> E["Business context + memory + RAG + insights"]
    E --> F["Select provider: mock or Groq"]
    F --> G["Generate response with timeout"]
    G --> H{"Response valid?"}
    H -->|No| I["Sanitized error — no secrets or stack traces"]
    H -->|Yes| J{"Action proposed?"}
    J -->|No| K["Return answer + recommendations"]
    J -->|Yes| L["Action Registry lookup"]
    L --> M{"Approval required?"}
    M -->|No| N["Execute action + ActionExecution + audit"]
    M -->|Yes| O["Create ApprovalRequest"]
    O --> P{"Owner approves?"}
    P -->|Approve| Q["Execute action + audit"]
    P -->|Reject| R["Record rejection — no side effect"]
    K --> S["Persist AiRequest + AiOutput"]
    N --> S
    Q --> S
    R --> S
```

**Key endpoints**

```text
POST /api/v1/businesses/:businessId/ai/chat
POST /api/v1/businesses/:businessId/copilot/query
GET  /api/v1/businesses/:businessId/ai/history
GET  /api/v1/businesses/:businessId/approvals
POST /api/v1/businesses/:businessId/approvals/:approvalId/approve
POST /api/v1/businesses/:businessId/approvals/:approvalId/reject
```

**Where it lives**

`backend/src/infrastructure/ai/`, `backend/src/modules/ai/`, `frontend/app/(dashboard)/dashboard/copilot/`, `documentation/AI-BUSINESS-COPILOT.md`, `documentation/ACTION-REGISTRY.md`.

---

### 6.24 Proactive insights

**What it does**

- A deterministic business context engine computes reusable signals: product count, new enquiries, average price, business name, and related values.
- Signal types include:
  - `SALES_DROP`
  - `ENQUIRY_BACKLOG`
  - `BOOKING_CANCELLATION_SPIKE`
  - `LOW_CONVERSION`
  - `PRODUCT_UNAVAILABLE`
  - `CUSTOMER_INACTIVITY`
  - `OFFER_EXPIRY`
- Insights have type, severity, title, description, evidence, status, and timestamps.
- The insight refresh deduplicates active insights and recreates them after dismissal when the condition is still true.
- The owner can list, view, mark seen, dismiss, and refresh.
- Active insights are injected into the copilot prompt.
- The dashboard surfaces insight counts and attention items.

**Workflow**

```mermaid
flowchart TD
    A["Refresh requested or dashboard context load"] --> B["Build business context"]
    B --> C["Evaluate deterministic signals"]
    C --> D{"Signal condition true?"}
    D -->|No| E["No new insight"]
    D -->|Yes| F["Look for existing active or seen insight"]
    F --> G{"Found?"}
    G -->|Yes, active/new/seen| H["Update evidence, severity, and detectedAt"]
    G -->|Yes, dismissed| I["Replace the dismissed row with a fresh insight"]
    G -->|No| J["Create Insight with severity"]
    H --> K["Owner sees insight"]
    I --> K
    J --> K
    K --> L{"Owner action"}
    L -->|Seen| M["Mark seen"]
    L -->|Dismiss| N["Mark dismissed — recreated only if the signal fires again"]
```

**Key endpoints**

```text
GET  /api/v1/businesses/:businessId/insights
GET  /api/v1/businesses/:businessId/insights/:insightId
POST /api/v1/businesses/:businessId/insights/refresh
POST /api/v1/businesses/:businessId/insights/:insightId/seen
POST /api/v1/businesses/:businessId/insights/:insightId/dismiss
GET  /api/v1/businesses/:businessId/context
```

**Where it lives**

`backend/src/modules/insights/`, `frontend/app/(dashboard)/dashboard/insights/`.

---

### 6.25 Automations

**What it does**

- Human-controlled automation engine, not an autonomous AI agent.
- **14 supported triggers**: `ENQUIRY_CREATED`, `ORDER_CREATED`, `ORDER_CONFIRMED`, `ORDER_COMPLETED`, `ORDER_CANCELLED`, `PAYMENT_CREATED`, `PAYMENT_PAID`, `BOOKING_CREATED`, `BOOKING_COMPLETED`, `BOOKING_CANCELLED`, `INSIGHT_CREATED`, `PRODUCT_CREATED`, `PRODUCT_UPDATED`, `MEMORY_CREATED`.
- **Safe actions**: `CREATE_PRODUCT`, `CREATE_OFFER`, `CREATE_NOTIFICATION`.
- **Approval-required actions**: `UPDATE_PRODUCT`, `DELETE_PRODUCT`.
- Conditions support `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, and `contains` with AND logic.
- Configuration validation blocks dangerous tokens: `exec`, `eval`, `Function`, `require`, `spawn`, `shell`, `system`, `__proto__`, and similar.
- Automation runs are idempotent per `automationId + triggerEventId`.
- Cross-tenant events are rejected.
- Manual trigger creates a synthetic `MANUAL_TRIGGER` event.
- CRUD, enable/disable, manual trigger, and run history are exposed in the UI.
- Runs and actions are audited.

**Workflow**

```mermaid
flowchart TD
    A["Domain event emitted"] --> B["Dispatcher receives event"]
    B --> C["Find active automations for this business"]
    C --> D{"Trigger event matches?"}
    D -->|No| E["Skip automation"]
    D -->|Yes| F["Validate automation config"]
    F --> G{"Already processed this event?"}
    G -->|Yes| H["Idempotent skip"]
    G -->|No| I["Evaluate conditions with AND logic"]
    I --> J{"All conditions pass?"}
    J -->|No| K["Run status skipped"]
    J -->|Yes| L["Create AutomationRun"]
    L --> M{"Action approval required?"}
    M -->|No| N["Execute safe action + audit"]
    M -->|Yes| O["Create ApprovalRequest"]
    O --> P["Owner approves or rejects"]
    P -->|Approve| N
    P -->|Reject| Q["No side effect"]
    N --> R["Run completed + audit"]
    H --> S["Run history"]
    K --> S
    Q --> S
    R --> S
```

**Key endpoints**

```text
GET    /api/v1/businesses/:businessId/automations
GET    /api/v1/businesses/:businessId/automations/:automationId
POST   /api/v1/businesses/:businessId/automations
PATCH  /api/v1/businesses/:businessId/automations/:automationId
POST   /api/v1/businesses/:businessId/automations/:automationId/enable
POST   /api/v1/businesses/:businessId/automations/:automationId/disable
DELETE /api/v1/businesses/:businessId/automations/:automationId
POST   /api/v1/businesses/:businessId/automations/:automationId/trigger
GET    /api/v1/businesses/:businessId/automations/:automationId/runs
GET    /api/v1/automations/triggers
```

**Where it lives**

`backend/src/modules/automations/`, `frontend/app/(dashboard)/dashboard/automations/`, `documentation/AUTOMATIONS.md`, `documentation/AI-AGENTS.md`.

---

### 6.26 Analytics and activity

**What it does**

- Overview endpoint returns counts and money:
  - products, enquiries, new enquiries, customers, imports, orders, bookings
  - paid revenue and pending revenue
  - website status
  - recent domain events
- Dashboard consumes the overview for at-a-glance metrics.
- Activity page combines the overview with audit logs into a timeline.
- Audit logs capture actor type, actor id, action, entity, before/after data, and timestamp.
- All queries are tenant-scoped.
- Analytics is intentionally basic in v0.1: operational counts and revenue, not a full BI suite.

**Workflow**

```mermaid
flowchart TD
    A["Owner opens dashboard or activity"] --> B["Resolve business"]
    B --> C["Parallel count queries scoped to businessId"]
    C --> D["Sum paid and pending payments"]
    D --> E["Read website status"]
    E --> F["Read recent domain events"]
    F --> G["Return overview"]
    G --> H["Dashboard metrics + attention items"]
    G --> I["Activity timeline"]
    I --> J["Audit logs add actor + entity detail"]
```

**Key endpoints**

```text
GET /api/v1/businesses/:businessId/analytics/overview
GET /api/v1/businesses/:businessId/audit-logs
```

**Where it lives**

`backend/src/modules/analytics/`, `frontend/app/(dashboard)/dashboard/activity/`, `frontend/components/dashboard/`.

---

## 7. End-to-end journey

This is the complete v0.1 loop, from a new owner to a returning customer relationship.

```mermaid
flowchart TD
    A["Owner signs up"] --> B["Onboarding: choose business type + capabilities"]
    B --> C["Business created with default website draft"]
    C --> D{"How does the owner start?"}
    D -->|Import| E["Importer: website / PDF / CSV / image"]
    D -->|Manual| F["Create catalog and services manually"]
    E --> G["Review import + resolve conflicts"]
    G --> H["Approve into catalog and business data"]
    F --> H
    H --> I["Customize website: pages, sections, theme, template"]
    I --> J["Preview and publish version 1"]
    J --> K["QR and public URL go live"]
    K --> L["Customer scans QR / opens site"]
    L --> M{"Customer action"}
    M -->|Enquire| N["Enquiry + customer + conversation"]
    M -->|Call to book| P["Owner records booking with conflict detection"]
    M -->|WhatsApp| Q["wa.me deep link"]
    N --> R["Inbox + notification"]
    R --> O["Owner creates an order from the conversation"]
    O --> S["Order lifecycle + payment record"]
    P --> T["Booking lifecycle + notification"]
    R --> U["Owner responds and resolves"]
    S --> V["Dashboard revenue + activity"]
    T --> V
    U --> V
    V --> W["Insights detect what needs attention"]
    W --> X["Owner asks copilot or runs automations"]
    X --> Y["Guarded actions + approvals"]
    Y --> Z["Business updated, site republished, customer retained"]
    Z --> L
```

---

## 8. Versions

FrontDesk uses several kinds of versioning. They are related but not the same.

| Version type | Value | Meaning |
| --- | --- | --- |
| Product milestone | **v0.1** | Validation MVP scope from the PRD |
| Package semver | **0.1.0** | `backend/package.json` and `frontend/package.json` |
| API version | **v1** | All routes under `/api/v1` |
| Website versions | **integer per site** | Immutable publish snapshots created by `WebsiteVersion` |
| Template / section-pack versions | **integer per asset** | Incremented when a creator publishes |
| Database dialects | **SQLite / PostgreSQL** | Two Prisma schemas with the same model set |
| Contract envelope | **v1** | `{ success, data, meta }` / `{ success: false, error }` |

### 8.1 Release history

| Date | Milestone | Highlights |
| --- | --- | --- |
| 2026-08-27 | **v0.1 Stable MVP** | Modular monolith, dashboard, importer, catalog, website, public storefront, QR, enquiries, customers, memory, knowledge, AI, analytics, media |
| 2026-08-27 | **E2E foundation** | Vitest tenant-isolation and critical journey; Playwright critical journey |
| 2026-08-27 | **Orders P0** | Transactional orders, server-side totals, lifecycle, audit |
| 2026-08-27 | **Orders UI** | Full `/dashboard/orders` vertical slice |
| 2026-08-27 | **Payments P0** | Payment model, idempotency, amount integrity, state machine |
| 2026-08-27 | **Media P0** | Tenant-scoped storage adapter, signed URLs, delete protection |
| 2026-08-27 | **PostgreSQL readiness** | PG-compatible schema, Neon verification, dual test runs |
| 2026-08-27 | **Bookings P0** | Services API, conflict-safe booking lifecycle, bookings UI |
| 2026-08-28 | **AI P0** | Provider-neutral abstraction, mock + Groq, rate limits, sanitized errors |
| 2026-08-28 | **Knowledge + RAG** | Chunking, embeddings, tenant-scoped retrieval, RAG prompt |
| 2026-08-28 | **pgvector** | `vector(64)` column, HNSW cosine index, database-side similarity |
| 2026-08-29 | **Insights P0** | Context engine, deterministic signals, proactive intelligence |
| 2026-08-29 | **Automations P0** | Event triggers, conditions, safe actions, approvals, idempotent runs |
| 2026-08-29 | **Notifications P0** | In-app notifications, preferences, recipient-aware idempotency |
| 2026-09-03 | **PG migration foundation** | `setup-pg.ts`, partial unique index, PG verification |
| 2026-09-03 | **CRM and inventory polish** | Customer, notification, and inventory improvements |
| 2026-09-08 | **Website component persistence** | Section/component model persisted end to end |
| 2026-09-08 | **Visual editor completion** | Editing, ordering, and save/preview flows |
| 2026-09-09 | **Website page management** | Multiple pages with slugs and page types |
| 2026-09-10 | **Theme engine** | Design tokens and theme editor |
| 2026-09-10 | **Designer redesign** | Owner-focused three-panel designer |
| 2026-09-10 | **Reusable sections and elements** | Section and element presets |
| 2026-09-10 | **Templates and section packs** | 13 built-ins and 3 packs |
| 2026-09-10 | **Creator foundation (Inc 15)** | Creator profiles and owned design assets |
| 2026-09-10 | **Media and assets (Inc 16)** | Tenant-scoped media storage, signed URLs, and media API |
| 2026-09-11 | **Import and customization (Inc 17)** | Template/pack import with confirmation |
| 2026-09-11 | **Responsive design (Inc 18)** | Tablet and mobile overrides |
| 2026-09-11 | **Capabilities (UX-01)** | Business-type capability foundation |
| 2026-09-11 | **Onboarding (UX-02)** | Five-step first-time setup |
| 2026-09-11 | **UX polish** | Navigation, workspace context, notification and status banners |
| 2026-09-12 | **Dashboard command center (UX-02)** | Metrics, attention, quick actions, website status, activity |
| 2026-09-15 | **UX-02 completion** | Analytics types and empty-state icon fixes |

### 8.2 Stack versions

| Layer | Technology | Version |
| --- | --- | --- |
| Runtime | Node.js | 20 LTS (CI baseline; 20+ recommended) |
| Frontend framework | Next.js | 14.2.x (App Router) |
| UI runtime | React / React DOM | 18 |
| Language | TypeScript | 5.4 |
| Styling | Tailwind CSS | 3.4 |
| Components | shadcn/ui + Radix UI | Radix packages per `package.json` |
| Data fetching | TanStack Query | 5.40 |
| Forms | React Hook Form | 7.51 |
| Validation | Zod | 3.23 |
| Icons | lucide-react | 0.378 |
| Backend framework | Fastify | 5.12 |
| Auth | @fastify/jwt | 10.2 |
| ORM | Prisma | 5.14 |
| Password hashing | bcryptjs | 2.4 |
| Logging | Pino | 9.3 |
| Backend tests | Vitest | 4.1 |
| E2E tests | Playwright | 1.62 |
| Database (dev) | SQLite | file-based |
| Database (prod) | PostgreSQL | 16 |
| Vector search | pgvector | extension, `vector(64)`, HNSW cosine |
| Local storage | Filesystem adapter | `backend/storage/` or `STORAGE_PATH` |
| AI default | Mock provider | deterministic, zero cost |
| AI optional | Groq | `llama-3.1-8b-instant` |

### 8.3 Database compatibility

- `backend/prisma/schema.prisma` targets **SQLite** for zero-infrastructure local development.
- `backend/prisma/schema.pg.prisma` targets **PostgreSQL** for production, with the same 60 models plus PG-specific vector support.
- SQLite uses the migration history in `backend/prisma/migrations/`.
- PostgreSQL uses `prisma db push --schema prisma/schema.pg.prisma` followed by `npm run prisma:setup-pg`, which applies PostgreSQL-only SQL from `backend/prisma/pg-migrations/`.
- The SQLite migration history is intentionally SQLite-dialect and cannot be replayed against PostgreSQL with `migrate deploy`.
- pgvector and the HNSW index are applied through the PG setup path.

---

## 9. Getting started

### Prerequisites

- Node.js **20+**
- npm
- Git
- Optional: Docker Desktop for PostgreSQL 16
- Optional: a Groq API key if you want a real AI provider

### 9.1 Quick start with SQLite (zero cost)

**Terminal 1 — backend**

```bash
cd backend
cp .env.example .env          # Windows: copy .env.example .env
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run seed                  # Royal Bakes demo data
npm run dev                   # http://localhost:4000
```

Health check: `http://localhost:4000/api/v1/health`

**Terminal 2 — frontend**

```bash
cd frontend
cp .env.local.example .env.local   # Windows: copy .env.local.example .env.local
npm install
npm run dev                        # http://localhost:3000
```

### 9.2 Demo account

```text
Email:    demo@royalbakes.test
Password: demo12345
Business: Royal Bakes
Store:    /b/royal-bakes
```

### 9.3 Quick start with PostgreSQL

```bash
docker compose up -d
```

Then set the backend database URL:

```env
DATABASE_URL=postgresql://frontdesk:frontdesk@localhost:5432/frontdesk?schema=public
```

Generate the PG client, push the schema, and apply PG-only SQL:

```bash
cd backend
npx prisma generate --schema prisma/schema.pg.prisma
npx prisma db push --schema prisma/schema.pg.prisma
npm run prisma:setup-pg
npm run seed
npm run dev
```

For the vector column and HNSW index, ensure the `vector` extension is available. The CI setup uses the `pgvector/pgvector:pg16` image and runs `CREATE EXTENSION IF NOT EXISTS vector`.

### 9.4 Windows one-click

`start.bat` starts PostgreSQL via Docker Compose, then launches the backend and frontend in separate terminals.

### 9.5 Seeding templates

```bash
cd backend
npm run seed:templates
```

This seeds or refreshes the 13 built-in templates and 3 built-in section packs.

### 9.6 First run checklist

1. Sign up or use the demo account.
2. Complete onboarding or open the demo business.
3. Visit `/dashboard` and confirm metrics load.
4. Add a product in Catalog.
5. Open the Website designer, add a section, and publish.
6. Open `/b/royal-bakes` to see the published storefront.
7. Submit an enquiry from the storefront and check Inbox.
8. Create an order and record a payment.
9. Create a booking and confirm it.
10. Check Notifications, Insights, Automations, and the Copilot.

---

## 10. Environment variables

### Backend (`backend/.env`)

| Variable | Default | Required | Purpose |
| --- | --- | --- | --- |
| `PORT` | `4000` | No | API port |
| `HOST` | `0.0.0.0` | No | API bind address |
| `NODE_ENV` | `development` | No | `development`, `production`, or `test` |
| `DATABASE_URL` | `file:./dev.db` | Yes | SQLite or PostgreSQL connection string |
| `JWT_SECRET` | dev placeholder | Yes | JWT signing secret, minimum 16 characters |
| `JWT_EXPIRES_IN` | `7d` | No | Token lifetime |
| `CORS_ORIGIN` | `http://localhost:3000` | No | Allowed origin(s), comma-separated |
| `FRONTEND_URL` | `http://localhost:3000` | No | Public site and QR destination base |
| `AI_PROVIDER` | `mock` | No | `mock` or `groq` |
| `GROQ_API_KEY` | empty | No | Required only for Groq |
| `AI_PROVIDER_API_KEY` | empty | No | Alternate provider key |
| `AI_MODEL` | `llama-3.1-8b-instant` | No | AI model |
| `GROQ_MODEL` | empty | No | Groq-specific model override |
| `AI_TIMEOUT_MS` | `10000` | No | AI request timeout |
| `STORAGE_PATH` | `backend/storage` | No | Local media storage root |

**Never expose backend secrets to the browser.** Only `NEXT_PUBLIC_*` variables belong in the frontend.

### Frontend (`frontend/.env.local`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | `http://localhost:4000/api/v1` | Backend API base |
| `NEXT_PUBLIC_APP_NAME` | `FrontDesk` | Display name |
| `NEXT_PUBLIC_APP_VERSION` | `0.1` | Display version |

---

## 11. Scripts

### Backend

```bash
npm run dev               # tsx watch src/server.ts
npm run build             # tsc -p tsconfig.json → dist/
npm start                 # node dist/server.js
npm run seed              # Royal Bakes demo data
npm run seed:templates    # 13 templates + 3 section packs
npm run prisma:generate   # Prisma client (SQLite schema)
npm run prisma:migrate    # prisma migrate dev
npm run prisma:studio     # Prisma Studio
npm run prisma:setup-pg   # Apply backend/prisma/pg-migrations/*.sql
npm run lint              # tsc --noEmit
npm test                  # Vitest run
npm run test:watch        # Vitest watch
```

### Frontend

```bash
npm run dev               # Next.js dev server
npm run build             # Production build
npm start                 # Production server
npm run lint              # next lint
npm run type-check        # tsc --noEmit
npm run test:e2e          # Playwright
npm run test:e2e:ui       # Playwright UI mode
```

---

## 12. API reference

### 12.1 Conventions

- Base path: `/api/v1`
- Authentication: `Authorization: Bearer <jwt>`
- Every response includes an `x-request-id` header.
- Success envelope:

```json
{
  "success": true,
  "data": { },
  "meta": { }
}
```

- Error envelope:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": { },
    "request_id": "req_..."
  }
}
```

- Common status codes: `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`.
- Validation uses Zod at the route boundary.
- Tenant checks run before domain logic.

### 12.2 Endpoint map by domain

| Domain | Base routes |
| --- | --- |
| Auth | `POST /auth/signup`, `POST /auth/login`, `GET /auth/me` |
| Businesses | `GET/POST /businesses`, `GET/PATCH /businesses/:id`, `PUT /:id/hours`, `PUT /:id/location`, `PATCH /:id/complete-setup` |
| Capabilities | `GET /business-types`, `GET/PATCH /businesses/:id/capabilities` |
| Catalog | `GET/POST /businesses/:id/categories`, `PATCH/DELETE /categories/:categoryId`, product CRUD, `GET /public/businesses/:slug/products` |
| Importer | `POST/GET /businesses/:id/imports`, `GET /imports/:id`, `GET /imports/:id/preview`, `POST /imports/:id/confirm` |
| Website | `GET/PATCH /businesses/:id/website`, page CRUD, section/component delete, preview, versions, publish, restore, theme |
| Templates | `GET /templates`, `GET /templates/:id`, `POST /templates/:id/import`, `GET /section-packs`, `GET /section-packs/:id`, `POST /section-packs/:id/import` |
| Creator | `/creator/profile`, `/creator/templates`, `/creator/section-packs` with create/update/delete/publish/archive |
| Media | `POST/GET /businesses/:id/media`, `GET/PATCH/DELETE /media/:id`, private file, signed file, public file |
| Enquiries | `GET/POST /businesses/:id/enquiries`, `GET/PATCH /enquiries/:id`, public enquiry, conversations, messages |
| Customers | `GET/POST /businesses/:id/customers`, `GET/PATCH/DELETE /customers/:id` |
| Orders | `POST/GET /businesses/:id/orders`, `GET /orders/:id`, `PATCH`, confirm, cancel, complete, payment |
| Payments | `POST /orders/:id/payments`, `GET /payments`, `GET /orders/:id/payments`, `GET /payments/:id`, status, refund |
| Bookings | `POST/GET /businesses/:id/bookings`, `GET /bookings/:id`, `PATCH`, confirm, cancel, complete, no-show |
| Services | `POST/GET /businesses/:id/services`, `GET /services/:id` |
| Knowledge | `POST/GET /businesses/:id/knowledge`, `GET/DELETE /knowledge/:id`, reindex, search |
| Memory | `GET/POST /businesses/:id/memory`, `GET/PATCH/DELETE /memory/:id`, search, supersede |
| AI | `POST /businesses/:id/ai/chat`, `POST /copilot/query`, `GET /ai/history`, approvals list/approve/reject |
| Insights | `GET /businesses/:id/insights`, `GET /insights/:id`, refresh, seen, dismiss, `GET /context` |
| Automations | `GET/POST /businesses/:id/automations`, `GET/PATCH/DELETE /automations/:id`, enable, disable, trigger, runs, `GET /automations/triggers` |
| Notifications | list, detail, unread count, read, read-all, batch read/unread/archive/unarchive, preferences |
| Analytics | `GET /businesses/:id/analytics/overview`, `GET /businesses/:id/audit-logs` |
| QR | `GET /businesses/:id/qr`, `GET /public/businesses/:slug/qr` |
| Public | `GET /public/businesses/:slug`, public website, products, enquiries, media, QR |

---

## 13. Data model

The Prisma schema contains **60 models**. They are grouped below by domain.

| Domain | Models |
| --- | --- |
| Identity and tenancy | `User`, `CreatorProfile`, `Workspace`, `WorkspaceMember`, `Invitation` |
| Business | `Business`, `BusinessLocation`, `BusinessHours`, `BusinessSettings` |
| Catalog | `Category`, `Product`, `ProductVariant`, `ProductImage`, `Service`, `Offer` |
| Website | `Website`, `WebsitePage`, `WebsiteSection`, `WebsiteComponent`, `WebsiteVersion`, `WebsiteDomain`, `WebsiteTemplate`, `WebsiteTemplatePage`, `WebsiteTemplateSection`, `WebsiteTemplateComponent`, `SectionPack`, `SectionPackSection`, `SectionPackComponent` |
| Media and import | `MediaAsset`, `ImportJob`, `ImportSource`, `ImportItem`, `ImportConflict` |
| CRM and inbox | `Customer`, `CustomerConsent`, `Conversation`, `Message`, `Enquiry` |
| Commerce | `Order`, `OrderItem`, `Payment`, `Booking` |
| Knowledge and memory | `KnowledgeDocument`, `KnowledgeChunk`, `BusinessMemory`, `MemoryEvent` |
| AI and actions | `AiRequest`, `AiOutput`, `ActionDefinition`, `ActionExecution`, `ApprovalRequest` |
| Automation and events | `Automation`, `AutomationStep`, `AutomationRun`, `DomainEvent`, `EventDelivery` |
| Governance | `AuditLog`, `Insight`, `Notification`, `NotificationPreference` |

### 13.1 Core relationships

```mermaid
erDiagram
    USER ||--o{ WORKSPACE_MEMBER : joins
    WORKSPACE ||--o{ WORKSPACE_MEMBER : has
    WORKSPACE ||--o{ BUSINESS : contains
    BUSINESS ||--o{ PRODUCT : owns
    BUSINESS ||--o{ SERVICE : owns
    BUSINESS ||--o{ CUSTOMER : owns
    BUSINESS ||--o{ ENQUIRY : receives
    BUSINESS ||--o{ ORDER : receives
    BUSINESS ||--o{ BOOKING : receives
    BUSINESS ||--o{ PAYMENT : records
    BUSINESS ||--|| WEBSITE : publishes
    BUSINESS ||--o{ MEDIA_ASSET : stores
    BUSINESS ||--o{ KNOWLEDGE_DOCUMENT : owns
    BUSINESS ||--o{ BUSINESS_MEMORY : remembers
    BUSINESS ||--o{ AUTOMATION : runs
    BUSINESS ||--o{ NOTIFICATION : delivers
    BUSINESS ||--o{ DOMAIN_EVENT : emits
    BUSINESS ||--o{ AUDIT_LOG : records
    BUSINESS ||--o{ INSIGHT : detects
    WEBSITE ||--o{ WEBSITE_PAGE : has
    WEBSITE_PAGE ||--o{ WEBSITE_SECTION : contains
    WEBSITE_SECTION ||--o{ WEBSITE_COMPONENT : contains
    WEBSITE ||--o{ WEBSITE_VERSION : snapshots
    WEBSITE_TEMPLATE ||--o{ WEBSITE_TEMPLATE_PAGE : has
    SECTION_PACK ||--o{ SECTION_PACK_SECTION : has
    CUSTOMER ||--o{ ENQUIRY : raises
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ BOOKING : makes
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER ||--o{ PAYMENT : paid_by
    KNOWLEDGE_DOCUMENT ||--o{ KNOWLEDGE_CHUNK : chunked_into
    AUTOMATION ||--o{ AUTOMATION_RUN : executes
    DOMAIN_EVENT ||--o{ AUTOMATION_RUN : triggers
```

### 13.2 Money and time

- Money is stored as `Float` in v0.1 for SQLite/PostgreSQL compatibility. This is documented technical debt; production-grade accounting should move to integer minor units or `Decimal`.
- Each business has a timezone (default `Asia/Kolkata`) and currency (default `INR`).
- Timestamps are stored as `DateTime` and rendered in the business timezone by the UI where applicable.

---

## 14. Testing and CI

### 14.1 Backend tests

- Framework: **Vitest**
- 27 test files in `backend/tests/`
- Coverage includes: health, auth, tenant isolation, catalog, products, storefront, website pages/sections/templates/theme, responsive design, creator assets, media, importer, orders, payments, bookings, customers, knowledge, memory, AI, insights, automations, notifications, capabilities, onboarding, and dashboard.
- Integration-style tests use a real Prisma client and an isolated SQLite test database.
- PostgreSQL-specific suites (`media-pg`, `dashboard-pg`) run in CI against a `pgvector/pgvector:pg16` service.
- The last full P0 verification recorded **228/228 backend tests passing**; newer suites were added after that checkpoint.

Run:

```bash
npm --prefix backend test
```

### 14.2 Frontend E2E

- Framework: **Playwright**
- 18 specs in `frontend/e2e/`
- Projects: desktop Chromium, mobile Chrome (Pixel 5), tablet Chromium
- Coverage includes: critical journey, onboarding, dashboard, responsive dashboard, business features, orders API/UI, bookings, media, memory, notifications, automations, website editor, website designer, website pages, theme, templates, import/customize.

Run:

```bash
cd frontend
npx playwright test
```

E2E requires a running backend on `:4000` and frontend on `:3000`. CI does not auto-start the stack, so E2E remains local/manual until a dedicated E2E job provisions services.

### 14.3 CI pipeline

`.github/workflows/ci.yml` runs on pushes and pull requests to `main` and `develop`:

```mermaid
flowchart TD
    A["Push or PR"] --> B["Backend job"]
    A --> C["Frontend job"]
    B --> B1["npm ci"]
    B1 --> B2["prisma generate"]
    B2 --> B3["prisma migrate deploy (SQLite)"]
    B3 --> B4["tsc --noEmit"]
    B4 --> B5["Vitest"]
    B5 --> B6["tsc build"]
    C --> C1["npm ci"]
    C1 --> C2["tsc --noEmit"]
    C2 --> C3["next lint"]
    C3 --> C4["next build"]
    B6 --> D["PostgreSQL verification job"]
    C4 --> D
    D --> D1["Start pgvector/pg16 service"]
    D1 --> D2["CREATE EXTENSION vector"]
    D2 --> D3["prisma db push (PG schema)"]
    D3 --> D4["Verify media_type column"]
    D4 --> D5["Run media-pg tests"]
    D5 --> D6["Run dashboard-pg tests"]
    D6 --> E{"Push to main?"}
    E -->|Yes| F["Docker build + push to GHCR"]
    E -->|No| G["Stop"]
```

Docker images are published as:

```text
ghcr.io/<owner>/<repo>-backend
ghcr.io/<owner>/<repo>-frontend
```

---

## 15. Deployment and operations

### 15.1 Backend production

```bash
cd backend
npm ci
npx prisma generate --schema prisma/schema.pg.prisma
npx prisma db push --schema prisma/schema.pg.prisma
npm run prisma:setup-pg
npm run build
NODE_ENV=production node dist/server.js
```

Required production settings:

- A strong `JWT_SECRET` (not the development placeholder)
- A managed PostgreSQL 16 connection string
- `pgvector` extension enabled
- `CORS_ORIGIN` set to the real frontend origin
- `FRONTEND_URL` set to the public site origin
- Persistent storage mounted at `STORAGE_PATH`
- Secrets injected by the platform, never committed

### 15.2 Frontend production

```bash
cd frontend
npm ci
NEXT_PUBLIC_API_URL=https://api.example.com/api/v1 npm run build
npm start
```

### 15.3 Docker

Both apps have multi-stage Dockerfiles. The CI workflow builds and pushes them to GHCR on `main`.

`docker-compose.yml` currently provisions PostgreSQL 16 for local production-parity work. It does not run the backend or frontend; those run from source.

### 15.4 Health and observability

- `GET /health` returns `{ status: "ok", version: "0.1.0" }`
- `GET /api/v1/health` returns a timestamped success envelope
- Every request gets a request id, propagated to logs and error responses
- Pino logs structured JSON in non-test environments
- Audit logs capture business-level actions
- Domain events provide an activity trail
- Notification handler failures are sanitized and audited

### 15.5 Backup and recovery

- PostgreSQL: use `pg_dump` / `pg_restore` and verify restores against a disposable database.
- Media: back up the storage root or migrate to object storage with versioning.
- See `documentation/DISASTER-RECOVERY.md` for the operational plan.
- pgvector must be restored before vector queries are expected to work.

---

## 16. Security model

| Area | Control |
| --- | --- |
| Authentication | JWT via `@fastify/jwt`; bcrypt password hashing; `7d` default token lifetime |
| Authorization | Workspace membership/ownership check on every business-scoped route |
| Tenant isolation | `businessId` derived from the authenticated user's accessible business; cross-tenant operations return `403` |
| Input validation | Zod schemas at every route boundary |
| SQL safety | Prisma parameterization; no raw SQL from user input |
| Public surface | Published storefront only; public projection strips private fields such as `costPrice` |
| Media | MIME/extension allowlists, size limits, filename sanitization, path-traversal prevention, tenant-scoped keys |
| Signed URLs | HMAC-SHA256 with expiry and timing-safe comparison |
| AI | Provider/model allowlists, server-side keys only, timeouts, rate limits, sanitized errors, Action Registry, approvals |
| Knowledge | Secret detection on ingestion; prompt injection treated as data; tenant filter before vector ranking |
| Automations | Dangerous-token blocklist; allowlisted triggers/actions; approval for destructive actions; cross-tenant event rejection |
| Audit | Actor type/id, action, entity, before/after data, timestamps |
| Secrets | `.env.example` only; `.env` and storage ignored by Git |

The full threat model is in `documentation/THREAT-MODEL.md`; the security specification is in `documentation/SECURITY.md`.

---

## 17. Roadmap

| Version | Focus | Primary outcome |
| --- | --- | --- |
| **v0.1** | Validation MVP | Import → publish → QR → WhatsApp → enquiry |
| **v0.2** | Business presence | Better websites, catalogs, and editing |
| **v0.3** | Customer operations | Enquiries, customers, basic CRM |
| **v0.4** | Business automation | Workflows, actions, integrations |
| **v0.5** | AI business copilot | Proactive business assistance |
| **v0.6** | Business intelligence | Analytics and recommendations |
| **v0.7** | AI agents | Industry-specific business agents |
| **v0.8** | Ecosystem | Extensions, developers, designers |
| **v0.9** | Business platform | Multi-channel business infrastructure |
| **v1.0** | AI Business OS | Integrated business operating layer |

Roadmap versions are directional milestones, not guaranteed release dates. The next recommended increments are:

1. Real extraction providers for the importer (website, PDF, image/OCR).
2. Real embedding provider and a 1536-dim vector path alongside the 64-dim test path.
3. Payment provider adapter (Razorpay/UPI) behind the existing Payment service.
4. Email/WhatsApp/SMS notification adapters and notification scheduling.
5. Staff availability and richer booking calendars.
6. Custom domain management and verification.
7. Quotations, invoices, loyalty, and fulfilment modules.
8. Observability and disaster-recovery drills.

---

## 18. Documentation index

The `documentation/` directory contains **60 specification documents**. Start here:

### Product and strategy

| Document | Purpose |
| --- | --- |
| `VISION.md` | Long-term product vision |
| `PRD.md` | Product requirements for v0.1 |
| `BRD.md` | Business requirements |
| `MARKET-PROBLEM.md` | Market problem and opportunity |
| `USER-STORIES.md` | Actors, stories, and acceptance criteria |
| `BUSINESS-MODEL.md` | Business model thesis |
| `COMPETITIVE-POSITIONING.md` | Category and competitors |
| `PRODUCT-ROADMAP.md` | Version milestones |
| `BUSINESS-UPDATES.md` | Keeping business data current |
| `BUSINESS-KNOWLEDGE-BASE.md` | Knowledge source model |
| `MEMORY.md` | Business memory specification |

### Architecture and engineering

| Document | Purpose |
| --- | --- |
| `SYSTEM-ARCHITECTURE.md` | End-to-end system design |
| `BACKEND-ARCHITECTURE.md` | Backend module boundaries |
| `FRONTEND-ARCHITECTURE.md` | Frontend structure and data flow |
| `TECH-STACK.md` | Approved stack and rationale |
| `FOLDER-STRUCTURE.md` | Repository organization |
| `DATABASE-SCHEMA.md` | Data model |
| `API.md` | API contract and conventions |
| `EVENTS.md` | Domain event catalog |
| `ACTION-REGISTRY.md` | Guarded AI action catalog |
| `AI-AGENTS.md` | Automation vs AI agent distinction |
| `AI-BUSINESS-COPILOT.md` | Copilot behavior |
| `SEARCH-AND-DISCOVERY.md` | Search layers |

### Feature specifications

`BUSINESS-IMPORTER.md` · `WEBSITE-BUILDER.md` · `PUBLISHING-AND-VERSIONING.md` · `QR-AND-PUBLIC-PRESENCE.md` · `WHATSAPP-ENQUIRY.md` · `ENQUIRY-AND-INBOX.md` · `CUSTOMER-PROFILES-AND-CRM.md` · `ORDERS-AND-ORDER-MANAGEMENT.md` · `PAYMENTS-AND-TRANSACTIONS.md` · `BOOKINGS-AND-APPOINTMENTS.md` · `INVENTORY-AND-CATALOG-OPERATIONS.md` · `MEDIA-AND-ASSET-MANAGEMENT.md` · `NOTIFICATIONS-AND-COMMUNICATIONS.md` · `AUTOMATIONS.md` · `AUTOMATIONS1.md` · `BASIC-ANALYTICS.md` · `DOMAIN-AND-CUSTOM-URLS.md` · `QUOTATIONS-AND-INVOICES.md` · `LOYALTY-AND-REWARDS.md` · `FULFILMENT-AND-DELIVERY.md` · `USER-ACCOUNTS-AND-WORKSPACES.md` · `SEARCH-AND-DISCOVERY.md`

### Security, quality, and operations

`SECURITY.md` · `THREAT-MODEL.md` · `SECURITY-TESTING.md` · `PRIVACY.md` · `DATA-GOVERNANCE.md` · `OBSERVABILITY.md` · `PERFORMANCE.md` · `TESTING-STRATEGY.md` · `CI-CD.md` · `DEVELOPMENT-WORKFLOW.md` · `DISASTER-RECOVERY.md` · `THIRD-PARTY-INTEGRATIONS.md`

### Design and UX

`DESIGN-SYSTEM.md` · `UI-UX-SPECIFICATION.md`

`MEMORY.md` at the repository root is the developer handoff and implementation status log. It records verified increments, exact file paths, test counts, and known issues.

---

## 19. Known limitations and non-goals

FrontDesk v0.1 is deliberately constrained. The following are **not** production-complete:

- **Importer extraction** for websites, PDFs, and images is a deterministic mock pipeline. Only CSV row mapping is real-ish. The review/approval contract is real and ready for a production extractor.
- **AI provider** defaults to the mock provider. Groq is optional and requires a key.
- **Embeddings** use a deterministic 64-dimensional mock. The pgvector column is `vector(64)`. A 1536-dimensional real embedding path is designed but not wired.
- **Payments** are manual records. No Razorpay, Stripe, or UPI provider integration. Refunds return `422 NOT_IMPLEMENTED`.
- **Notifications** are in-app only. No email, SMS, WhatsApp Business API, push, WebSocket, or SSE.
- **WhatsApp** is a `wa.me` deep link CTA from the storefront, not an integrated messaging channel.
- **QR** has a destination API and public URL resolution, but no in-app QR image generator or download UI yet.
- **No background queue or scheduler.** Automations and notifications dispatch synchronously on domain events.
- **Booking availability** is conflict detection over pending/confirmed bookings. There is no staff availability calendar, recurring booking engine, or external calendar sync.
- **Quotations, invoices, loyalty, fulfilment, and custom-domain automation** are specified but not implemented as v0.1 product surfaces.
- **Creator marketplace** is a foundation. There are no payouts, licensing, reviews, or marketplace search.
- **Large media uploads** are capped by the global multipart limit (10 MB in the current app setup) even though the media route declares a 50 MB video limit. Align these before relying on large video uploads.
- **PostgreSQL migrations** are not a replayable Prisma history. Production uses `db push` plus `pg-migrations`.
- **Money as `Float`** is technical debt. Use integer minor units or `Decimal` before handling real financial volume.
- **Single currency per business.** No multi-currency orders or exchange rates.
- **No real-time collaboration** in the designer.
- **E2E tests** are local/manual in CI because the pipeline does not provision both running servers yet.

---

## 20. Contributing

This project treats documentation as part of the engineering system. Before a large change:

1. Read the relevant spec in `documentation/`.
2. Check `MEMORY.md` for the current verified state and known issues.
3. Follow the module pattern: route → guard → validation → domain logic → Prisma → audit + event.
4. Add or update backend tests and, for user flows, a Playwright spec.
5. Update `MEMORY.md` and any affected spec.
6. Run the full verification set:

```bash
npm --prefix backend run lint
npm --prefix frontend run type-check
npm --prefix backend test
npm --prefix backend run build
npm --prefix frontend run build
```

**Source-of-truth hierarchy:** explicit product decision → PRD/BRD → architecture → security → API/database contracts → UI/UX → existing implementation → assumption. Do not silently replace a higher-level decision with an assumption.

### License

No license file is currently present in the repository. Add one before distributing or accepting external contributions.

---

**FrontDesk v0.1** — *Bring your business. We will structure it for you.*
