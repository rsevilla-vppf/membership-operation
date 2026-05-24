# 02 — Database Schema

This document covers every table in the Chapter Dashboard database, their fields, relationships, and the complete SQL migration to run in Supabase.

---

## Entity Relationship Overview

```
Users
 ├── Skills          (one user → many skills)
 ├── Submissions     (one user → many submissions)
 ├── Votes           (one user → many votes, one per submission)
 ├── Tasks           (one user → many assigned tasks)
 └── Documents       (one user → many uploaded docs)

Submissions
 └── Votes           (one submission → many votes)

Events              (standalone — linked to Command Center countdown)
```

---

## Tables

### `users`

The central table. Every person in the system — officers, volunteers, ambassadors — has a row here. The `id` is the same UUID as their Supabase Auth user, making session-to-profile lookup straightforward.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK — matches Supabase Auth UID |
| `name` | `text` | Full display name |
| `email` | `text` | Unique, used for login |
| `role` | `text` | `officer`, `volunteer`, `ambassador` |
| `status` | `text` | `active`, `inactive`, `vacation` |
| `affiliation` | `text` | e.g. `PUP Biñan`, `University of Cabuyao` |
| `avatar_url` | `text` | Optional profile photo (Supabase Storage) |
| `onboarding_link` | `text` | Auto-generated on approval |
| `created_at` | `timestamptz` | Default `now()` |
| `approved_at` | `timestamptz` | Set when status → active |

---

### `skills`

Skills are stored as separate rows (not an array column) so they're filterable and joinable. Each skill belongs to one user.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK |
| `user_id` | `uuid` | FK → `users.id` |
| `skill_name` | `text` | e.g. `Frontend`, `UI/UX`, `Backend`, `Mobile` |
| `proficiency` | `text` | `beginner`, `intermediate`, `senior` |

---

### `submissions`

Stores monthly spotlight submissions. Each submission belongs to one member and goes through a status workflow.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK |
| `user_id` | `uuid` | FK → `users.id` |
| `project_name` | `text` | |
| `description` | `text` | Member's write-up |
| `github_url` | `text` | Link to repository |
| `screenshot_url` | `text` | Stored in Supabase Storage |
| `status` | `text` | `draft`, `submitted`, `under_review`, `winner` |
| `month_cycle` | `date` | First day of the spotlight month e.g. `2025-07-01` |
| `created_at` | `timestamptz` | Default `now()` |
| `updated_at` | `timestamptz` | Updated on any status change |

---

### `votes`

One row per voter per submission. The unique constraint on `(submission_id, voter_id)` prevents double-voting at the database level.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK |
| `submission_id` | `uuid` | FK → `submissions.id` |
| `voter_id` | `uuid` | FK → `users.id` |
| `score` | `integer` | 1–5 |
| `created_at` | `timestamptz` | Default `now()` |

---

### `tasks`

Operational tasks for sprint tracking. Linked to the Command Center progress bar.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK |
| `task_name` | `text` | |
| `description` | `text` | |
| `status` | `text` | `todo`, `in_progress`, `done` |
| `due_date` | `date` | |
| `assignee_id` | `uuid` | FK → `users.id` (nullable) |
| `created_by` | `uuid` | FK → `users.id` |
| `created_at` | `timestamptz` | Default `now()` |

---

### `events`

Stores upcoming chapter events. Powers the countdown widget on the Command Center.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK |
| `title` | `text` | Event name |
| `description` | `text` | |
| `event_date` | `timestamptz` | Date and time of the event |
| `location` | `text` | Physical or virtual location |
| `created_by` | `uuid` | FK → `users.id` |
| `created_at` | `timestamptz` | Default `now()` |

---

### `documents`

Centralized store for SOPs, agendas, and committee resources.

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | PK |
| `title` | `text` | Document display name |
| `url` | `text` | Google Drive link or Supabase Storage path |
| `category` | `text` | `SOP`, `agenda`, `guideline`, `template` |
| `sub_committee` | `text` | Optional — e.g. `Marketing`, `Tech`, `Events` |
| `uploaded_by` | `uuid` | FK → `users.id` |
| `created_at` | `timestamptz` | Default `now()` |

---

## Full SQL Migration

Save this as `supabase/migrations/001_initial_schema.sql` and run with `npx supabase db push`.

