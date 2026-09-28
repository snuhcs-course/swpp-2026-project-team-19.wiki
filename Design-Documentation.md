> **Status:** Iteration 1 draft.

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

To be added

## 4. Data Model

To be added

## 5. Key Design Decisions

To be added

## 6. AI Components

| Component | Candidates | Output |
|---|---|---|
| Menu extraction | (A) OCR (Naver Clova / Google Vision) + LLM parsing; (B) vision LLM with JSON-schema output | Per line: text as written, price, pour size, confidence |
| Entity resolution | Rules + Korean/English alias table → multilingual embedding (e.g. bge-m3) → LLM fallback | Catalog product ID or candidate list |

The two extraction candidates are compared on the same labeled photos in Iteration 1.

## 7. Design Patterns

(Iteration 5)
