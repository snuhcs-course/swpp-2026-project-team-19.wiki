> **Status:** Iteration 1 draft. Sections 3 and 4 are to be finalized at the Iteration 1 kickoff (2026-09-28).

## Changes in this iteration
- Iteration 1: first version.

## 1. System Architecture

```mermaid
flowchart LR
    A[Android App<br/>customer and owner flows] -- REST / JSON --> B[Backend<br/>FastAPI]
    B --> D[(Database)]
    B -- JSON --> C[AI Pipeline<br/>extraction + entity resolution]
    C -- JSON --> B
```

## 2. Major Components

| Component | Owner | Responsibility |
|---|---|---|
| Android app | Hojin Nam | Customer search, results, bar detail; owner photo upload, review, publish |
| Backend (FastAPI) | Haeul Yang | API for the app, bar and menu data, storage, search endpoint |
| AI pipeline | Jinwoo Park | Menu extraction from photos, entity resolution to catalog products, catalog content |

## 3. Interfaces and Data Flow

### Principles
- The AI pipeline and the backend are separated by a JSON contract. They share only the **catalog product ID**.
- The catalog is stored in the database, and its content is maintained by the AI side.
- Search queries are resolved with the same entity resolution used for menu lines.
- Labels have two layers: **extraction** (text as written, price, pour size) and **entity resolution** (catalog product ID).

### Flows
1. **Menu registration:** App uploads photo → Backend → AI extraction → AI entity resolution → Backend stores draft → App shows review screen → Owner publishes
2. **Search:** App sends query → Backend → AI resolves query to catalog product ID → Backend returns bars serving that product

### Data Contracts
(To be finalized at kickoff: request and response JSON for each flow above)

## 4. Data Model

(To be finalized at kickoff: DB schema)

## 5. Key Design Decisions

| Decision | Alternatives | Rationale |
|---|---|---|
| Whisky first | Wine, all spirits | Whisky menus list products as brand + age or edition, which keeps matching tractable; wine data is much larger |
| Catalog curated by hand from pilot menus | Import from external databases | Keeps the catalog limited to products that actually appear at pilot bars |
| Owner reviews every extracted result before publishing | Auto-publish | Wrong prices or products must never reach customers |
| AI and backend split by a JSON contract | Shared code | Each member can work and test independently |

## 6. AI Components

| Component | Candidates | Output |
|---|---|---|
| Menu extraction | (A) OCR (Naver Clova / Google Vision) + LLM parsing; (B) vision LLM with JSON-schema output | Per line: text as written, price, pour size, confidence |
| Entity resolution | Rules + Korean/English alias table → multilingual embedding (e.g. bge-m3) → LLM fallback | Catalog product ID or candidate list |

The two extraction candidates are compared on the same labeled photos in Iteration 1.

## 7. Design Patterns

(Iteration 5)
