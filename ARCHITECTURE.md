# DepositIQ — System Architecture

> **Showcase Only.** This diagram shows component names and data flow direction.
> No internal logic, database schemas, API routes, or business rules are disclosed.
>
> © 2025–2026 Ahmad Al Baba. All rights reserved.

---

## High-Level System Overview

```mermaid
graph TD
    subgraph Client["Client Layer (Browser)"]
        UI["React 19 SPA\n(Tailwind CSS 4 · shadcn/ui)"]
        Auth["Manus OAuth\nLogin Portal"]
    end

    subgraph API["API Layer"]
        TRPC["tRPC 11 Server\n(Type-safe RPC)"]
        REST["Express REST\n(File upload · Webhooks)"]
    end

    subgraph AI["AI Processing Pipeline"]
        LLM["LLM Engine\n(Manus Forge API)"]
        WHISPER["Speech-to-Text\n(Whisper API)"]
        OCR["OCR Engine\n(Tesseract)"]
        QUEUE["Processing Queue\n(Async job runner)"]
    end

    subgraph Ingestion["Document Ingestion"]
        PDF["PDF / DOCX Parser"]
        AUDIO["Audio / Video Processor\n(MP3 · MP4)"]
        YTDL["YouTube Ingestion\n(ytdl-core)"]
        DRIVE["Google Drive Ingestion"]
    end

    subgraph Storage["Storage Layer"]
        DB["MySQL / TiDB\n(Drizzle ORM)"]
        S3["AWS S3\n(File Storage)"]
    end

    subgraph External["External Services"]
        STRIPE["Stripe\n(Billing · Webhooks)"]
        APPSUMO["AppSumo\n(Lifetime Deals)"]
        NOTIFY["Notification Service"]
    end

    UI -->|"tRPC calls (HTTPS)"| TRPC
    UI -->|"File upload (multipart)"| REST
    UI <-->|"OAuth flow"| Auth

    TRPC --> DB
    TRPC --> S3
    TRPC --> QUEUE

    REST --> S3
    REST --> QUEUE
    REST --> STRIPE

    QUEUE --> PDF
    QUEUE --> AUDIO
    QUEUE --> YTDL
    QUEUE --> DRIVE

    PDF --> LLM
    AUDIO --> WHISPER
    WHISPER --> LLM
    OCR --> LLM
    YTDL --> LLM
    DRIVE --> LLM

    LLM -->|"Analysis results"| DB

    STRIPE -->|"Webhook events"| REST
    APPSUMO -->|"Code redemption"| TRPC
    TRPC --> NOTIFY
```

---

## Data Flow Summary

The platform follows a five-stage pipeline for every deposition:

| Stage | Description |
|---|---|
| **1. Ingestion** | File or URL is received, validated, and stored in S3 |
| **2. Extraction** | Text is extracted via PDF parser, Whisper transcription, or OCR depending on file type |
| **3. AI Analysis** | Extracted text is passed through the LLM pipeline, producing structured JSON analysis |
| **4. Persistence** | Analysis results are stored in the relational database, linked to the case and deposition record |
| **5. Presentation** | The React frontend retrieves results via tRPC and renders them in the analysis UI |

---

## Key Architectural Decisions

The system is designed around three principles: **type safety end-to-end**, **async processing resilience**, and **zero client-side secrets**. All AI calls originate from the server. The processing queue decouples ingestion from analysis so large files do not block the request cycle. The tRPC layer ensures that any change to a backend procedure is immediately reflected as a TypeScript error on the frontend, eliminating an entire class of integration bugs.

---

> *Built with DepositIQ — Ahmad Al Baba — 2026-05-12*
