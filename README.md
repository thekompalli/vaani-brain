# Vaaani — Phase 1: The Brain

A contextual memory system that captures, processes, and organizes information with AI-powered extraction.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Next.js App Router (UI + Server Actions + Route Handlers)   │
├─────────────────────────────────────────────────────────────┤
│ Service Layer (SpacesService, ThreadsService, CapsulesSvc)  │
├─────────────────────────────────────────────────────────────┤
│ Repository Layer (Data access via Drizzle ORM)              │
├─────────────────────────────────────────────────────────────┤
│ PostgreSQL (Source of truth) │ pg-boss (Job queue)           │
├─────────────────────────────────────────────────────────────┤
│ Provider Adapters: LLM │ Embedding │ Transcription │ Storage│
└─────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack) |
| Language | TypeScript |
| UI | React 19 + Tailwind CSS v4 + shadcn/ui |
| Database | PostgreSQL + Drizzle ORM |
| Validation | Zod + drizzle-zod |
| Job Queue | pg-boss (PostgreSQL-native) |
| LLM | OpenRouter / Gemini (mock available) |
| Embeddings | OpenAI text-embedding-3-large (mock available) |
| Transcription | Deepgram (mock available) |

## Prerequisites

- Node.js 20+
- PostgreSQL 14+ running locally
- (Optional) API keys for OpenRouter, OpenAI, Deepgram

## Setup

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env.local
# Edit .env.local with your DATABASE_URL and optional API keys

# 3. Create database
createdb vaaani  # or use psql/pgAdmin

# 4. Run migrations
npm run db:migrate

# 5. Seed sample data
npm run db:seed

# 6. Start dev server
npm run dev
```

Open http://localhost:3000 to use the app.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server (Turbopack) |
| `npm run build` | Production build |
| `npm run db:generate` | Generate migration from schema changes |
| `npm run db:migrate` | Apply migrations |
| `npm run db:push` | Push schema directly (dev only) |
| `npm run db:studio` | Open Drizzle Studio |
| `npm run db:seed` | Seed sample data |

## Core Concepts

- **Spaces** — Top-level boundaries (Work, Personal, School)
- **Threads** — Contextual containers (person, project, topic, org, trip)
- **Capsules** — Raw memory units (text notes, pasted text, files, audio)
- **Entities** — Extracted people, organizations, projects, etc.
- **Facts** — Structured claims with confidence and versioning
- **Tasks** — Action items extracted from content
- **Decisions** — Decisions identified in content
- **Quarantine** — High-impact changes pending review

## How It Works

1. **User captures** something (text note, paste, file, audio)
2. **System saves immediately** — Capsule created with status "saved"
3. **Background processing** — pg-boss picks up the job:
   - Normalize text
   - Chunk into paragraphs
   - LLM extraction (entities, facts, tasks, decisions)
   - Conflict detection (quarantine high-impact changes)
   - Persist structured data
   - Generate embeddings
4. **User inspects** — Browse threads, view facts/tasks/decisions, search

## Provider Architecture

All AI providers are abstracted behind interfaces. When API keys are not set, mock providers are used automatically:

- `LlmProvider` — Chat + structured extraction
- `EmbeddingProvider` — Vector embeddings
- `TranscriptionProvider` — Audio-to-text
- `StorageProvider` — File storage

To use real providers, set the corresponding API keys in `.env.local`.

## Project Structure

```
src/
  app/                    # Next.js App Router pages
    (app)/                # Main app route group
      dashboard/          # Dashboard page
      spaces/             # Spaces + Space detail + Thread detail
      capture/            # Capture page
      search/             # Search page
      quarantine/         # Quarantine review page
    api/                  # Route handlers (file uploads)
  components/             # React components
    ui/                   # shadcn/ui components
    layout/               # App shell, sidebar, headers
    spaces/               # Space-specific components
    threads/              # Thread components + panels
    capsules/             # Capsule timeline + status
    capture/              # Capture forms
    search/               # Search UI
    quarantine/           # Quarantine review cards
  lib/                    # Core library code
    db/schema/            # Drizzle schema (12 tables)
    ai/providers/         # AI provider interfaces + implementations
    ai/extraction/        # Extraction schemas, prompts, service
    ingestion/            # Normalizer, chunker, conflict detector
    search/               # Search service + vector search interface
    storage/              # File storage abstraction
    validation/           # Zod schemas
    auth/                 # Dev auth
    jobs/                 # pg-boss setup
  server/                 # Server-side logic
    services/             # Business logic layer
    repositories/         # Data access layer
    actions/              # Server actions (thin orchestration)
    workers/              # Background job handlers
```
