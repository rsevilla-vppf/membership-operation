# 10 — Implementation Plan

This document breaks the entire Chapter Dashboard build into sequential phases. Complete every task and testing checklist before moving to the next phase. Each phase builds on the one before — don't skip ahead.

> **How to use this file**: Work top to bottom. Check off tasks as you complete them. Run the full testing checklist at the end of each phase before proceeding. If any test fails, fix it before moving on.

---

## Phase Overview

| # | Phase | What Gets Built | Est. Duration |
|---|---|---|---|
| 1 | Project Foundation | Repo, Next.js, Supabase, env, folder structure | 1–2 days |
| 2 | Database & Schema | Migration, types, RLS policies, seed data | 1 day |
| 3 | Authentication | Login, session, middleware, role guard | 1–2 days |
| 4 | Layout & Design System | Sidebar, shared components, Tailwind, Shadcn | 1–2 days |
| 5 | Member Directory | Roster table, filters, skill matrix, add/edit member | 2–3 days |
| 6 | Command Center | KPI widgets, sprint bar, event countdown, real-time | 2 days |
| 7 | Spotlight Engine | Submissions, voting, winner flow, media kit | 3–4 days |
| 8 | Ops Pipeline | Onboarding queue, task board, docs hub | 2–3 days |
| 9 | Polish & QA | Responsiveness, empty states, error handling, performance | 2 days |
| 10 | Deployment | Vercel setup, production env, domain, monitoring | 1 day |

---

## Phase 1 — Project Foundation

Set up the development environment and project structure before writing any feature code.

### Tasks

- [ ] Create a new GitHub repository named `chapter-dashboard`
- [ ] Initialize Next.js 14 with TypeScript and App Router
  ```bash
  npx create-next-app@latest chapter-dashboard \
    --typescript --tailwind --eslint --app --src-dir=false
  ```
- [ ] Install core dependencies
  ```bash
  npm install @supabase/supabase-js @supabase/ssr
  npm install @dnd-kit/core @dnd-kit/sortable
  npm install clsx tailwind-merge class-variance-authority
  npm install lucide-react
  npm install date-fns
  ```
- [ ] Initialize Shadcn/ui
  ```bash
  npx shadcn@latest init
  ```
  Select: dark mode, CSS variables, default style
- [ ] Install initial Shadcn components
  ```bash
  npx shadcn@latest add button input select table badge \
    dialog drawer skeleton toast separator avatar
  ```
- [ ] Create the folder structure as defined in `README.md`
  - `app/(dashboard)/` with `page.tsx`, `members/`, `spotlight/`, `ops/`
  - `app/(auth)/login/`
  - `components/ui/`, `components/dashboard/`, `components/members/`, `components/spotlight/`, `components/ops/`
  - `lib/supabase/`
  - `types/`
  - `supabase/migrations/`
- [ ] Create `lib/supabase/client.ts` (browser client)
- [ ] Create `lib/supabase/server.ts` (server/RSC client)
- [ ] Create `lib/utils.ts` with `cn()` helper
  ```typescript
  import { clsx, type ClassValue } from 'clsx'
  import { twMerge } from 'tailwind-merge'
  export function cn(...inputs: ClassValue[]) {
    return twMerge(clsx(inputs))
  }
  ```
- [ ] Create `.env.local` with placeholder keys
- [ ] Add `.env.local` to `.gitignore`
- [ ] Configure `tailwind.config.ts` with custom color tokens from `08-ui-design-system.md`
- [ ] Add CSS variables to `app/globals.css` from `08-ui-design-system.md`
- [ ] Set up Inter font via `next/font/google` in `app/layout.tsx`
- [ ] Create a Supabase project at supabase.com
- [ ] Copy real Supabase URL and anon key into `.env.local`
- [ ] Verify `npm run dev` starts without errors at `localhost:3000`
- [ ] Make the initial commit and push to GitHub

---

### ✅ Phase 1 — Testing Checklist