```sql
-- Enable UUID generation
create extension if not exists "pgcrypto";

-- ─────────────────────────────────────────
-- Users
-- ─────────────────────────────────────────
create table public.users (
  id              uuid primary key references auth.users(id) on delete cascade,
  name            text not null,
  email           text not null unique,
  role            text not null default 'volunteer'
                    check (role in ('officer', 'volunteer', 'ambassador')),
  status          text not null default 'inactive'
                    check (status in ('active', 'inactive', 'vacation')),
  affiliation     text,
  avatar_url      text,
  onboarding_link text,
  created_at      timestamptz not null default now(),
  approved_at     timestamptz
);

alter table public.users enable row level security;

-- ─────────────────────────────────────────
-- Skills
-- ─────────────────────────────────────────
create table public.skills (
  id           uuid primary key default gen_random_uuid(),
  user_id      uuid not null references public.users(id) on delete cascade,
  skill_name   text not null,
  proficiency  text not null default 'beginner'
                 check (proficiency in ('beginner', 'intermediate', 'senior')),
  unique (user_id, skill_name)
);

alter table public.skills enable row level security;

-- ─────────────────────────────────────────
-- Events
-- ─────────────────────────────────────────
create table public.events (
  id           uuid primary key default gen_random_uuid(),
  title        text not null,
  description  text,
  event_date   timestamptz not null,
  location     text,
  created_by   uuid not null references public.users(id),
  created_at   timestamptz not null default now()
);

alter table public.events enable row level security;

-- ─────────────────────────────────────────
-- Tasks
-- ─────────────────────────────────────────
create table public.tasks (
  id           uuid primary key default gen_random_uuid(),
  task_name    text not null,
  description  text,
  status       text not null default 'todo'
                 check (status in ('todo', 'in_progress', 'done')),
  due_date     date,
  assignee_id  uuid references public.users(id) on delete set null,
  created_by   uuid not null references public.users(id),
  created_at   timestamptz not null default now()
);

alter table public.tasks enable row level security;

-- ─────────────────────────────────────────
-- Submissions
-- ─────────────────────────────────────────
create table public.submissions (
  id              uuid primary key default gen_random_uuid(),
  user_id         uuid not null references public.users(id) on delete cascade,
  project_name    text not null,
  description     text not null,
  github_url      text,
  screenshot_url  text,
  status          text not null default 'draft'
                    check (status in ('draft', 'submitted', 'under_review', 'winner')),
  month_cycle     date not null,
  created_at      timestamptz not null default now(),
  updated_at      timestamptz not null default now()
);

alter table public.submissions enable row level security;

-- Auto-update updated_at on any row change
create or replace function public.handle_updated_at()
returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

create trigger submissions_updated_at
  before update on public.submissions
  for each row execute function public.handle_updated_at();

-- ─────────────────────────────────────────
-- Votes
-- ─────────────────────────────────────────
create table public.votes (
  id             uuid primary key default gen_random_uuid(),
  submission_id  uuid not null references public.submissions(id) on delete cascade,
  voter_id       uuid not null references public.users(id) on delete cascade,
  score          integer not null check (score between 1 and 5),
  created_at     timestamptz not null default now(),
  unique (submission_id, voter_id)   -- prevents double-voting at DB level
);

alter table public.votes enable row level security;

-- ─────────────────────────────────────────
-- Documents
-- ─────────────────────────────────────────
create table public.documents (
  id             uuid primary key default gen_random_uuid(),
  title          text not null,
  url            text not null,
  category       text not null
                   check (category in ('SOP', 'agenda', 'guideline', 'template')),
  sub_committee  text,
  uploaded_by    uuid not null references public.users(id),
  created_at     timestamptz not null default now()
);

alter table public.documents enable row level security;

-- ─────────────────────────────────────────
-- Auto-create user profile on signup
-- ─────────────────────────────────────────
create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.users (id, name, email)
  values (
    new.id,
    coalesce(new.raw_user_meta_data->>'name', split_part(new.email, '@', 1)),
    new.email
  );
  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

---

## Useful Queries

**Get all active members with their skills:**
```sql
select u.name, u.affiliation, array_agg(s.skill_name) as skills
from users u
left join skills s on s.user_id = u.id
where u.status = 'active'
group by u.id, u.name, u.affiliation;
```

**Sprint progress (done vs total tasks):**
```sql
select
  count(*) filter (where status = 'done') as done,
  count(*) as total
from tasks;
```

**Spotlight leaderboard for a given month:**
```sql
select
  u.name,
  sub.project_name,
  round(avg(v.score)::numeric, 1) as avg_score,
  count(v.id) as vote_count
from submissions sub
join users u on u.id = sub.user_id
join votes v on v.submission_id = sub.id
where sub.month_cycle = '2025-07-01'
group by u.name, sub.project_name
order by avg_score desc;
```

---

## Generating TypeScript Types

After running migrations, generate TypeScript types from the live schema:

```bash
npx supabase gen types typescript --project-id YOUR_PROJECT_ID > types/database.ts
```

Import and use in your components:
```typescript
import type { Database } from '@/types/database'
type User = Database['public']['Tables']['users']['Row']
```

---

## Related Docs

- [Architecture Overview](./01-architecture.md)
- [Auth & Roles](./07-auth-and-roles.md) — RLS policy definitions for each table