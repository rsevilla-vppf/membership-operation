# 09 — Deployment Guide

This guide covers deploying the Chapter Dashboard to production using Vercel (frontend) and Supabase (backend/database).

---

## Overview

| Service | Role | Free Tier |
|---|---|---|
| Vercel | Hosts the Next.js application | Yes — generous hobby plan |
| Supabase | Database, Auth, Storage, Realtime | Yes — 2 projects, 500MB DB |
| GitHub | Source control + CI trigger | Yes |

The deployment flow is:
```
Push to main branch on GitHub
→ Vercel detects change
→ Builds Next.js app
→ Deploys to production URL
→ Supabase migrations (manual or via CI)
```

---

## Step 1: Supabase Project Setup

1. Go to [supabase.com](https://supabase.com) and create a new project.
2. Note your project details — you'll need these for environment variables:
   - **Project URL**: `https://xxxxxxxxxxxx.supabase.co`
   - **Anon Key**: public key for client-side use
   - **Service Role Key**: secret key — never expose in the browser

3. Run the database migration:
   ```bash
   # Install Supabase CLI if you haven't
   npm install -g supabase

   # Login
   supabase login

   # Link to your project
   supabase link --project-ref YOUR_PROJECT_REF

   # Push the migration
   supabase db push
   ```

4. Verify all tables were created in the **Table Editor** in the Supabase dashboard.

5. Set up Supabase Storage:
   - Go to **Storage** in the dashboard
   - Create a bucket named `spotlight`
   - Set it to public
   - The storage policies are in `02-database-schema.md` — add them via the SQL editor

---

## Step 2: GitHub Repository

1. Create a new GitHub repository.
2. Push your local code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_ORG/chapter-dashboard.git
   git push -u origin main
   ```

3. Add a `.gitignore` if not already present:
   ```
   .env.local
   .env*.local
   node_modules/
   .next/
   .vercel/
   ```

---

## Step 3: Vercel Deployment

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New Project** and import your GitHub repository.
3. Vercel auto-detects Next.js — accept the default build settings:
   - Framework: **Next.js**
   - Build command: `npm run build`
   - Output directory: `.next`

4. Add environment variables in the Vercel dashboard under **Settings → Environment Variables**:

   | Variable | Value | Environment |
   |---|---|---|
   | `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL | All |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your anon key | All |
   | `SUPABASE_SERVICE_ROLE_KEY` | Your service role key | Production, Preview |
   | `NEXT_PUBLIC_APP_URL` | `https://your-domain.vercel.app` | Production |

5. Click **Deploy**. Vercel builds and deploys — first deploy takes ~2 minutes.

---

## Step 4: Custom Domain (Optional)

1. In Vercel: **Settings → Domains → Add Domain**
2. Enter your custom domain (e.g. `dashboard.yourchapter.org`)
3. Add the DNS records Vercel provides to your domain registrar
4. Update `NEXT_PUBLIC_APP_URL` environment variable to your custom domain

---

## Step 5: Seed the First Officer

After deployment, create the first officer account:

1. In Supabase dashboard → **Authentication → Users → Invite user**
2. Enter the chapter lead's email
3. They receive an invite email and set a password
4. In **Table Editor → users**, find their row and set `role = 'officer'`

Now that officer can log in and begin adding other members.

---

## Environment Parity

Run three Vercel environments to match common development flows:

| Vercel Environment | Branch | Supabase Project |
|---|---|---|
| Production | `main` | Production Supabase project |
| Preview | `develop` / PRs | Staging Supabase project (separate) |
| Development | Local | Local Supabase (see below) |

### Running Supabase Locally

```bash
# Start a local Supabase instance (requires Docker)
supabase start

# This gives you a local DB + Auth + Studio at localhost:54323
# Local URL and keys are shown after the command
```

Update `.env.local` with local Supabase credentials:
```env
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-local-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-local-service-role-key
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## Database Migrations in Production

Never edit the production database schema manually. Always use migration files.

```bash
# Create a new migration
supabase migration new add_events_table

# Edit the generated file in supabase/migrations/
# Then push to production
supabase db push
```

After schema changes, regenerate TypeScript types:
```bash
npx supabase gen types typescript --project-id YOUR_PROJECT_REF > types/database.ts
```

---

## Monitoring & Observability

### Vercel

- **Deployments tab**: see build logs and deployment history
- **Analytics**: page load times, Web Vitals (enable in Vercel dashboard)
- **Logs**: real-time function logs for Server Actions and API routes

### Supabase

- **Database → Query Performance**: identify slow queries
- **Authentication → Logs**: see login events, failed auth attempts
- **Storage → Usage**: monitor screenshot upload sizes
- **Realtime → Inspector**: verify WebSocket connections are established

---

## Performance Checklist

- [ ] Images: use `next/image` for all member avatars and screenshots
- [ ] Fonts: use `next/font` (already in design system setup)
- [ ] Server Components: ensure data-heavy pages use RSC for initial fetch
- [ ] Database: add indexes on frequently filtered columns

### Recommended Indexes

Add these to your migration or via Supabase SQL editor:

```sql
-- Most common queries
create index idx_users_status on public.users(status);
create index idx_users_role on public.users(role);
create index idx_skills_skill_name on public.skills(skill_name);
create index idx_submissions_month_cycle on public.submissions(month_cycle);
create index idx_submissions_status on public.submissions(status);
create index idx_tasks_status on public.tasks(status);
```

---

## Security Checklist

- [ ] `SUPABASE_SERVICE_ROLE_KEY` is never in a `NEXT_PUBLIC_` variable
- [ ] RLS is enabled on all tables (verify in Supabase → Auth → Policies)
- [ ] No sensitive data is logged in server actions
- [ ] Supabase Storage bucket policies restrict uploads to authenticated users
- [ ] `.env.local` is in `.gitignore` and never committed

---

## Updating the App

Standard deploy flow after the initial setup:

```bash
# Make changes locally
git add .
git commit -m "feat: add skill search to directory"
git push origin main

# Vercel auto-deploys from main
# If there are DB changes, also run:
supabase db push
```

---

## Rollback

If a deployment breaks production:

1. In Vercel dashboard → **Deployments** → find the last working deploy → **Redeploy**
2. If the DB migration also needs rollback, write a reverse migration file and push it

---

## Checklist

- [ ] Supabase project created and migration applied
- [ ] Storage bucket `spotlight` created with correct policies
- [ ] GitHub repository set up with `.gitignore`
- [ ] Vercel project connected to GitHub repo
- [ ] All four environment variables set in Vercel
- [ ] First officer account created and role set
- [ ] Local dev environment working with local Supabase
- [ ] Database indexes applied
- [ ] Security checklist complete
- [ ] Custom domain configured (if applicable)