Before proceeding to Phase 2, confirm all of the following:

- [ ] `npm run dev` runs without TypeScript or ESLint errors
- [ ] `npm run build` completes successfully
- [ ] `localhost:3000` loads a page (even a blank one)
- [ ] Tailwind classes apply correctly — add a test element with `className="text-accent-cyan"` and verify the color shows
- [ ] Shadcn `Button` component imports and renders without errors
- [ ] `.env.local` exists locally and is NOT in the GitHub repository
- [ ] Supabase project is live and reachable in the dashboard
- [ ] Folder structure matches the layout in `README.md`

---

## Phase 2 — Database & Schema

Stand up the full database before building any UI that depends on it.

### Tasks

- [ ] Install Supabase CLI
  ```bash
  npm install -g supabase
  supabase login
  supabase link --project-ref YOUR_PROJECT_REF
  ```
- [ ] Create `supabase/migrations/001_initial_schema.sql`
- [ ] Copy the full SQL from `02-database-schema.md` into the migration file
- [ ] Push the migration to your Supabase project
  ```bash
  supabase db push
  ```
- [ ] Verify all tables exist in Supabase dashboard → Table Editor:
  - [ ] `users`
  - [ ] `skills`
  - [ ] `events`
  - [ ] `tasks`
  - [ ] `submissions`
  - [ ] `votes`
  - [ ] `documents`
- [ ] Verify the `handle_new_user` trigger exists under Database → Functions
- [ ] Verify the `handle_updated_at` trigger exists on `submissions`
- [ ] Create a `supabase/migrations/002_rls_policies.sql` file
- [ ] Copy all RLS policies from `07-auth-and-roles.md` into that file
- [ ] Push the RLS migration
  ```bash
  supabase db push
  ```
- [ ] Verify RLS is enabled on all 7 tables in Supabase → Auth → Policies
- [ ] Generate TypeScript types from the live schema
  ```bash
  npx supabase gen types typescript \
    --project-id YOUR_PROJECT_REF > types/database.ts
  ```
- [ ] Verify `types/database.ts` was created and contains all table types
- [ ] Create `supabase/migrations/003_indexes.sql` with the performance indexes from `09-deployment.md`
- [ ] Push indexes migration
- [ ] Set up Supabase Storage:
  - [ ] Create `spotlight` bucket (set to public)
  - [ ] Add storage policies from `05-module-spotlight-engine.md` via SQL editor
- [ ] Seed a test officer account (via Supabase dashboard → Auth → Invite User)
- [ ] Manually set that user's `role` to `officer` in the users table

---

### ✅ Phase 2 — Testing Checklist

- [ ] All 7 tables are visible in Supabase Table Editor
- [ ] RLS is shown as "enabled" on every table in Auth → Policies
- [ ] Inserting a test row into `users` via the SQL editor works
- [ ] The `unique (submission_id, voter_id)` constraint exists on `votes` — test by trying to insert a duplicate row (it should fail)
- [ ] `types/database.ts` contains `Database` type with all tables — open the file and spot-check `users`, `skills`, `submissions`
- [ ] `spotlight` storage bucket exists and is set to public
- [ ] The seeded officer account appears in Auth → Users in Supabase dashboard

---

## Phase 3 — Authentication

Build the login flow, session management, and route protection before any feature page.

### Tasks

