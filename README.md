# Chapter Dashboard

> A centralized operations platform for managing volunteers, spotlighting member achievements, and running chapter operations — built for GDSC / tech community chapters.

---

## Overview

The Chapter Dashboard replaces scattered spreadsheets and manual workflows with a unified, real-time web application. It gives chapter officers an at-a-glance view of chapter health, a searchable member directory, a structured spotlight submission and voting system, and an onboarding pipeline — all in one place.

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 14 (App Router) | File-based routing, server components, fast builds |
| Styling | Tailwind CSS | Utility-first, dark mode out of the box |
| Components | Shadcn/ui + Aceternity UI | Crisp modern components, accessible |
| Backend & DB | Supabase | Real-time listeners, auth, storage, row-level security |
| Language | TypeScript | Type safety across the full stack |
| Deployment | Vercel | Zero-config Next.js hosting |

## Project Structure

```
chapter-dashboard/
├── README.md
├── docs/
│   ├── 01-architecture.md
│   ├── 02-database-schema.md
│   ├── 03-module-command-center.md
│   ├── 04-module-member-directory.md
│   ├── 05-module-spotlight-engine.md
│   ├── 06-module-ops-pipeline.md
│   ├── 07-auth-and-roles.md
│   ├── 08-ui-design-system.md
│   └── 09-deployment.md
├── app/
│   ├── (dashboard)/
│   │   ├── page.tsx                  # Command Center
│   │   ├── members/page.tsx          # Member Directory
│   │   ├── spotlight/page.tsx        # Spotlight Engine
│   │   └── ops/page.tsx              # Ops Pipeline
│   ├── (auth)/
│   │   └── login/page.tsx
│   └── layout.tsx
├── components/
│   ├── ui/                           # Shadcn primitives
│   ├── dashboard/                    # Command Center widgets
│   ├── members/                      # Directory table & filters
│   ├── spotlight/                    # Submission form, voting panel
│   └── ops/                          # Task board, docs hub
├── lib/
│   ├── supabase/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── middleware.ts
│   └── utils.ts
├── types/
│   └── database.ts                   # Generated Supabase types
└── supabase/
    └── migrations/
        └── 001_initial_schema.sql
```

## Core Modules

| Module | Route | Description |
|---|---|---|
| Command Center | `/` | KPI widgets, sprint progress, event countdown |
| Member Directory | `/members` | Filterable roster + skill-mapping matrix |
| Spotlight Engine | `/spotlight` | Submissions, voting panel, media kit export |
| Ops Pipeline | `/ops` | Onboarding triggers, task board, docs hub |

## Quick Start

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd chapter-dashboard

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Fill in your Supabase URL and anon key

# 4. Run database migrations
npx supabase db push

# 5. Start the dev server
npm run dev
```

Visit `http://localhost:3000` — log in with your Supabase auth credentials.

## Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key   # server-side only
```

## Documentation

All detailed guides live in the `/docs` folder:

- [Architecture Overview](./docs/01-architecture.md)
- [Database Schema](./docs/02-database-schema.md)
- [Command Center Module](./docs/03-module-command-center.md)
- [Member Directory Module](./docs/04-module-member-directory.md)
- [Spotlight Engine Module](./docs/05-module-spotlight-engine.md)
- [Ops Pipeline Module](./docs/06-module-ops-pipeline.md)
- [Auth & Roles](./docs/07-auth-and-roles.md)
- [UI Design System](./docs/08-ui-design-system.md)
- [Deployment Guide](./docs/09-deployment.md)

## Recommended Build Order

1. Database schema + Supabase project setup
2. Auth (login, session, role guard)
3. Member Directory (foundation — all other modules reference Users)
4. Command Center (read-only aggregates, low risk)
5. Spotlight Engine (most complex — schema must be stable first)
6. Ops Pipeline (docs hub and automation, ship iteratively)

---

Built for chapter operations. Designed to scale with your community.
