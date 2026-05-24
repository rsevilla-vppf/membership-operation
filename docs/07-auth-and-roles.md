# 07 — Auth & Roles

This document covers authentication setup, session management, role-based access control (RBAC), and the Row-Level Security (RLS) policies that enforce permissions at the database level.

---

## Authentication Provider

The app uses **Supabase Auth** with email/password. No OAuth providers are required for v1, but Supabase supports adding Google or GitHub login later with minimal changes.

The `@supabase/ssr` package handles cookie-based session management — it works with Next.js App Router's Server Components and Server Actions out of the box.

---

## Session Flow

```
User visits /           
→ Middleware checks for active session cookie
→ No session → redirect to /login
→ Session exists → allow, attach user to request context

User logs in at /login
→ supabase.auth.signInWithPassword({ email, password })
→ Supabase sets a secure httpOnly cookie
→ Redirect to /

User logs out
→ supabase.auth.signOut()
→ Cookie cleared
→ Redirect to /login
```

---

## Middleware Setup

The middleware file runs on every request and protects the dashboard routes.

```typescript
// middleware.ts (root of project)
import { createServerClient } from '@supabase/ssr'
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  let response = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => request.cookies.getAll(),
        setAll: (cookies) => {
          cookies.forEach(({ name, value, options }) =>
            response.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  const { data: { session } } = await supabase.auth.getSession()

  const isAuthRoute = request.nextUrl.pathname.startsWith('/login')
  const isDashboardRoute = !isAuthRoute && !request.nextUrl.pathname.startsWith('/welcome')

  if (isDashboardRoute && !session) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  if (isAuthRoute && session) {
    return NextResponse.redirect(new URL('/', request.url))
  }

  return response
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|api).*)'],
}
```

---

## User Roles

Three roles are defined in the `users.role` column:

| Role | Who | Access Level |
|---|---|---|
| `officer` | Chapter leads, core team | Full read/write across all modules |
| `volunteer` | General chapter members | Read-only on most things; can submit and manage own content |
| `ambassador` | Student reps from partner universities | Same as volunteer for now |

### Getting the Current User's Role

In Server Components and Server Actions:

```typescript
// lib/supabase/get-user.ts
import { createClient } from './server'

export async function getCurrentUser() {
  const supabase = createClient()
  const { data: { session } } = await supabase.auth.getSession()
  if (!session) return null

  const { data: user } = await supabase
    .from('users')
    .select('id, name, role, status, affiliation')
    .eq('id', session.user.id)
    .single()

  return user
}
```

### Role Guard Helper

```typescript
// lib/supabase/require-role.ts
import { getCurrentUser } from './get-user'
import { redirect } from 'next/navigation'

export async function requireOfficer() {
  const user = await getCurrentUser()
  if (!user || user.role !== 'officer') {
    redirect('/')
  }
  return user
}
```

Use in Server Components that should be officer-only:
```typescript
// app/(dashboard)/ops/page.tsx
const user = await requireOfficer()
```

---

## Row-Level Security Policies

RLS is enabled on all tables. Add these policies to your migration file.

### `users` table

```sql
-- Anyone authenticated can read all users (needed for directory)
create policy "Authenticated users can read all users"
on public.users for select
to authenticated
using (true);

-- Users can update their own record
create policy "Users can update own profile"
on public.users for update
to authenticated
using (auth.uid() = id);

-- Only officers can update any user (status changes, role changes)
create policy "Officers can update any user"
on public.users for update
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);

-- Only officers can insert new users (add member form)
create policy "Officers can insert users"
on public.users for insert
to authenticated
with check (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);
```

### `skills` table

```sql
-- All authenticated users can read skills
create policy "Authenticated users can read skills"
on public.skills for select
to authenticated
using (true);

-- Users can manage their own skills
create policy "Users can manage own skills"
on public.skills for all
to authenticated
using (user_id = auth.uid());

-- Officers can manage any skills
create policy "Officers can manage any skills"
on public.skills for all
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);
```

### `submissions` table

```sql
-- Members can read their own submissions
create policy "Members can read own submissions"
on public.submissions for select
to authenticated
using (user_id = auth.uid());

-- Officers can read all submissions
create policy "Officers can read all submissions"
on public.submissions for select
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);

-- Any authenticated user can insert a submission for themselves
create policy "Users can submit for themselves"
on public.submissions for insert
to authenticated
with check (user_id = auth.uid());

-- Officers can update any submission (status changes, marking winner)
create policy "Officers can update any submission"
on public.submissions for update
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);
```

### `votes` table

```sql
-- Officers can read all votes
create policy "Officers can read votes"
on public.votes for select
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);

-- Officers can vote
create policy "Officers can vote"
on public.votes for insert
to authenticated
with check (
  voter_id = auth.uid() and
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);

-- Officers can update their own vote
create policy "Officers can update own vote"
on public.votes for update
to authenticated
using (voter_id = auth.uid());
```

### `tasks` table

```sql
-- All authenticated users can read tasks
create policy "Authenticated users can read tasks"
on public.tasks for select
to authenticated
using (true);

-- Officers can manage all tasks
create policy "Officers can manage tasks"
on public.tasks for all
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);

-- Volunteers can update status of their assigned tasks
create policy "Volunteers can update own assigned tasks"
on public.tasks for update
to authenticated
using (assignee_id = auth.uid());
```

### `events` table

```sql
-- All authenticated users can read events
create policy "Authenticated users can read events"
on public.events for select
to authenticated
using (true);

-- Officers can manage events
create policy "Officers can manage events"
on public.events for all
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);
```

### `documents` table

```sql
-- All authenticated users can read documents
create policy "Authenticated users can read documents"
on public.documents for select
to authenticated
using (true);

-- Officers can manage documents
create policy "Officers can manage documents"
on public.documents for all
to authenticated
using (
  exists (
    select 1 from public.users
    where id = auth.uid() and role = 'officer'
  )
);
```

---

## Login Page

```tsx
// app/(auth)/login/page.tsx
'use client'

export default function LoginPage() {
  async function login(formData: FormData) {
    const supabase = createClient()
    const { error } = await supabase.auth.signInWithPassword({
      email:    formData.get('email') as string,
      password: formData.get('password') as string,
    })
    if (error) {
      // show error state
      return
    }
    redirect('/')
  }

  return (
    <form action={login}>
      <input name="email" type="email" required />
      <input name="password" type="password" required />
      <button type="submit">Sign in</button>
    </form>
  )
}
```

---

## Seeding the First Officer

After running migrations, manually create the first officer via Supabase dashboard:

1. Go to **Authentication → Users** in the Supabase dashboard
2. Click **Invite user** and enter the officer's email
3. After they accept the invite, go to **Table Editor → users**
4. Find their row and set `role` to `officer`

Alternatively, use a seed script:

```typescript
// supabase/seed.ts
const { data: authUser } = await supabase.auth.admin.createUser({
  email:    'officer@chapter.org',
  password: 'temp-password',
  email_confirm: true,
})

await supabase.from('users').update({ role: 'officer' }).eq('id', authUser.user.id)
```

---

## Checklist

- [ ] Middleware redirects unauthenticated users to `/login`
- [ ] Logged-in users are redirected away from `/login`
- [ ] `getCurrentUser()` returns role correctly
- [ ] `requireOfficer()` redirects non-officers
- [ ] All RLS policies are applied in migration
- [ ] First officer is seeded correctly
- [ ] Session cookie persists across page refreshes
- [ ] Logout clears session and redirects to `/login`