- [ ] Create `lib/supabase/middleware.ts` with the session middleware from `07-auth-and-roles.md`
- [ ] Create `middleware.ts` at the project root and wire it to the Supabase middleware
- [ ] Add `matcher` config to exclude `_next/static`, `_next/image`, `favicon.ico`
- [ ] Create `app/(auth)/login/page.tsx` — login form with email and password fields
- [ ] Implement `signInWithPassword` in the login form using a Server Action
- [ ] Handle and display login error states (invalid credentials)
- [ ] Create `lib/supabase/get-user.ts` — `getCurrentUser()` helper that returns the user profile with role
- [ ] Create `lib/supabase/require-role.ts` — `requireOfficer()` guard that redirects non-officers
- [ ] Add a logout button that calls `supabase.auth.signOut()` and redirects to `/login`
- [ ] Protect `app/(dashboard)/layout.tsx` — call `getCurrentUser()` and redirect to `/login` if null
- [ ] Verify the `(dashboard)` route group redirects unauthenticated users
- [ ] Verify the `(auth)` route group redirects already-logged-in users to `/`
- [ ] Style the login page — use dark background with chapter branding (AuroraBackground from Aceternity optional)
- [ ] Store the current user in a React context or pass it via layout props so child pages don't re-fetch it

---

### ✅ Phase 3 — Testing Checklist

- [ ] Visiting `localhost:3000` without a session redirects to `/login`
- [ ] Visiting `localhost:3000/login` with an active session redirects to `/`
- [ ] Logging in with valid credentials lands on `/` and shows the dashboard layout
- [ ] Logging in with wrong credentials shows an error message (not a crash)
- [ ] Refreshing the page after login keeps the session (cookie persists)
- [ ] Clicking logout clears the session and lands on `/login`
- [ ] `getCurrentUser()` returns the user object with `role` populated
- [ ] `requireOfficer()` — test by temporarily calling it on a page while logged in as a non-officer; it should redirect

---

## Phase 4 — Layout & Design System

Build the shared chrome — sidebar, navigation, page wrapper — and create the reusable UI components all modules will use.

### Tasks

- [ ] Create `app/(dashboard)/layout.tsx` with the sidebar + main content structure
- [ ] Create `components/ui/sidebar.tsx` — navigation sidebar with links to all four modules
- [ ] Add active link highlighting using `usePathname()` from `next/navigation`
- [ ] Add user avatar + name + logout button at the bottom of the sidebar
- [ ] Create `components/ui/kpi-card.tsx` — reusable metric card component
- [ ] Create `components/ui/status-badge.tsx` — Active / Inactive / Vacation badge
- [ ] Create `components/ui/skill-tag.tsx` — colored skill tag pill
- [ ] Create `components/ui/empty-state.tsx` — empty state with icon, title, description
- [ ] Create `components/ui/page-header.tsx` — page title + optional action button slot
- [ ] Verify all components render correctly in each color variant
- [ ] Test dark mode renders correctly on all shared components
- [ ] Add a collapsible sidebar for tablet viewport (hamburger toggle)
- [ ] Verify Inter font is loading from `next/font` (check Network tab — no external Google Fonts request)

---

### ✅ Phase 4 — Testing Checklist

- [ ] Sidebar renders on all four module routes
- [ ] Active link is visually highlighted on the correct route
- [ ] User name and role show correctly at the bottom of the sidebar
- [ ] `KpiCard` renders with a label, value, and optional trend
- [ ] `StatusBadge` renders in all three variants (active = green, inactive = gray, vacation = yellow)
- [ ] `SkillTag` renders with the correct color per skill type
- [ ] `EmptyState` renders with icon, title, and description
- [ ] Dark mode is consistent — no white backgrounds or unreadable text anywhere in the layout
- [ ] Sidebar collapses correctly on tablet width (768px) in browser DevTools
- [ ] No console errors or warnings from layout components

---

## Phase 5 — Member Directory

The foundation module. Build this first because every other module references the `users` table.

### Tasks

