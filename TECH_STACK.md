# DepositIQ — Technology Stack

> Stack choices and the reasoning behind each. No implementation details disclosed.
> © 2025–2026 Ahmad Al Baba. All rights reserved.

---

## Overview

DepositIQ is built on a modern full-stack TypeScript architecture. Every layer was chosen to maximize developer velocity, type safety, and production resilience — not to follow trends.

---

## Stack Choices & Rationale

### Frontend

| Technology | Role | Why |
|---|---|---|
| **React 19** | UI framework | Concurrent rendering and the latest React compiler optimizations reduce re-render overhead in data-heavy legal analysis views |
| **Tailwind CSS 4** | Styling | Utility-first CSS with the new Oxide engine compiles to minimal CSS bundles; design tokens in CSS variables enable consistent theming across 30+ pages |
| **shadcn/ui + Radix UI** | Component library | Unstyled, accessible primitives that compose cleanly with Tailwind; no runtime CSS-in-JS overhead |
| **Framer Motion** | Animations | Declarative animation API for the interactive landing page demo and micro-interactions |
| **Recharts** | Data visualization | Lightweight charting for credibility score rings, sentiment timelines, and contradiction heatmaps |
| **Wouter** | Routing | 1.5KB client-side router — significantly lighter than React Router for a SPA with ~30 routes |

### API Layer

| Technology | Role | Why |
|---|---|---|
| **tRPC 11** | RPC framework | End-to-end type safety from database to UI component — any breaking change in a backend procedure is a TypeScript error on the frontend before it ships |
| **Zod** | Schema validation | Runtime validation at every API boundary; schemas double as TypeScript type definitions, eliminating duplication |
| **Superjson** | Serialization | Preserves `Date`, `Map`, and `Set` types across the wire — Drizzle ORM rows can be returned directly without manual serialization |

### Backend

| Technology | Role | Why |
|---|---|---|
| **Node.js + Express 4** | HTTP server | Mature, well-understood runtime; Express middleware ecosystem handles file uploads, rate limiting, and webhook signature verification cleanly |
| **tsx** | TypeScript runner | Zero-config TypeScript execution in development with hot reload; no separate compile step |

### Database

| Technology | Role | Why |
|---|---|---|
| **MySQL / TiDB** | Relational database | TiDB's MySQL-compatible serverless tier provides horizontal scalability without operational overhead; critical for multi-tenant case data |
| **Drizzle ORM** | Database toolkit | Type-safe query builder with schema-as-code; migrations are generated from TypeScript schema definitions, keeping the database and application in sync |

### AI & Processing

| Technology | Role | Why |
|---|---|---|
| **Manus Forge LLM API** | Core AI engine | Managed LLM endpoint with consistent latency and no key management overhead; all AI calls are server-side only |
| **Whisper API** | Speech-to-text | Best-in-class transcription accuracy for legal terminology, accents, and multi-speaker deposition recordings |
| **Tesseract OCR** | Scanned PDF extraction | Open-source OCR handles scanned deposition transcripts that PDF parsers cannot read |
| **pdf-parse + mammoth** | Document extraction | Extracts clean text from native PDFs and DOCX files without OCR overhead |
| **ytdl-core** | YouTube ingestion | Downloads audio streams from YouTube deposition recordings for Whisper transcription |

### Storage & Infrastructure

| Technology | Role | Why |
|---|---|---|
| **AWS S3** | File storage | All uploaded files (transcripts, recordings, exports) are stored in S3, keeping the database lean and enabling CDN delivery of reports |
| **Stripe** | Payments | Industry-standard payment infrastructure; webhook-driven billing state keeps the application in sync with subscription changes |
| **Manus OAuth** | Authentication | Managed OAuth 2.0 provider eliminates the complexity of building and maintaining auth infrastructure |

---

## What Was Deliberately Not Used

| Avoided | Reason |
|---|---|
| GraphQL | tRPC delivers the same type-safety benefit with far less boilerplate for a single-client application |
| Next.js | The server-side rendering model adds complexity that is not needed for an authenticated SaaS dashboard; a pure SPA + API architecture is simpler and faster to iterate on |
| Prisma | Drizzle's query builder produces more predictable SQL and has a smaller runtime footprint |
| Redux | TanStack Query (via tRPC) handles all server state; React's built-in state is sufficient for UI state |

---

> *Built with DepositIQ — Ahmad Al Baba — 2026-05-12*
