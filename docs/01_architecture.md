# 01 — Architecture Overview

This document describes the overall system architecture of the Chapter Dashboard: how the layers connect, how data flows, and the key decisions made at each tier.

---

## System Diagram

```
┌─────────────────────────────────────────────────────────┐
│                     Next.js (Vercel)                    │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Command    │  │   Member     │  │  Spotlight   │  │
│  │   Center     │  │  Directory   │  │   Engine     │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                 │                  │           │
│  ┌──────┴─────────────────┴──────────────────┴───────┐  │
│  │              Shared Component Layer                │  │
│  │     (Shadcn/ui + Tailwind + Aceternity UI)         │  │
│  └──────────────────────┬────────────────────────────┘  │
│                         │                               │
│  ┌──────────────────────┴────────────────────────────┐  │
│  │          Supabase Client (lib/supabase/)           │  │
│  │     client.ts (browser) · server.ts (RSC)         │  │
│  └──────────────────────┬────────────────────────────┘  │
└─────────────────────────┼───────────────────────────────┘
                          │ HTTPS / WebSocket
┌─────────────────────────┼───────────────────────────────┐
│              Supabase (hosted)                          │
│                         │                               │
│  ┌────────────┐  ┌───────┴──────┐  ┌─────────────────┐ │
│  │  Auth      │  │  PostgreSQL  │  │  Storage        │ │
│  │  (JWT)     │  │  (real-time) │  │  (screenshots)  │ │
│  └────────────┘  └──────────────┘  └─────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## Layer Responsibilities

### Frontend — Next.js 14 App Router

The frontend is a Next.js application using the App Router. Pages are organized by module. Server Components (RSC) handle data fetching at the layout level; Client Components handle interactivity (filters, forms, real-time subscriptions).

**Key routing conventions:**

```
app/
├── (dashboard)/          # Protected — requires active session
│   ├── page.tsx          # Command Center (/)
│   ├── members/          # Member Directory (/members)
│   ├── spotlight/        # Spotlight Engine (/spotlight)
│   └── ops/              # Ops Pipeline (/ops)
└── (auth)/               # Public — redirects if already logged in
    └── login/
```

### Data Fetching Strategy

| Context | Method | When to use |
|---|---|---|
| Server Component | `supabase/server.ts` | Initial page load, SEO-sensitive data |
| Client Component | `supabase/client.ts` | Real-time subscriptions, user interactions |
| Server Action | `supabase/server.ts` | Form submissions, mutations |

Use server components for the initial data fetch on each page, then hydrate client components with that data and attach real-time listeners as needed.

### Supabase

Supabase serves four functions in this project:

- **Auth** — email/password login, session management via cookies (using `@supabase/ssr`)
- **PostgreSQL** — the primary database for all application data
- **Realtime** — WebSocket-based listeners so dashboard widgets update live when data changes
- **Storage** — file storage for member project screenshots (Spotlight Engine)

### Row-Level Security (RLS)

All tables have RLS enabled. No data is accessible without a valid session, and each role sees only what it's permitted to. See [Auth & Roles](./07-auth-and-roles.md) for the full policy matrix.

---

## Data Flow: Real-Time Dashboard Widget

1. Server Component fetches initial aggregate (e.g. total active members) on page load.
2. Client Component renders the widget with that initial data.
3. On mount, the component subscribes to `postgres_changes` on the `Users` table.
4. When any officer updates a member's status in the Directory, the change broadcasts over WebSocket.
5. The Command Center widget re-renders with the new count — no manual refresh.

```typescript
// Example: real-time listener pattern
useEffect(() => {
  const channel = supabase
    .channel('members-count')
    .on('postgres_changes', {
      event: '*',
      schema: 'public',
      table: 'users'
    }, () => {
      fetchMemberCount() // refresh local state
    })
    .subscribe()

  return () => supabase.removeChannel(channel)
}, [])
```

---

## Key Architectural Decisions

### Why Next.js App Router (not Pages Router)?

- Server Components reduce client-side JavaScript for data-heavy pages.
- Route groups `(dashboard)` and `(auth)` let us apply different layouts without affecting the URL.
- Server Actions simplify form submissions without a separate API route layer.

### Why Supabase (not Firebase)?

- PostgreSQL gives us proper relational queries — JOINs, aggregates, foreign keys — which Firebase's document model makes awkward.
- Supabase's generated TypeScript types keep the DB schema and frontend types in sync automatically.
- Row-Level Security policies live in the DB, not scattered across application code.

### Why Shadcn/ui (not a full component library)?

- Shadcn components are copied into the project, not imported from a package. This means full control over every component — no fighting a library's opinions on styling.
- It pairs natively with Tailwind CSS and supports dark mode through CSS variables.
- Aceternity UI is used selectively for high-impact UI moments (dashboard hero cards, spotlight cards) where animation adds genuine value.

---

## Environment Setup

```bash
# Required: Supabase project keys
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=   # never expose to the browser
```

Supabase client setup lives in `lib/supabase/`:

```typescript
// lib/supabase/client.ts — browser
import { createBrowserClient } from '@supabase/ssr'
export const createClient = () =>
  createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )

// lib/supabase/server.ts — Server Components / Server Actions
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'
export const createClient = () => {
  const cookieStore = cookies()
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { get: (n) => cookieStore.get(n)?.value } }
  )
}
```

---

## Next Steps

- [Database Schema](./02-database-schema.md) — full table definitions and migration SQL
- [Auth & Roles](./07-auth-and-roles.md) — RLS policies and role-based access