- [ ] Create `app/(dashboard)/members/page.tsx` as a Server Component
- [ ] Fetch all members with skills joined in a single Supabase query
- [ ] Pass URL search params to the query for server-side filtering
- [ ] Create `components/members/FilterBar.tsx` — Status, Role, Skill search filters
- [ ] Wire filters to URL search params using `useRouter` and `useSearchParams`
- [ ] Create `components/members/MemberTable.tsx` — data table with sortable columns
- [ ] Columns: Avatar, Name, Role, Status, Affiliation, Skills, Actions
- [ ] Create `components/members/MemberRow.tsx` — individual table row
- [ ] Add avatar display: show `avatar_url` image if available, otherwise show initials in a colored circle
- [ ] Create `components/members/SkillBadges.tsx` — skill tags displayed per row
- [ ] Create `components/members/MemberDrawer.tsx` — slide-out panel for viewing/editing a member
  - [ ] Drawer shows full member details
  - [ ] Officer-only: edit name, affiliation, role, status fields
  - [ ] Officer-only: add/remove skills
  - [ ] Save changes via Server Action
- [ ] Create `components/members/AddMemberModal.tsx` — officer-only modal
  - [ ] Fields: name, email, role, affiliation, skills (multi-select or comma-separated)
  - [ ] On submit: insert into `users`, then insert skill rows
- [ ] Implement `updateMemberStatus()` Server Action
  - [ ] Sets `approved_at` when status changes to `active`
  - [ ] Generates and stores `onboarding_link`
- [ ] Show `EmptyState` when filters return no results
- [ ] Show skeleton loader while data is loading
- [ ] Add `requireOfficer()` guard to the Add/Edit/Delete actions (not to the page itself)
- [ ] Apply role-based visibility: hide action buttons from non-officers

---

### ✅ Phase 5 — Testing Checklist

- [ ] Member list loads and displays all users with their skills
- [ ] Filtering by Status returns only members with that status
- [ ] Filtering by Role returns only members with that role
- [ ] Skill search for "UI/UX" returns all members tagged with that skill
- [ ] Combining multiple filters works correctly (e.g. Active + Frontend)
- [ ] Clearing all filters shows the full list again
- [ ] Member drawer opens on row click and shows correct data
- [ ] Editing a member's name and saving reflects the change on the table without a full page reload
- [ ] Adding a new member via the modal appears in the table
- [ ] Changing status to `active` sets `approved_at` in the database (verify in Supabase Table Editor)
- [ ] Skill tags show the correct colors per skill category
- [ ] Empty state shows when no members match the filter
- [ ] A non-officer sees no Add/Edit buttons (test by logging in as a volunteer)
- [ ] No SQL errors in Supabase logs when filters are applied

---

## Phase 6 — Command Center

Build the dashboard home. By this point the Members table is populated, so KPI widgets will show real data.

### Tasks

- [ ] Create `app/(dashboard)/page.tsx` as a Server Component
  - [ ] Fetch initial KPI data server-side (total count, active count, monthly growth)
  - [ ] Fetch next upcoming event
  - [ ] Fetch task counts
- [ ] Create `components/dashboard/KpiGrid.tsx` — 4-column grid wrapper
- [ ] Create `components/dashboard/KpiCard.tsx` — metric card with label, value, optional trend
- [ ] Implement **Total Volunteers** widget query
- [ ] Implement **Active Members** widget query
- [ ] Implement **Monthly Growth Rate** widget — compare `approved_at` this month vs last month
- [ ] Create `components/dashboard/EventCountdown.tsx`
  - [ ] Fetch nearest future event from `events` table
  - [ ] Display days / hours / minutes / seconds with `setInterval` refresh every second
  - [ ] Show "No upcoming events" if `events` table is empty
- [ ] Create `components/dashboard/SprintProgressBar.tsx`
  - [ ] Calculate `done / total` from `tasks` table
  - [ ] Animate the bar fill on mount
  - [ ] Show `N/M tasks completed` label
- [ ] Attach real-time listeners on the `users` table — re-fetch counts on any change
- [ ] Attach real-time listener on the `tasks` table — re-fetch sprint progress on any change
- [ ] Clean up all Supabase channel subscriptions on component unmount
- [ ] Apply count-up animation to KPI numbers on first load
- [ ] Apply role-based widget visibility (hide growth rate from volunteers)
- [ ] Add skeleton loaders for all widgets while server data loads

