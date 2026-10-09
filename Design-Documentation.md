# BottleMap — Design Documentation

## Table of Contents

- [Document Revision History](#document-revision-history)
- [1. System Architecture](#1-system-architecture)
  - [1.1 High-Level Architecture](#11-high-level-architecture)
  - [1.2 Component Overview](#12-component-overview)
  - [1.3 Key Data Flows](#13-key-data-flows)
  - [1.4 Technology Stack & External Libraries](#14-technology-stack--external-libraries)
  - [1.5 Architectural Decisions & Rationale](#15-architectural-decisions--rationale)
- [2. Design Details](#2-design-details)
  - [2.1 Android App Design](#21-android-app-design)
  - [2.2 Backend Design](#22-backend-design)
  - [2.3 Data Model](#23-data-model)
  - [2.4 API Specification](#24-api-specification)
  - [2.5 Menu Import Pipeline](#25-menu-import-pipeline)
  - [2.6 AI Components](#26-ai-components)
  - [2.7 Implementation-Level Decisions](#27-implementation-level-decisions)
- [3. Design Patterns](#3-design-patterns)

---

## Document Revision History

| Version | Date | Major Changes |
|---|---|---|
| 1.0 | 2026-10-04 | Initial document structure. |
| 1.1 | 2026-10-07 | Filled in Section 1 (architecture, components, data flows, technology stack, decisions) and the endpoint summary in 2.4 based on the Iteration 1 implementation. |
| 1.2 | 2026-10-07 | Marked the Iteration 1 implementation status in 2.2, 2.3, 2.5, and 2.6, and recorded the adopted extraction approach. |
| 1.3 | 2026-10-09 | Revised Section 1 against the deployed system: architecture diagram, component scope, technology stack, and three more architectural decisions. |

---

## 1. System Architecture

### 1.1 High-Level Architecture

BottleMap is a client-server system made of an Android app, a FastAPI backend, and a PostgreSQL database. The app talks only to the backend API over HTTPS. The server does all AI work; the app never calls Gemini directly.

![High-level architecture](docs/images/design/architecture.svg)

- After an upload the app gets a response right away and checks the result by polling.
- Menu processing runs as a background task inside the API process, not on a separate worker.
- The database has no public access; only the EC2 server can connect to it.
- Menu photos are kept in a private S3 bucket. The app sees them only through short-lived presigned URLs issued by the server.

### 1.2 Component Overview

| Component | Responsibility | Owner |
|---|---|---|
| Android app | Customer search and result screens; owner menu upload, review, and publish screens; API calls | Hojin Nam |
| Backend API | Request validation, temporary token login, menu upload/review/publish, operator bar list and upload history, catalog and search APIs | Haeul Yang |
| Menu import pipeline | Background processing after upload: extraction → matching → draft menu diff | Haeul Yang (extraction and matching modules: Jinwoo Park) |
| AI modules | Menu extraction (Gemini vision LLM), name normalization, product matching, evaluation set and experiments | Jinwoo Park |
| Data storage | PostgreSQL: bars, catalog (brands, products, aliases), published menus, upload and extraction records. <br>S3: uploaded menu photos | Haeul Yang (catalog content: Jinwoo Park) |

### 1.3 Key Data Flows

This section summarizes the three main flows. The full sequence for menu import is in [2.5 Menu Import Pipeline](#25-menu-import-pipeline).

**Menu registration (owner)**

1. The app picks a bar and uploads a menu photo with `POST /api/bars/{barId}/menu-imports`.
2. The server stores the photo in S3, creates the import records, and returns `202` right away.
3. A background task extracts each photo with Gemini, matches each product line against the catalog, builds a diff against the current menu, and sets the import to `ready_for_review`.
4. The app polls `GET /api/menu-imports/{id}` until it receives the review data.

**Review and publish (owner)**

5. The owner submits all review decisions at once with `POST /api/menu-imports/{id}/review-and-apply`.
6. The server re-validates the decisions and updates the catalog and the published menu in one transaction. AI is not called again at this step.

**Whisky search (customer)**

7. The app sends the search term to `GET /api/search/bars`.
8. The server normalizes the term and resolves it to catalog products (exact alias → brand → partial match, stopping at the first step that finds a product). It returns the bars whose published menu includes those products, with price and glass/bottle options. Search does not use embeddings or an LLM.

### 1.4 Technology Stack & External Libraries

| Area | Technologies |
|---|---|
| Android | Kotlin 2.4, Jetpack Compose, Material 3, Navigation Compose, ViewModel, Retrofit 2.11, OkHttp, Moshi · minSdk 26, targetSdk 36 |
| Backend | Python 3.12+, FastAPI, Uvicorn, SQLAlchemy 2, Alembic, psycopg 3, PyJWT, boto3, Pillow, uv (package manager) |
| Database | PostgreSQL 18 (local development, CI, and AWS RDS) |
| AI | Google Gemini `gemini-3.5-flash-lite` (thinking level medium), google-genai SDK |
| Infrastructure | AWS EC2 (Ubuntu 24.04), RDS, S3, Caddy (HTTPS), domain `bottlemap.o-r.kr` |
| Testing and CI/CD | Android: JUnit 4 unit tests. <br>Backend: pytest, pytest-cov.  <br>GitHub Actions runs the backend tests on pull requests and on pushes to `main`; when `main` passes, it is deployed to EC2 automatically and the deployment is checked against the commit hash reported by `/health`. |

### 1.5 Architectural Decisions & Rationale

| Decision | Rationale |
|---|---|
| AI results are never published directly; the operator confirms them in a review step before the menu changes. | Extraction and matching can be wrong, and a wrong product or price on a published menu misleads customers. The published menu changes only through `review-and-apply`, which accepts per-line corrections (product, name, prices, rejected lines, ignored changes). The Iteration 1 app confirms the AI proposal as is; editing in the app is not implemented yet. (See [2.5](#25-menu-import-pipeline).) |
| Menu imports are processed asynchronously, and the app checks the result by polling. | AI processing takes much longer than a normal HTTP request, so it cannot finish inside the upload request. Progress updates are one-way and infrequent, so polling was chosen over SSE or WebSocket. (See [2.5](#25-menu-import-pipeline).) |
| Background processing runs inside the API process, without a separate queue or worker. | At demo scale this avoids running queue infrastructure. The cost is a single Uvicorn worker, and an import being processed when the server restarts stays in `processing`. |
| Menu extraction uses a vision LLM (Gemini Flash-Lite, thinking level medium). | OCR + LLM parsing was the other candidate. The vision LLM was tested first and reached 0.996 item accuracy on the Iteration 1 evaluation set, above the adoption threshold of 0.85. With minimal thinking it reached only 0.674. (See [2.6](#26-ai-components).) |
| Review submission and publishing run in one `SERIALIZABLE` transaction. | A review is applied completely or not at all, concurrent requests cannot publish a mixed menu, and a review based on outdated data is rejected with `REVIEW_OUTDATED`. (See [2.7](#27-implementation-level-decisions).) |
| The backend reaches Gemini and photo storage only through two small interfaces of its own, `MenuExtractor` and `ImageStorage`. A setting picks the implementation. | The upload and processing code never depends on a specific provider, so a provider can be swapped by adding an implementation. This let the team build the whole menu import flow with a mock extractor before Gemini was connected, move photos from local disk to S3 at deployment by changing a setting, and run tests with fakes that never call the real APIs. (See [2.2](#22-backend-design).) |

---

## 2. Design Details

### 2.1 Android App Design

TBD (The app currently has only screen and navigation skeletons. This section will describe the app's layered structure (UI screens, state holders, data/network layer), the navigation graph for the customer and operator flows, and a frontend class diagram once the architecture is agreed on and implemented.)

### 2.2 Backend Design

The backend is a Python 3.12 **FastAPI** service backed by PostgreSQL through SQLAlchemy 2. It runs as two kinds of processes that share the same code base and database:

- **API server** (Uvicorn): handles HTTP requests from the Android app, validates input, reads and writes the database, and enqueues AI jobs.
- **AI worker** (planned): takes extraction jobs from a queue, calls external AI services, and stores the results. Slow and failure-prone AI calls are kept out of the HTTP request path (see [2.5 Menu Import Pipeline](#25-menu-import-pipeline)).

> **Iteration 1:** There is no separate worker yet. Menu imports are processed by a FastAPI background task inside the API server process.

#### Layered Structure

```mermaid
flowchart TB
    subgraph API["API layer — app/api"]
        R["Routers<br/>(FastAPI APIRouter)"]
        S["Request/response schemas<br/>(Pydantic)"]
        D["Dependencies<br/>(auth, DB session)"]
    end
    subgraph SVC["Service layer — planned"]
        BS["Bar / Catalog / Search services"]
        MI["Menu import & review services"]
        ER["Entity resolution + normalization"]
    end
    subgraph DATA["Data layer — app/db, app/models"]
        M["SQLAlchemy ORM models"]
        SE["Engine / session"]
    end
    subgraph ADP["Adapters — planned"]
        OS["Object storage client"]
        Q["Job queue client"]
        AIC["AI clients<br/>(extraction, embedding, LLM)"]
    end
    W["AI worker — planned"]

    R --> S
    R --> D
    R --> BS
    R --> MI
    MI --> ER
    BS --> M
    MI --> M
    ER --> M
    M --> SE --> PG[("PostgreSQL")]
    MI --> OS
    MI --> Q
    Q --> W
    W --> AIC
    W --> ER
    W --> M
```

| Layer | Responsibility | Rule |
|---|---|---|
| API | HTTP routing, request/response validation, authentication and authorization | Contains no business rules; converts between camelCase JSON and internal objects. |
| Service | Business logic: menu import, review and apply, entity resolution, search | Owns transaction boundaries. Does not depend on FastAPI types, so the worker can reuse it. |
| Data | ORM models and database sessions | Mirrors the logical schema in [2.3 Data Model](#23-data-model); schema changes go through Alembic. |
| Adapters | Object storage, job queue, and external AI APIs | Hidden behind small interfaces so providers can be replaced and mocked in tests. |

#### Package Layout

Implemented modules are as of the current skeleton; planned modules are tentative and may be renamed.

```text
backend/
├── alembic/                  # Migrations (implemented: users table)
└── app/
    ├── main.py               # FastAPI app; mounts api_router
    ├── api/
    │   ├── router.py         # Collects all route modules
    │   └── routes/
    │       ├── health.py     # GET /health
    │       ├── auth.py       # POST /api/auth/temp-login (local development only)
    │       ├── users.py      # GET /api/me
    │       ├── bars.py           (planned) bar management and public bar menu
    │       ├── menu_imports.py   (planned) upload, status, review-and-apply
    │       ├── catalog.py        (planned) brand/product search for reviewers
    │       └── search.py         (planned) customer product search
    ├── core/
    │   ├── config.py         # Database URL from environment variables
    │   ├── security.py       # get_current_user, require_operator
    │   └── tokens.py         # JWT issuer, audience, algorithm, lifetime
    ├── db/
    │   ├── base.py           # SQLAlchemy DeclarativeBase
    │   └── session.py        # Lazily created engine
    ├── models/
    │   └── user.py           # User, UserType
    ├── services/                 (planned) business logic per domain
    ├── matching/                 (planned) normalization and entity resolution
    ├── adapters/                 (planned) storage, queue, AI clients
    └── worker/                   (planned) AI job consumer
```

#### Class Diagram

The diagram shows the implemented classes and the main planned components. Planned classes are marked `<<planned>>`; their names and methods are a roadmap for task division, not a fixed interface.

```mermaid
classDiagram
    class User {
        <<implemented>>
        +UUID id
        +str auth_subject
        +str email
        +str display_name
        +UserType user_type
        +datetime created_at
        +datetime updated_at
    }
    class UserType {
        <<enumeration>>
        CUSTOMER
        OPERATOR
    }
    class Security {
        <<implemented module>>
        +get_current_user(credentials) dict
        +require_operator(claims) dict
    }
    class MenuImportService {
        <<planned>>
        +create_import(bar_id, mode, images, idempotency_key)
        +get_status_or_review(import_id)
        +review_and_apply(import_id, decisions)
    }
    class ExtractionWorker {
        <<planned>>
        +handle(extraction_run_id)
    }
    class MenuExtractor {
        <<interface>>
        +extract(image) ExtractionResult
    }
    class OcrLlmExtractor {
        <<planned>>
    }
    class VisionLlmExtractor {
        <<planned>>
    }
    class EntityResolver {
        <<planned>>
        +resolve(extracted_item) list~Candidate~
    }
    class Normalizer {
        <<planned>>
        +normalize(text) str
    }
    class CandidateReranker {
        <<interface>>
        +rerank(item, candidates) RerankResult
    }
    class DiffBuilder {
        <<planned>>
        +build(import, current_board) list~MenuChange~
    }
    class SearchService {
        <<planned>>
        +search_bars(query, location, limit)
    }
    class ObjectStorage {
        <<interface>>
        +put(key, bytes)
        +delete(key)
        +signed_url(key)
    }
    class JobQueue {
        <<interface>>
        +enqueue(extraction_run_id)
    }

    User --> UserType
    MenuImportService --> ObjectStorage
    MenuImportService --> JobQueue
    MenuImportService --> DiffBuilder
    MenuImportService --> EntityResolver : re-validates on apply
    ExtractionWorker --> MenuExtractor
    ExtractionWorker --> EntityResolver
    ExtractionWorker --> DiffBuilder
    MenuExtractor <|.. OcrLlmExtractor
    MenuExtractor <|.. VisionLlmExtractor
    EntityResolver --> Normalizer
    EntityResolver --> CandidateReranker
    SearchService --> Normalizer
```

TBD (Replace the planned classes with the implemented ones as the service, adapter, and worker modules are built.)

#### Request Handling

- **Authentication and authorization** are FastAPI dependencies. `get_current_user` verifies the Bearer JWT (signature, issuer, audience, expiry, required claims) and returns its claims; `require_operator` additionally rejects non-operators with `403`. Public endpoints (customer search, public bar menu) use neither. The current verifier accepts only the local development token; it will be replaced by Supabase JWT verification without changing route code (see [2.7](#27-implementation-level-decisions)).
- **Database access** will use a per-request session dependency. The engine is created lazily, so the server and `GET /health` start without a database connection.
- **Configuration** is read from environment variables (`POSTGRES_*`, `TEMP_AUTH_*`); secrets are never committed. Local values live in an ignored `backend/.env`.

TBD (The per-request database session dependency, the common error response format once the API specification is finalized, and token verification after the authentication provider is connected.)

### 2.3 Data Model

BottleMap stores all service data in a single **PostgreSQL** database (PostgreSQL 18 in local development; the RDS version for deployment is TBD). The logical schema is maintained as a DBML file, which is the source of truth; database changes are applied through Alembic migrations derived from it. Alembic migrations currently create the users, bar and catalog, menu board, and menu import tables.

General conventions:

- Primary keys are `uuid`. In the current implementation, IDs are generated by the application (`uuid4`).
- Timestamps are `timestamptz` and stored in UTC.
- Enumerated values use native PostgreSQL `ENUM` types, as in the existing `users` migration.
- Prices are stored as integer KRW (`price_krw`), and pour sizes as integer milliliters (`pour_ml`).
- Rows that carry history (bars, products, imports, images, AI results) are deactivated or retained rather than physically deleted.

The schema is divided into four table groups:

| Group | Tables | Purpose |
|---|---|---|
| Accounts and Bars | `users`, `bars` | Who uses the service and which bars are registered |
| Product Catalog | `brands`, `brand_aliases`, `products`, `product_aliases` | Canonical whisky products shared by all bars, and their Korean/English spellings |
| Published Menus | `bar_menu_items`, `menu_boards`, `menu_board_entries`, `menu_entry_options` | The menu each bar currently shows to customers |
| AI Menu Import | `menu_imports`, `menu_images`, `extraction_runs`, `extracted_items`, `extracted_options`, `resolution_candidates`, `menu_import_changes` | A menu-photo upload, its AI extraction and matching results, and the operator's review |

TBD (Evaluation data tables used to measure AI quality will be added after they are reviewed.)

#### ER Diagram

**Overview.** The diagram below shows how the four groups depend on each other. Each arrow is labeled with the foreign key that crosses the group boundary.

```mermaid
flowchart LR
    AB["Accounts and Bars<br/>users, bars"]
    PC["Product Catalog<br/>brands, products, aliases"]
    PM["Published Menus<br/>bar_menu_items, menu_boards,<br/>entries, options"]
    AI["AI Menu Import<br/>menu_imports, images, runs,<br/>extracted items/options,<br/>candidates, changes"]

    PM -->|"bar_menu_items.bar_id<br/>menu_boards.bar_id"| AB
    PM -->|"bar_menu_items.product_id"| PC
    AI -->|"menu_imports.bar_id"| AB
    AI -->|"selected_product_id<br/>resolution_candidates.product_id"| PC
    PC -->|"products.created_from_extracted_item_id"| AI
    PM -->|"menu_boards.last_import_id<br/>source_extracted_option_id"| AI
    AI -->|"menu_import_changes.bar_menu_item_id"| PM
```

In the group diagrams below, a table from another group is drawn with its `id` only.

**Accounts and Bars**

```mermaid
erDiagram
    users {
        uuid id PK
        varchar auth_subject UK "auth provider subject"
        varchar email UK
        varchar display_name
        user_type user_type "customer | operator"
        timestamptz created_at
        timestamptz updated_at
    }
    bars {
        uuid id PK
        varchar name
        varchar address
        decimal latitude
        decimal longitude
        varchar phone
        bar_status status "active | inactive"
        timestamptz created_at
        timestamptz updated_at
    }
```

`users` and `bars` are not linked in the MVP. Bars are registered by operators, and bar-owner accounts are planned after the MVP.

**Product Catalog**

```mermaid
erDiagram
    brands ||--o{ brand_aliases : "has"
    brands ||--o{ products : "has"
    products ||--o{ product_aliases : "has"
    extracted_items |o--o{ products : "created from"

    brands {
        uuid id PK
        varchar canonical_name UK
        timestamptz created_at
        timestamptz updated_at
    }
    brand_aliases {
        uuid id PK
        uuid brand_id FK
        varchar alias_text
        varchar normalized_alias
        varchar language_code
        timestamptz created_at
    }
    products {
        uuid id PK
        varchar category "default whisky"
        varchar display_name
        uuid brand_id FK
        smallint age_years "null if no age statement"
        varchar edition_name
        decimal abv
        boolean is_active
        uuid created_from_extracted_item_id FK
        timestamptz created_at
        timestamptz updated_at
    }
    product_aliases {
        uuid id PK
        uuid product_id FK
        varchar alias_text
        varchar normalized_alias
        varchar language_code
        boolean is_searchable
        timestamptz created_at
    }
    extracted_items {
        uuid id PK
    }
```

**Published Menus**

```mermaid
erDiagram
    bars ||--o{ bar_menu_items : "has served"
    products ||--o{ bar_menu_items : "served as"
    bars ||--o| menu_boards : "shows"
    menu_boards ||--o{ menu_board_entries : "contains"
    bar_menu_items ||--o{ menu_board_entries : "listed as"
    menu_board_entries ||--|{ menu_entry_options : "sold as"
    menu_imports |o--o{ menu_boards : "last applied"
    extracted_options |o--o{ menu_entry_options : "source of"

    bar_menu_items {
        uuid id PK
        uuid bar_id FK
        uuid product_id FK
        timestamptz created_at
    }
    menu_boards {
        uuid id PK
        uuid bar_id FK "unique"
        uuid last_import_id FK
        timestamptz published_at "menu update date"
    }
    menu_board_entries {
        uuid id PK
        uuid menu_board_id FK
        uuid bar_menu_item_id FK
        varchar display_name "name as written on the menu"
        int sort_order
        timestamptz created_at
    }
    menu_entry_options {
        uuid id PK
        uuid menu_board_entry_id FK
        uuid source_extracted_option_id FK
        varchar option_label
        smallint pour_ml
        int price_krw
        smallint sort_order
        timestamptz created_at
    }
    bars {
        uuid id PK
    }
    products {
        uuid id PK
    }
    menu_imports {
        uuid id PK
    }
    extracted_options {
        uuid id PK
    }
```

**AI Menu Import**

```mermaid
erDiagram
    bars ||--o{ menu_imports : "has"
    menu_imports ||--|{ menu_images : "contains"
    menu_images ||--|| extraction_runs : "processed by"
    extraction_runs ||--o{ extracted_items : "produces"
    extracted_items ||--o{ extracted_options : "has"
    extracted_items ||--o{ resolution_candidates : "has"
    products ||--o{ resolution_candidates : "proposed as"
    products |o--o{ extracted_items : "selected for"
    menu_imports ||--o{ menu_import_changes : "has"
    extracted_items |o--o{ menu_import_changes : "adds/updates"
    bar_menu_items |o--o{ menu_import_changes : "updates/removes"

    menu_imports {
        uuid id PK
        varchar idempotency_key UK
        varchar request_fingerprint "SHA-256 of request"
        uuid bar_id FK
        import_mode mode "full_replace | partial_update"
        import_status status
        int review_version
        text owner_note
        timestamptz review_confirmed_at
        timestamptz created_at
        timestamptz completed_at
    }
    menu_images {
        uuid id PK
        uuid menu_import_id FK
        varchar storage_key "object-storage key"
        varchar original_filename
        smallint image_order
        timestamptz uploaded_at
    }
    extraction_runs {
        uuid id PK
        uuid menu_image_id FK "unique"
        extraction_approach approach "ocr_llm | vision_llm"
        varchar provider
        varchar model_name
        varchar pipeline_version
        pipeline_status status
        json raw_output
        timestamptz started_at
        timestamptz completed_at
        timestamptz created_at
    }
    extracted_items {
        uuid id PK
        uuid extraction_run_id FK
        smallint item_order
        text raw_text
        extracted_line_type extracted_line_type "AI's first classification"
        extracted_line_type corrected_line_type "reviewer's change"
        varchar extracted_product_name
        varchar extracted_brand_name
        smallint extracted_age_years
        varchar extracted_edition_name
        decimal extracted_abv
        decimal extraction_confidence
        resolution_status initial_resolution_status
        uuid selected_product_id FK
        match_method selected_match_method
        decimal match_confidence
        review_status review_status
        varchar corrected_product_name
        timestamptz reviewed_at
    }
    extracted_options {
        uuid id PK
        uuid extracted_item_id FK
        smallint option_order
        varchar extracted_option_label
        int extracted_price_krw
        smallint extracted_pour_ml
        varchar corrected_option_label
        int corrected_price_krw
        smallint corrected_pour_ml
    }
    resolution_candidates {
        uuid id PK
        uuid extracted_item_id FK
        uuid product_id FK
        smallint candidate_rank
        decimal score
        match_method method
        json evidence
        timestamptz created_at
    }
    menu_import_changes {
        uuid id PK
        uuid menu_import_id FK
        menu_change_type change_type "add | update | remove"
        uuid bar_menu_item_id FK
        uuid extracted_item_id FK
        menu_change_decision decision "pending | apply | ignore"
        timestamptz reviewed_at
    }
    bars {
        uuid id PK
    }
    products {
        uuid id PK
    }
    bar_menu_items {
        uuid id PK
    }
```

#### Table Groups & Key Tables

**Accounts and Bars**

| Table | Role | Key design points |
|---|---|---|
| `users` | A logged-in account | Authentication is delegated to an external provider; `auth_subject` stores the provider's user ID, and no password is stored. `user_type` is `customer` or `operator`. Customers can search anonymously, so anonymous users have no row. |
| `bars` | A registered bar | `latitude`/`longitude` are used to compute distance in customer search. Bars are never physically deleted; `status = inactive` hides them while keeping their import history. |

**Product Catalog**

| Table | Role | Key design points |
|---|---|---|
| `brands` | A brand shared by many products (e.g. Deanston) | `canonical_name` is unique and is also stored as an alias. |
| `brand_aliases` | Spellings of a brand (`Deanston`, `딘스톤`) | Used to narrow matching candidates to one brand, and to resolve brand-only search queries. |
| `products` | One canonical bottle shared by all bars (e.g. Deanston 12) | Identity is brand + `age_years` + `edition_name`, not `display_name`. Products with different ages or editions are never merged. `created_from_extracted_item_id` records the menu line that triggered a product created during review. |
| `product_aliases` | Full-name spellings of a product (`딘스톤 12년`, `Deanston 12YO`) | The main lookup table for both entity resolution and customer search. `normalized_alias` is generated by the backend's normalization function, never by the client or AI. It is intentionally **not** globally unique, so an ambiguous spelling produces several candidates instead of an automatic merge. `is_searchable = false` keeps internal spellings out of customer search. |

**Published Menus**

| Table | Role | Key design points |
|---|---|---|
| `bar_menu_items` | "Bar X has served product Y" | Unique per `(bar_id, product_id)`. A row is kept even after the product disappears from the menu, and it is reused when the product returns. |
| `menu_boards` | The bar's current menu | At most one per bar. `published_at` is the menu update date shown to customers. Previous boards are not kept as versions. |
| `menu_board_entries` | One drink on the current menu | Being linked to the current board is the only visibility rule: an item is visible only while an entry exists. `display_name` keeps the name as written on the bar's menu. |
| `menu_entry_options` | One pour size and price of a drink | A drink can have several options (15 ml / ₩8,000, 30 ml / ₩15,000). `pour_ml` is nullable for menus that omit sizes. `source_extracted_option_id` traces the option back to the AI extraction it came from. |

**AI Menu Import**

| Table | Role | Key design points |
|---|---|---|
| `menu_imports` | One upload submitted by an operator | Holds the mode (`full_replace` or `partial_update`), the processing `status`, and `review_version` for optimistic locking. `idempotency_key` and `request_fingerprint` prevent duplicate imports when a mobile request is retried. |
| `menu_images` | One photo in an upload | Stores an object-storage key, not image bytes. Original images are retained for evaluation and reprocessing. |
| `extraction_runs` | The AI extraction of one image | Exactly one run per image; a failed attempt is retried on the same row. `raw_output` keeps the full model response. |
| `extracted_items` | One block recognized on the menu | Stores products **and** non-product blocks (section headers, descriptions, unknown). `extracted_line_type` and `initial_resolution_status` preserve the system's first decision and are never overwritten; the reviewer's decision is stored separately (`corrected_line_type`, `selected_product_id`, `review_status`). |
| `extracted_options` | One price/size option of an extracted item | Extracted values and the reviewer's corrections are stored side by side. |
| `resolution_candidates` | A candidate product for an extracted item | At most one row per product per item. Signals from alias, attribute, string, embedding, and LLM matching are merged into `evidence`; `method` records which one decided the rank. |
| `menu_import_changes` | One proposed add/update/remove against the current menu | Only the latest draft is kept. Regenerating the draft replaces all rows and increments `menu_imports.review_version`. |

**Enum types**

| Enum | Values |
|---|---|
| `user_type` | `customer`, `operator` |
| `bar_status` | `active`, `inactive` |
| `import_status` | `uploaded`, `processing`, `ready_for_review`, `applied`, `failed` |
| `import_mode` | `full_replace`, `partial_update` |
| `pipeline_status` | `queued`, `running`, `succeeded`, `failed` |
| `extraction_approach` | `ocr_llm`, `vision_llm` |
| `extracted_line_type` | `product`, `section_header`, `description`, `unknown` |
| `resolution_status` | `exact_match`, `ambiguous`, `unmatched` |
| `review_status` | `pending`, `confirmed`, `corrected`, `rejected` |
| `match_method` | `alias`, `embedding`, `llm`, `manual` |
| `menu_change_type` | `add`, `update`, `remove` |
| `menu_change_decision` | `pending`, `apply`, `ignore` |

#### Relationships & Constraints

**Key relationships**

| Parent | Child | Cardinality | Meaning |
|---|---|---|---|
| `brands` | `products` | 1 : N | A brand has products of different ages and editions. |
| `products` | `product_aliases` | 1 : N | A product has many full-name spellings. |
| `bars` + `products` | `bar_menu_items` | N : M | Many bars serve the same product; a bar serves many products. |
| `bars` | `menu_boards` | 1 : 0..1 | A bar has no current menu or exactly one. |
| `menu_boards` | `menu_board_entries` | 1 : N | The current menu lists many drinks. |
| `menu_board_entries` | `menu_entry_options` | 1 : 1..N | Each visible drink has at least one price option. |
| `bars` | `menu_imports` | 1 : N | Uploads accumulate per bar. |
| `menu_imports` | `menu_images` | 1 : N | One upload may contain several photos. |
| `menu_images` | `extraction_runs` | 1 : 1 | One extraction run per photo. |
| `extraction_runs` | `extracted_items` | 1 : N | One photo yields many recognized blocks. |
| `extracted_items` | `extracted_options` | 1 : N | A product line may list several pour sizes. |
| `extracted_items` | `resolution_candidates` | 1 : N | A product line may have several candidate products. |
| `extracted_options` | `menu_entry_options` | 1 : N | A published option traces back to the extracted option it came from. |

**Unique constraints**

| Table | Unique key | Purpose |
|---|---|---|
| `users` | `auth_subject`, `email` | One BottleMap user per auth-provider account |
| `brands` | `canonical_name` | No duplicate brands |
| `brand_aliases` | `(brand_id, normalized_alias)` | No duplicate spelling within a brand |
| `product_aliases` | `(product_id, normalized_alias)` | No duplicate spelling within a product (not globally unique by design) |
| `bar_menu_items` | `(bar_id, product_id)` | One persistent item per bar and product |
| `menu_boards` | `bar_id` | At most one current menu per bar |
| `menu_board_entries` | `(menu_board_id, bar_menu_item_id)`, `(menu_board_id, sort_order)` | No duplicate drink or position on a menu |
| `menu_entry_options` | `(menu_board_entry_id, sort_order)` | Stable option order |
| `menu_imports` | `idempotency_key` | Retried uploads return the same import |
| `menu_images` | `(menu_import_id, image_order)` | Stable page order |
| `extraction_runs` | `menu_image_id` | One run per image |
| `extracted_items` | `(extraction_run_id, item_order)` | Stable item order |
| `extracted_options` | `(extracted_item_id, option_order)` | Stable option order |
| `resolution_candidates` | `(extracted_item_id, product_id)`, `(extracted_item_id, candidate_rank)` | Each product appears once per item, with a unique rank |

**Rules enforced in the database (planned DDL)**

- **One unfinished import per bar:** a partial unique index on `menu_imports(bar_id)` where `status IN ('uploaded', 'processing', 'ready_for_review')`. The backend also locks the bar row when creating an import.
- **Value ranges (`CHECK`):** `latitude` between -90 and 90, `longitude` between -180 and 180; `price_krw > 0`; `pour_ml` and `age_years` are positive when not null; confidence and score values are between 0 and 1.
- **No redundant correction:** `corrected_line_type` is null or different from `extracted_line_type`.
- **Time ordering:** `completed_at` is not earlier than `created_at`.
- **Delete policy:** foreign keys to core history tables use `RESTRICT` or soft deletion so history is not lost.

**Rules enforced by the backend**

- Every visible `menu_board_entries` row has at least one `menu_entry_options` row.
- A `bar_menu_item` on a board belongs to the same bar as the board.
- `normalized_alias` is always produced by the single backend normalization function. When the rule changes, all alias rows are regenerated in one migration before the new backend is activated.
- `initial_resolution_status` is set only for items first classified as `product`, and is never changed by review.
- Applying a review (catalog creation, extracted-result confirmation, diff recalculation, and menu update) runs in one `SERIALIZABLE` transaction, so customers never see a half-updated menu. Details are in [2.7 Implementation-Level Decisions](#27-implementation-level-decisions).

TBD (Update with the actual indexes and constraints once the DDL is written as Alembic migrations.)

#### Data Flow Example

This example follows one menu line, **딘스톤 12년 15ml 8.0 / 30ml 15.0**, from upload to customer search. The bar *Gwanak Whisky Bar* does not serve Deanston 12 yet, and the catalog already contains the product.

```mermaid
flowchart LR
    A["1. Catalog<br/>(existing)"] --> B["2. Upload"] --> C["3. Extraction"] --> D["4. Matching"] --> E["5. Draft diff"] --> F["6. Review & apply"] --> G["7. Customer search"]
```

**1. Catalog (existing data)**

| Table | Row |
|---|---|
| `brands` | `Deanston` |
| `brand_aliases` | `Deanston` → `deanston`, `딘스톤` → `딘스톤` |
| `products` | `Deanston 12` (brand = Deanston, `age_years` = 12, `edition_name` = null) |
| `product_aliases` | `Deanston 12` → `deanston12`, `Deanston 12YO` → `deanston12`, `딘스톤 12년` → `딘스톤12` |

**2. Upload** — The operator uploads one photo in `full_replace` mode.

| Table | Row |
|---|---|
| `menu_imports` | `import-001`: `mode = full_replace`, `status = uploaded` → `processing` once queued |
| `menu_images` | `image-001`: `storage_key = menus/bar-001/import-001/page-1.jpg`, `image_order = 1` |
| `extraction_runs` | `run-001`: `status = queued` → `running` → `succeeded`, `raw_output` = full AI response |

**3. Extraction** — The AI returns every block on the page, including headers.

| Table | Row |
|---|---|
| `extracted_items` | `item-006`: `raw_text = 싱글 몰트`, `extracted_line_type = section_header` (no matching) |
| `extracted_items` | `item-007`: `raw_text = 딘스톤 12년 15ml 8.0 / 30ml 15.0`, `extracted_line_type = product`, `extracted_product_name = 딘스톤 12년`, `extracted_brand_name = 딘스톤`, `extracted_age_years = 12`, `review_status = pending` |
| `extracted_options` | `option-001`: 15 ml, ₩8,000 · `option-002`: 30 ml, ₩15,000 (both under `item-007`) |

**4. Matching** — `딘스톤 12년` is normalized to `딘스톤12`, which exactly matches one alias of Deanston 12 with no attribute conflict.

| Table | Row |
|---|---|
| `resolution_candidates` | `item-007` → Deanston 12: `candidate_rank = 1`, `score = 1.0`, `method = alias`, `evidence = {aliasExact: true}` |
| `extracted_items` | `item-007`: `initial_resolution_status = exact_match` |

**5. Draft diff** — The current menu has no Deanston 12, so the draft adds it. Nothing customer-visible changes yet.

| Table | Row |
|---|---|
| `menu_import_changes` | `change-001`: `change_type = add`, `extracted_item_id = item-007`, `decision = pending` |
| `menu_imports` | `review_version = 1`, `status = ready_for_review` |

**6. Review & apply** — The operator accepts the proposal and submits the review. Everything below is written in one transaction.

| Table | Row |
|---|---|
| `extracted_items` | `item-007`: `selected_product_id` = Deanston 12, `selected_match_method = alias`, `match_confidence = 1.0`, `review_status = confirmed` |
| `extracted_items` | `item-006`: `review_status = confirmed` (header kept as a non-product) |
| `menu_import_changes` | `change-001`: `decision = apply` |
| `bar_menu_items` | New row: Gwanak Whisky Bar + Deanston 12 |
| `menu_board_entries` | New row on the bar's current board: `display_name = 딘스톤 12년` |
| `menu_entry_options` | 15 ml / ₩8,000 (`source_extracted_option_id = option-001`), 30 ml / ₩15,000 (`option-002`) |
| `menu_boards` | `published_at` = now, `last_import_id = import-001` |
| `menu_imports` | `status = applied`, `review_confirmed_at` and `completed_at` set |

**7. Customer search** — A customer searches `Deanston 12YO`.

1. The query is normalized to `deanston12` and matches the alias of Deanston 12 in `product_aliases`.
2. `bar_menu_items` gives every bar that has served Deanston 12.
3. Only items linked to an active bar's current `menu_board_entries` are kept.
4. The result shows Gwanak Whisky Bar with both options from `menu_entry_options`, the distance computed from `bars.latitude`/`longitude`, and `menu_boards.published_at` as the menu update date.

### 2.4 API Specification

#### Endpoint Summary & Common Rules

Full request and response schemas are in the Swagger UI at `https://bottlemap.o-r.kr/docs`.

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/health` | Server status and the deployed commit hash | Public |
| POST | `/api/auth/temp-login` | Temporary login for the Iteration 1 demo | Public |
| GET | `/api/me` | Current user | Signed in |
| GET | `/api/search/bars` | Find bars that serve a whisky | Public |
| GET | `/api/bars/{barId}/menu` | Published menu of a bar | Public (inactive bars: operator only) |
| GET | `/api/catalog/brands`, `/api/catalog/products` | Catalog lookup | Operator |
| GET | `/api/bars` | Bars an operator manages | Operator |
| GET | `/api/bars/{barId}/menu-imports` | Import history of a bar; resume an unfinished import | Operator |
| POST | `/api/bars/{barId}/menu-imports` | Upload menu photos | Operator |
| GET | `/api/menu-imports/{menuImportId}` | Poll processing status; returns review data when ready | Operator |
| POST | `/api/menu-imports/{menuImportId}/review-and-apply` | Submit the review and publish | Operator |

TBD (Common rules: base path, authentication, JSON conventions, IDs, timestamps, and permissions.)

#### Key Request & Response Examples

TBD (Request and response examples for the main endpoints: menu upload, import status and review payload, review-and-apply, and customer product search.)

#### Error Responses

TBD (The common error response format and the main error codes with their HTTP status and expected client handling.)

### 2.5 Menu Import Pipeline

A menu import turns an operator's menu photos into a reviewed, published menu. AI processing takes much longer than a normal HTTP request, so the pipeline is **asynchronous**: the upload request returns as soon as the work is scheduled, an AI worker processes the images in the background, and the app polls for the result.

Nothing an AI produces reaches customers directly. The pipeline stops at `ready_for_review`, and only the operator's single final submission changes the catalog and the published menu.

#### End-to-End Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator (Android)
    participant API as API server
    participant OS as Object storage
    participant DB as PostgreSQL
    participant Q as Job queue
    participant W as AI worker
    participant AI as External AI

    Op->>API: POST /api/bars/{barId}/menu-imports<br/>(photos, mode, Idempotency-Key)
    API->>API: Validate request, check idempotency<br/>and active import
    API->>OS: Upload original images
    API->>DB: Create menu_imports, menu_images,<br/>extraction_runs (one transaction)
    API->>Q: Enqueue each extractionRunId (after commit)
    API-->>Op: 202 Accepted + menuImportId

    loop For each image
        Q->>W: extractionRunId
        W->>OS: Read image
        W->>AI: Extract menu items
        AI-->>W: Structured items + options
        W->>DB: Save raw_output, extracted_items, extracted_options
    end
    W->>W: Entity resolution (see 2.6)
    W->>DB: Save resolution_candidates and draft menu_import_changes<br/>status = ready_for_review

    loop Every 2–3 s until a final state
        Op->>API: GET /api/menu-imports/{id}
        API-->>Op: Status, or the full review payload
    end

    Op->>API: POST /api/menu-imports/{id}/review-and-apply
    API->>DB: SERIALIZABLE transaction:<br/>re-validate, create catalog rows,<br/>recompute diff, update menu
    API-->>Op: Applied result
```

> **Iteration 1:** There is no job queue yet. After the upload response, a FastAPI background task in the API server performs the steps shown for the queue and the worker.

#### State Machines

**Menu import (`menu_imports.status`)**

```mermaid
stateDiagram-v2
    [*] --> uploaded: images stored, rows created
    uploaded --> processing: all jobs enqueued
    uploaded --> uploaded: enqueue failed (retried later)
    processing --> ready_for_review: all images extracted,<br/>candidates and draft diff created
    processing --> failed: extraction failed after retries
    ready_for_review --> ready_for_review: draft regenerated<br/>(review_version + 1)
    ready_for_review --> applied: review submitted and applied
    applied --> [*]
    failed --> [*]
```

There is no intermediate `approved` state: confirming the review and applying it to the menu happen in the same transaction, so the import moves directly from `ready_for_review` to `applied`. A `failed` import is not resumed; the operator starts a new upload.

**Extraction run (`extraction_runs.status`)**

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running: worker picks up job
    running --> succeeded: response validated and stored
    running --> failed: AI error or invalid response
    failed --> queued: retry on the same row
    succeeded --> [*]
```

Each image has exactly one run. A retry reuses the same row instead of creating a new one, so per-image results stay easy to trace.

#### Stage Details

**1. Upload request.** The app sends all photos and the import options in one `multipart/form-data` request. Before storing anything, the API checks:

- the caller is an operator, and the bar exists and is active;
- `mode` is `full_replace` or `partial_update`;
- file count, size, and type are within limits (proposed: JPEG/PNG/HEIC, up to 5 images, 10 MB each, 30 MB total), and the declared MIME type matches the actual file;
- the `Idempotency-Key` was not already used (a retry of the same request returns the existing import; reuse with different content is rejected with `409`);
- the bar has no other unfinished import (`uploaded`, `processing`, or `ready_for_review`).

**2. Storage and records.** The API generates the import ID first, uploads the images to object storage under `menus/{barId}/{menuImportId}/page-{n}.{ext}`, and then creates the import, image, and run rows in one database transaction. Because object storage and the database cannot share a transaction, already-uploaded images are deleted if a later upload or the database transaction fails.

**3. Enqueue.** Jobs are enqueued only **after** the transaction commits, so a worker never receives a run ID that is not yet visible in the database. If enqueueing fails, the rows and images are kept with `status = uploaded` and can be re-enqueued later.

**4. Extraction (worker).** For each run, the worker loads the image, calls the extraction model, validates the response format, stores the full response in `raw_output`, and saves one `extracted_items` row per recognized block with its `extracted_options`. Non-product blocks (section headers, descriptions) are stored too. See [2.6 AI Components](#26-ai-components).

**5. Matching and draft diff.** When every image has been extracted, the backend runs entity resolution on product items, takes each item's top candidate as a provisional product, and compares the result with the bar's current menu:

| Change | Meaning | `full_replace` | `partial_update` |
|---|---|---|---|
| `add` | Product is in the new result but not on the current menu | Yes | Yes |
| `update` | Product is on both, but options (price, size) differ | Yes | Yes |
| `remove` | Product is on the current menu but missing from the new result | Yes | No — products absent from the photos are kept |

Products whose options are unchanged produce no change row. The import then moves to `ready_for_review`. This diff is only a proposal; the published menu is not touched.

**6. Polling.** The app polls `GET /api/menu-imports/{id}` every 2–3 seconds. While processing, the response contains progress (total, completed, and failed images); at `ready_for_review` it contains the full review payload — all extracted items and options, candidate products with evidence, proposed new products, and the draft changes. Polling was chosen over SSE or WebSocket because updates are one-way and infrequent.

**7. Review and apply.** The operator reviews everything on one screen and submits all decisions in one request together with the `reviewVersion` they saw. The backend does **not** call AI again; it re-validates the decisions, creates any new brands, products, and aliases, recalculates the diff from the confirmed results, and applies it — all in one `SERIALIZABLE` transaction. If the recalculated diff differs from what the operator saw, nothing is applied and the latest review data is returned (`REVIEW_OUTDATED`). Concurrency details are in [2.7 Implementation-Level Decisions](#27-implementation-level-decisions).

#### Open Decisions

| Item | Status |
|---|---|
| Object storage service | TBD |
| Job queue implementation | TBD |
| Retry count and backoff for failed runs | TBD |
| Condition for marking an import `failed` (e.g. any image failing vs. all images failing) | TBD |
| Extraction approach (OCR + LLM or vision LLM) | Vision LLM, adopted in Iteration 1 (see [2.6](#26-ai-components)) |

### 2.6 AI Components

BottleMap uses AI in exactly two places, and both only **propose** data for a human to confirm:

1. **Menu extraction** — reading product names, prices, and pour sizes from a menu photo.
2. **Candidate reranking** — ordering existing catalog products when rules alone cannot decide which bottle a menu line refers to.

AI components never read or write the database directly. The backend sends them only the input they need, validates every response, and stores the results. Everything deterministic — normalization, exact alias lookup, attribute conflict checks, the menu diff, and the final apply — is implemented as ordinary backend code.

```mermaid
flowchart LR
    IMG["Menu photo"] --> EXT["Menu extraction<br/>(AI)"]
    EXT --> VAL["Format validation<br/>(rules)"]
    VAL --> NORM["Normalization<br/>(rules)"]
    NORM --> CAND["Candidate generation & scoring<br/>(rules + embeddings)"]
    CAND -->|"2+ candidates"| RR["Reranking<br/>(LLM)"]
    CAND -->|"0–1 candidate"| REV
    RR --> REV["Operator review<br/>(human)"]
    REV --> PUB["Published menu"]
```

> **Iteration 1 status:** Menu extraction, format validation, normalization, and exact alias matching are implemented. A name printed as "Korean / English" is also looked up part by part, and an age or edition conflict keeps a match from being confirmed. Each line ends as `exact_match`, `ambiguous`, or `unmatched`. The brand step, similarity scoring, embeddings, and LLM reranking are planned for Iteration 2 (model TBD).

#### Menu Extraction

Two approaches were candidates. In Iteration 1 the vision LLM was evaluated first on the hand-labeled menu photos and adopted (see [1.5](#15-architectural-decisions--rationale)); OCR + LLM was not evaluated.

| Approach | Pipeline | Candidate services |
|---|---|---|
| **A. OCR + LLM** (`ocr_llm`) | OCR returns words with bounding boxes → the backend groups words into lines by position → an LLM classifies each line and structures it | OCR: Naver Clova OCR or Google Cloud Vision; LLM: TBD |
| **B. Vision LLM** (`vision_llm`) | The image and the same structuring rules are sent directly to a multimodal LLM with a JSON-schema output | Google Gemini (`gemini-3.5-flash-lite`), adopted |

Both approaches must return the same output format, so the rest of the pipeline does not depend on the choice. Every block on the menu is returned — not only products — with a first classification (`product`, `section_header`, `description`, or `unknown`):

```json
{
  "items": [
    {
      "itemOrder": 7,
      "rawText": "딘스톤 12년 15ml 8.0 / 30ml 15.0",
      "lineType": "product",
      "productName": "딘스톤 12년",
      "brandText": "딘스톤",
      "ageYears": 12,
      "editionName": null,
      "abv": null,
      "options": [
        { "optionLabel": null, "pourMl": 15, "priceKrw": 8000 },
        { "optionLabel": null, "pourMl": 30, "priceKrw": 15000 }
      ],
      "confidence": 0.92
    }
  ]
}
```

Rules given to the model:

- Do not invent values that are not visible on the menu; return `null` when unsure.
- Keep each price paired with its pour size.
- Do not treat section titles as products.

The backend validates the JSON schema, the `lineType` value, string lengths, number ranges, and the price–size pairing. This is a **format** check only; whether a block is really a product is confirmed by the operator. The model, provider, and prompt are recorded on each run (`provider`, `model_name`, `pipeline_version`), so results from different versions can be compared.

**Adopted in Iteration 1:** vision LLM — Google Gemini `gemini-3.5-flash-lite` with thinking level medium, prompt v1 (`backend/app/extraction/prompt_v1.md`). The evaluation result is summarized in [1.5](#15-architectural-decisions--rationale).

#### Normalization

Before any lookup, names are converted to a canonical string by one deterministic backend function. The same function is used for extracted names, for stored brand and product aliases, and for customer search queries.

| Rule | Example |
|---|---|
| Unicode NFKC, trim and collapse spaces | `" 딘스톤  12年 "` → `"딘스톤 12年"` |
| Lowercase Latin letters | `Deanston` → `deanston` |
| Unify age expressions | `12년`, `12 Years Old`, `12YO` → `12` |
| Unify dashes, volume units (`㎖`, `ML`, `ml`), and price separators | — |
| Remove punctuation and spaces that do not affect identity | `딘스톤 12년` → `딘스톤12` |

Normalization is **not** translation: `Deanston` and `딘스톤` stay different strings and are linked by being aliases of the same brand.

AI is deliberately not used here. The same input must always produce the same key, or exact lookups between extracted text and stored aliases would break; deterministic rules are also testable, reproducible when debugging a wrong match, free, and fast. When the rules change, all stored `normalized_alias` values are regenerated in one migration before the new backend is activated, so old and new rules never coexist.

#### Entity Resolution

Entity resolution links each extracted product line to an existing canonical product, or reports that none fits. Different spellings of the same bottle must link to one product (`딘스톤 12` = `Deanston 12YO`), while different ages or editions must stay separate (`Glenfiddich 12` ≠ `Glenfiddich 15`). A **false merge** — linking a line to the wrong product — corrupts search results for every bar, so it is treated as worse than a miss: when uncertain, the system leaves the decision to the operator.

```mermaid
flowchart TD
    START(["Extracted item<br/>lineType = product"]) --> N["Normalize product name"]
    N --> EX{"Exact match in<br/>product_aliases?"}
    EX -->|"exactly 1, no attribute conflict"| EM["Single candidate<br/>status = exact_match"]
    EX -->|"0, several, or conflict"| BR{"Brand found in<br/>brand_aliases?"}
    BR -->|"yes"| SB["Candidates = that brand's products"]
    BR -->|"no"| SA["Candidates = all products"]
    SB --> F["Remove candidates with<br/>conflicting age / edition / category"]
    SA --> F
    F --> SC["Score: string, token,<br/>embedding, attribute agreement"]
    SC --> MG["Merge by product_id,<br/>combine evidence"]
    MG --> C2{"2+ candidates?"}
    C2 -->|"yes"| LLM["LLM rerank"]
    C2 -->|"no"| C1{"1 candidate?"}
    LLM --> C1b{"Any valid candidate?"}
    C1 -->|"yes"| AMB["status = ambiguous"]
    C1 -->|"no"| UN["status = unmatched<br/>(propose new product)"]
    C1b -->|"yes"| AMB
    C1b -->|"no"| UN
    EM --> SAVE[("resolution_candidates")]
    AMB --> SAVE
    UN --> SAVE
```

The first outcome is stored in `extracted_items.initial_resolution_status` and is never overwritten, so matching accuracy can be measured against the operator's final choice.

**Attribute conflict rules**

| Attribute | Same value | One side missing | Different values |
|---|---|---|---|
| Age (`age_years`) | Strong positive signal | Undecided | Candidate removed |
| Edition (`edition_name`) | Strong positive signal | Never auto-confirmed | Candidate removed |
| Category | Preferred | — | Deprioritized (MVP: whisky only) |
| ABV | Weak supporting signal | Ignored (often missing on menus) | Not used as an identity key |

**Scoring.** Each remaining candidate gets four scores between 0 and 1:

- **Edit-distance similarity** — tolerates OCR errors and short typos (`버진옥` vs `버진오크`).
- **Token similarity** — tolerates reordered or partly missing words.
- **Multilingual embedding similarity** — compares Korean and English names by meaning (candidate model: bge-m3). It is never a confirmation on its own, because similar-sounding *different* products also score high.
- **Attribute agreement** — brand, age, and edition agreement for candidates that survived the conflict check.

These are combined with weights into one score used only for **ranking**, not as a probability that the match is correct. Example starting weights, to be tuned on evaluation data:

| Signal | Weight |
|---|---|
| Brand match | 0.30 |
| Age match | 0.25 |
| Edition match | 0.25 |
| Full-name similarity | 0.10 |
| Embedding similarity | 0.10 |

If the same product is found through several paths, it is kept as one candidate and every signal is merged into its `evidence`. `method` records what decided its final rank: `alias` for a single exact alias match, `embedding` when scores decided, and `llm` when the LLM reranked.

**LLM reranking.** Except for the single-exact-match case, every item with two or more remaining candidates is sent to an LLM, regardless of the score gap. The backend sends only the extracted attributes and the 2–5 narrowed candidates — never the whole catalog:

```json
{
  "extracted": { "productName": "딘스톤 버진오크", "brand": "딘스톤", "ageYears": null, "editionName": "버진오크", "abv": 46.3 },
  "candidates": [
    { "productId": "product-001", "displayName": "Deanston Virgin Oak", "ageYears": null, "editionName": "Virgin Oak" },
    { "productId": "product-002", "displayName": "Deanston 12", "ageYears": 12, "editionName": null }
  ],
  "rules": [
    "Do not choose a candidate with a conflicting age or edition.",
    "Return null when evidence is insufficient.",
    "Return only a productId included in candidates."
  ]
}
```

```json
{ "selectedProductId": "product-001", "confidence": 0.97, "reasonCode": "brand_edition_abv_match" }
```

The LLM may answer "no match". The backend checks that the returned ID was one of the candidates, that the product is active, and that it has no age or edition conflict; only then does it update the ranking and add `confidence` and `reasonCode` to the evidence. The reranked top candidate is still only a proposal shown to the operator. The reranking model and prompt are versioned in backend configuration.

**Operator decision.** On the review screen the operator can accept the top candidate, choose another candidate, search the catalog, or create a new product (choosing an existing brand or defining a new one). Accepting the top candidate keeps its `method`; any other choice is recorded as `manual`. Right before creating a new brand or product, the backend checks again for an existing duplicate, because another review may have created it in the meantime.

TBD (The chosen embedding model and reranking LLM, and scoring weights tuned on evaluation data.)

#### Search-Time Resolution

Customer search reuses the same normalization and alias tables but **does not call embeddings or an LLM**. A query is resolved by an exact product-alias match, then an exact brand-alias match (all products of that brand), then a partial alias match, stopping at the first step that returns products. Search runs on every query, so it must be fast, free, and deterministic, and it must not mix in similar but different products. Because operators register Korean and English aliases for every product, alias lookup covers the common spellings in the MVP.


### 2.7 Implementation-Level Decisions

#### Concurrency & Consistency

TBD (Idempotency key and request fingerprint for uploads, one unfinished import per bar, optimistic locking with reviewVersion, and the SERIALIZABLE apply transaction with up to three retries on serialization failure.)

#### External Side Effects

TBD (Compensating deletion of uploaded images when a later step fails, enqueueing only after commit, keeping AI and storage calls out of the retried apply transaction, and a possible outbox pattern.)

#### Authentication

TBD (The current local development JWT, and the plan to verify Supabase Auth tokens, map the token subject to users.auth_subject, and approve operator accounts manually.)

#### Security Considerations

TBD (Token verification, operator-only routes, upload validation (file type, size, and actual MIME type), signed image URLs, and handling of secrets.)

---

## 3. Design Patterns

TBD (To be completed in Iteration 5. This section will list the design patterns applied in the codebase and document at least two in detail: where each is implemented, the problem that motivated it and why it was chosen over alternatives, its benefit, a short code snippet of the core logic, and the roles of the key components.)