---

### ✅ Phase 6 — Testing Checklist

- [ ] All 4 KPI widgets display numbers from the database (not hardcoded)
- [ ] Monthly growth rate is `0%` if both months have the same count, positive if this month has more
- [ ] Event countdown counts down live — watch it tick for at least 5 seconds
- [ ] Sprint bar shows the correct `done/total` ratio
- [ ] Open a second browser tab → change a member's status in the Directory → the Command Center KPI updates automatically without refreshing
- [ ] Open a second tab → mark a task as done in Ops → the sprint bar updates automatically
- [ ] A volunteer account cannot see the Monthly Growth Rate widget
- [ ] Skeleton loaders appear briefly before data arrives (test by throttling the network in DevTools)
- [ ] No memory leaks — open DevTools Performance tab, navigate away and back repeatedly, confirm no accumulating subscriptions
- [ ] `events` table empty → EventCountdown shows the "No upcoming events" state

---

## Phase 7 — Spotlight Engine

The most complex module. Build in order: submission form → review panel → voting → winner flow → media kit.

### Tasks

#### Submission Form
- [ ] Create `app/(dashboard)/spotlight/page.tsx` — renders MemberView or OfficerView based on role
- [ ] Create `components/spotlight/SubmissionForm.tsx`
  - [ ] Fields: project name, description, GitHub URL, screenshot upload
  - [ ] File input accepts JPG and PNG only, max 5MB — validate client-side
  - [ ] On submit: upload screenshot to Supabase Storage `spotlight` bucket
  - [ ] Store the public URL in `screenshot_url`
  - [ ] Insert submission row with `status = 'submitted'` and current `month_cycle`
  - [ ] Show success toast on completion
  - [ ] Show error toast if upload or insert fails
- [ ] Create `components/spotlight/MySubmissions.tsx`
  - [ ] List the current user's submissions for the current month
  - [ ] Show status badge (draft / submitted / under review / winner)

#### Officer Review Panel
- [ ] Create `components/spotlight/ReviewPanel.tsx`
  - [ ] Fetch all submissions for current `month_cycle` with status `submitted` or higher
  - [ ] Join with `users` and `votes` tables
  - [ ] Display as a card grid
- [ ] Create `components/spotlight/SubmissionCard.tsx`
  - [ ] Show screenshot (if uploaded), project name, member name, description, GitHub link
  - [ ] Show average score and vote count
  - [ ] Show voting controls for officers

#### Voting
- [ ] Create `components/spotlight/VoteControl.tsx`
  - [ ] 1–5 star or numbered score selector
  - [ ] Disable if the officer has already voted (check `votes` for current user + submission)
  - [ ] On vote: upsert into `votes` table
  - [ ] Update average score display immediately (optimistic UI or re-fetch)
- [ ] Prevent self-voting — hide vote controls on own submission

#### Winner Flow
- [ ] Add "Mark as Winner" button to `SubmissionCard.tsx` (officers only)
- [ ] `markAsWinner()` Server Action:
  - [ ] Set previous winner for this `month_cycle` back to `submitted`
  - [ ] Set selected submission to `winner`
- [ ] Create `components/spotlight/WinnerBanner.tsx`
  - [ ] Shown at the top of the review panel if a winner exists for the current month
  - [ ] Displays winner name, project, and score

#### Media Kit
- [ ] Create `app/(dashboard)/spotlight/[id]/print/page.tsx`
  - [ ] Fetch submission + user details
  - [ ] Render a print-friendly layout: name, affiliation, project name, description, screenshot, GitHub link
  - [ ] Add `@media print` CSS to hide nav and non-content elements
- [ ] Create `components/spotlight/MediaKitExporter.tsx`
  - [ ] Button that opens `/spotlight/[id]/print` in a new tab
  - [ ] Visible only to officers on winning submissions

#### Archive
- [ ] Create `components/spotlight/MonthSelector.tsx`
  - [ ] Dropdown listing all months that have at least one submission
  - [ ] Selecting a month filters the review panel to that `month_cycle`

---

### ✅ Phase 7 — Testing Checklist

- [ ] A volunteer can submit a project with all fields filled
- [ ] A volunteer can submit without a screenshot (screenshot is optional)
- [ ] Uploading a screenshot saves to Supabase Storage and the URL is stored in the DB
- [ ] File over 5MB is rejected with a validation message before upload
- [ ] The submission appears in the officer review panel immediately after submission
- [ ] An officer can score a submission 1–5
- [ ] Scoring the same submission twice updates the score (doesn't create a duplicate)
- [ ] A member cannot vote on their own submission (vote control is hidden)
- [ ] Average score and vote count are accurate — verify against raw `votes` rows in Supabase
- [ ] "Mark as Winner" updates that submission's status in the database
- [ ] Marking a new winner removes the previous winner's `winner` status for that month
- [ ] The winner banner appears at the top of the review panel for the current month
- [ ] The print page renders correctly with all winner details — test `window.print()` in the browser
- [ ] Media Kit export button is only visible to officers
- [ ] Month selector shows past months and filters submissions correctly
- [ ] A non-officer cannot access the review panel (server-side role check)

---

## Phase 8 — Ops Pipeline

Build in order: onboarding queue → task board → docs hub → welcome page.

### Tasks

#### Onboarding Queue
- [ ] Create `app/(dashboard)/ops/page.tsx` with three sections: queue, task board, docs hub
- [ ] Create `components/ops/OnboardingQueue.tsx`
  - [ ] Fetch all users with `status = 'inactive'` ordered by `created_at`
  - [ ] Show name, email, affiliation, skills, and join date
- [ ] Create `components/ops/VolunteerCard.tsx`
  - [ ] Display volunteer details
  - [ ] Officer-only "Approve" button
- [ ] `approveVolunteer()` Server Action:
  - [ ] Set `status = 'active'`, `approved_at = now()`
  - [ ] Generate onboarding link with `generateOnboardingLink(userId)`
  - [ ] Store link in `onboarding_link` column
  - [ ] Remove the approved volunteer from the queue immediately (optimistic update)
- [ ] Add `generateOnboardingLink()` utility to `lib/utils.ts`

#### Task Board
- [ ] Create `components/ops/TaskBoard.tsx` — three-column layout
- [ ] Create `components/ops/TaskColumn.tsx` — single column (To Do / In Progress / Done)
- [ ] Create `components/ops/TaskCard.tsx`
  - [ ] Show task name, description, due date, assignee avatar + name
  - [ ] Highlight overdue tasks (due date < today) with a red border or badge
- [ ] Add drag-and-drop between columns using `@dnd-kit/core`
  - [ ] `DndContext` wraps the board
  - [ ] Each column is a `useDroppable` zone
  - [ ] Each task card is a `useDraggable` element
  - [ ] On drop: call `updateTaskStatus()` Server Action
- [ ] Create `components/ops/CreateTaskModal.tsx` (officers only)
  - [ ] Fields: task name, description, due date, assignee (dropdown of active members)
  - [ ] On submit: insert into `tasks` table
- [ ] Attach real-time listener on `tasks` table — task board updates when anyone changes a task

#### Docs Hub
- [ ] Create `components/ops/DocsHub.tsx`
  - [ ] Fetch all documents ordered by category then date
  - [ ] Group documents by category (SOP / Agenda / Guideline / Template)
  - [ ] Search input that filters documents by title client-side
- [ ] Create `components/ops/DocCard.tsx`
  - [ ] Show title, category badge, sub-committee tag, uploader name, date
  - [ ] External link button that opens `url` in a new tab
  - [ ] Officer-only delete button
- [ ] Create `components/ops/UploadDocModal.tsx` (officers only)
  - [ ] Fields: title, URL (Google Drive or direct link), category, sub-committee (optional)
  - [ ] On submit: insert into `documents` table

#### Welcome Page
- [ ] Create `app/welcome/page.tsx`
  - [ ] Decode the `?t=` token from the URL to get the user ID
  - [ ] Fetch the user's name from Supabase
  - [ ] Display a personalized greeting
  - [ ] Show chapter overview, links to Discord/group chats, and a link to complete their profile
  - [ ] Add a "Go to Dashboard" button that redirects to `/`

---

### ✅ Phase 8 — Testing Checklist

- [ ] Onboarding queue lists all inactive volunteers
- [ ] Approving a volunteer removes them from the queue and sets their status to `active` in the DB
- [ ] `onboarding_link` is saved on the approved volunteer's row (check in Supabase Table Editor)
- [ ] The welcome page URL from `onboarding_link` loads and shows the correct volunteer's name
- [ ] Task board renders all three columns with correct tasks in each
- [ ] Dragging a task to a different column saves the new status to the database
- [ ] Overdue tasks (due date in the past) are visually highlighted
- [ ] Creating a task via the modal adds it to the "To Do" column immediately
- [ ] Assigning a task to a member shows their avatar on the task card
- [ ] Task board updates in real-time when another user moves a task (test in two browser tabs)
- [ ] Docs hub lists all documents grouped by category
- [ ] Uploading a document via the modal adds it to the list
- [ ] External link button opens the document URL in a new tab
- [ ] Docs search filters by title correctly
- [ ] A non-officer cannot see the Approve button, Create Task button, or Upload Document button

---

## Phase 9 — Polish & QA

Harden the app before deployment. No new features — only quality improvements.

### Tasks

#### Responsiveness
- [ ] Test every page at 1280px (desktop), 768px (tablet), 375px (mobile)
- [ ] Sidebar collapses at 768px — verify hamburger toggle works
- [ ] Member table: reduce visible columns on mobile (name + status only; rest in drawer)
- [ ] KPI grid: 2-column on tablet, 1-column on mobile
- [ ] Task board: horizontal scroll on mobile (do not stack columns)
- [ ] Spotlight cards: single column on mobile

#### Error Handling
- [ ] Add a global error boundary in `app/error.tsx`
- [ ] Add `app/not-found.tsx` for 404 routes
- [ ] All Server Actions have try/catch blocks — surface errors via toast, not console
- [ ] Network failure on a fetch: show an error state component, not a crash
- [ ] Supabase Storage upload failure: show a specific error message to the user
- [ ] Form validation: all required fields have client-side validation before submission
- [ ] Empty states on every list that can be empty: member table, task columns, docs hub, spotlight submissions

#### Loading States
- [ ] Skeleton loaders on all pages with server-fetched data
- [ ] Button loading state (spinner) during Server Action submission
- [ ] Optimistic UI on task status change — move the card immediately, revert if the server action fails

#### Accessibility
- [ ] All interactive elements are keyboard-navigable (Tab, Enter, Escape)
- [ ] All icon-only buttons have `aria-label`
- [ ] Color is never the sole indicator of meaning (status badges use both color AND a text label)
- [ ] Run axe DevTools or Lighthouse accessibility audit — resolve all critical issues
- [ ] Modal focus trap: when a dialog is open, Tab stays within it

#### Performance
- [ ] Run Lighthouse on the Command Center — target Performance score ≥ 80
- [ ] Verify `next/image` is used for all member avatars and spotlight screenshots
- [ ] Check bundle size with `npm run build` — no unexpected large dependencies
- [ ] Confirm no N+1 queries — skills are fetched in the same query as users (not in a loop)

---

### ✅ Phase 9 — Testing Checklist

- [ ] All four module pages render correctly at 375px mobile width
- [ ] Sidebar collapses and expands correctly at 768px
- [ ] Navigating to a non-existent route shows the custom 404 page
- [ ] Triggering a Server Action with the network disconnected shows an error toast, not a blank screen
- [ ] Every form with required fields cannot be submitted empty — validation messages appear
- [ ] Every list page has an empty state when its data is empty
- [ ] Lighthouse Performance score on Command Center is ≥ 80
- [ ] Lighthouse Accessibility score is ≥ 90
- [ ] Keyboard-only navigation can reach every interactive element on every page
- [ ] No `<img>` tags — all images use `<Image>` from `next/image`
- [ ] `npm run build` has zero TypeScript errors and zero ESLint errors

---

## Phase 10 — Deployment

Ship to production following the full guide in `09-deployment.md`.

### Tasks

- [ ] Create a production Supabase project (separate from your dev project)
- [ ] Run all migrations on the production Supabase project
  ```bash
  supabase link --project-ref PRODUCTION_PROJECT_REF
  supabase db push
  ```
- [ ] Verify all tables and RLS policies exist in the production project
- [ ] Set up the `spotlight` storage bucket in the production Supabase project
- [ ] Import the project into Vercel — connect to the GitHub repository
- [ ] Add all four production environment variables in Vercel:
  - [ ] `NEXT_PUBLIC_SUPABASE_URL`
  - [ ] `NEXT_PUBLIC_SUPABASE_ANON_KEY`
  - [ ] `SUPABASE_SERVICE_ROLE_KEY`
  - [ ] `NEXT_PUBLIC_APP_URL`
- [ ] Trigger first production deploy from Vercel dashboard
- [ ] Verify the production build completes without errors
- [ ] Seed the first officer account in the production Supabase project
- [ ] Log in to the production URL as the officer and verify access
- [ ] Add database indexes on the production DB (from `09-deployment.md`)
- [ ] Configure a custom domain in Vercel (if applicable)
- [ ] Update `NEXT_PUBLIC_APP_URL` to the custom domain after it's live
- [ ] Verify onboarding links use the correct production domain
- [ ] Enable Vercel Analytics in the project dashboard
- [ ] Set up Supabase email templates (Auth → Email Templates) for invite and magic link emails
- [ ] Do a full walkthrough of every module on production as an officer
- [ ] Do a full walkthrough of every module on production as a volunteer (create a test volunteer account)

---

### ✅ Phase 10 — Final Production Checklist

- [ ] Production URL loads the login page for unauthenticated visitors
- [ ] Logging in as officer on production works
- [ ] All four modules load with real data on production
- [ ] Member Directory filter + skill search works on production
- [ ] Creating an event on production appears in the Command Center countdown
- [ ] Submitting a spotlight project on production uploads the screenshot to the production Storage bucket
- [ ] Voting on a submission works on production
- [ ] Task board drag-and-drop works on production
- [ ] Approving a volunteer generates an onboarding link with the production domain
- [ ] The welcome page loads correctly using the production onboarding link
- [ ] `SUPABASE_SERVICE_ROLE_KEY` is NOT visible anywhere in the browser (check DevTools → Sources)
- [ ] No production `.env` keys are in the GitHub repository
- [ ] Lighthouse audit on production Command Center: Performance ≥ 80, Accessibility ≥ 90
- [ ] Real-time updates work on production (test with two browser sessions)
- [ ] Custom domain resolves correctly and has a valid SSL certificate

---

## Post-Launch Backlog

Features to consider after the initial launch is stable:

- [ ] Email notifications when a volunteer is approved (Supabase Edge Functions + Resend)
- [ ] Slack webhook — post to chapter server when a spotlight winner is chosen
- [ ] Export member roster to CSV
- [ ] Dark/light mode toggle for volunteers who prefer light mode
- [ ] Member profile page with full skill history and past spotlight submissions
- [ ] Recurring tasks (e.g. weekly standup reminder auto-created every Monday)
- [ ] Document version history — track when SOPs are updated
- [ ] Analytics page — volunteer growth over time, event attendance charts
- [ ] Mobile app (React Native or PWA) for on-the-go officer actions