# 06 — Module: Ops Pipeline

The Ops Pipeline (`/ops`) handles the operational backbone of the chapter: volunteer onboarding automation, the task board that feeds the Command Center sprint bar, and a centralized docs hub for SOPs and committee resources.

---

## What It Does

- Generates a personalized onboarding link when a volunteer is approved
- Provides a Kanban-style task board for sprint management
- Centralized docs hub for SOPs, meeting agendas, and guidelines
- Officers manage everything; volunteers have read-only access to docs

---

## Page Structure

```
app/(dashboard)/ops/page.tsx
├── OnboardingQueue         — pending volunteers awaiting approval
├── TaskBoard               — Kanban columns: To Do / In Progress / Done
└── DocsHub                 — searchable document library
```

---

## Onboarding Queue

### How Approval Works

When an officer changes a volunteer's status to `active` in the Member Directory, two things happen automatically:

1. `approved_at` timestamp is recorded
2. A unique onboarding link is generated and stored on the user record

The Ops Pipeline exposes an **Onboarding Queue** that lists users with `status = 'inactive'` so officers can review and approve them from a dedicated view.

```typescript
const { data: pendingVolunteers } = await supabase
  .from('users')
  .select('id, name, email, affiliation, created_at, skills ( skill_name )')
  .eq('status', 'inactive')
  .order('created_at', { ascending: true })
```

### Generating an Onboarding Link

The onboarding link is a unique URL pointing to a welcome page pre-filled with the volunteer's name and chapter resources. Keep it simple in v1 — a static route with the user's ID as a query param.

```typescript
// lib/utils.ts
export function generateOnboardingLink(userId: string): string {
  const baseUrl = process.env.NEXT_PUBLIC_APP_URL
  const token = Buffer.from(userId).toString('base64url')
  return `${baseUrl}/welcome?t=${token}`
}
```

For v2, consider sending this link via email using Supabase Edge Functions + Resend or Nodemailer.

### Approving a Volunteer

```typescript
// Server Action
async function approveVolunteer(userId: string) {
  'use server'
  const link = generateOnboardingLink(userId)

  await supabase
    .from('users')
    .update({
      status:           'active',
      approved_at:      new Date().toISOString(),
      onboarding_link:  link,
    })
    .eq('id', userId)

  // v2: trigger email here via Supabase Edge Function or API route
}
```

---

## Task Board

A three-column Kanban board. Tasks are created by officers, assigned to members, and their completion status feeds the sprint progress bar on the Command Center.

### Fetching Tasks

```typescript
const { data: tasks } = await supabase
  .from('tasks')
  .select(`
    id, task_name, description, status, due_date,
    assignee:users!assignee_id ( id, name, avatar_url ),
    creator:users!created_by ( id, name )
  `)
  .order('due_date', { ascending: true, nullsFirst: false })
```

### Columns

| Column | Status Value | Description |
|---|---|---|
| To Do | `todo` | Not started |
| In Progress | `in_progress` | Actively being worked on |
| Done | `done` | Completed — counts toward sprint % |

### Moving a Task

```typescript
async function updateTaskStatus(taskId: string, newStatus: string) {
  'use server'
  await supabase
    .from('tasks')
    .update({ status: newStatus })
    .eq('id', taskId)
}
```

For drag-and-drop between columns, use `@dnd-kit/core` — it's accessible and works well with Next.js without a heavy library.

### Creating a Task

Officers only. Form fields: task name, description, due date, assignee (dropdown from active members).

```typescript
async function createTask(formData: FormData) {
  'use server'
  const session = await getSession()

  await supabase.from('tasks').insert({
    task_name:   formData.get('task_name') as string,
    description: formData.get('description') as string,
    due_date:    formData.get('due_date') as string,
    assignee_id: formData.get('assignee_id') as string || null,
    status:      'todo',
    created_by:  session.user.id,
  })
}
```

### Due Date Indicators

Highlight overdue tasks in the board:

```typescript
const isOverdue = (dueDate: string | null) =>
  dueDate ? new Date(dueDate) < new Date() : false
```

Apply `border-destructive text-destructive` to overdue task cards.

---

## Docs Hub

A searchable library of chapter documents — SOPs, meeting agendas, volunteer guides, templates.

### Fetching Documents

```typescript
const { data: docs } = await supabase
  .from('documents')
  .select(`
    id, title, url, category, sub_committee, created_at,
    uploader:users!uploaded_by ( name )
  `)
  .order('category')
  .order('created_at', { ascending: false })
```

### Filtering by Category

```typescript
const category = searchParams.category  // 'SOP' | 'agenda' | 'guideline' | 'template'

let query = supabase.from('documents').select('...')
if (category) query = query.eq('category', category)
```

### Uploading a Document

Officers can add a document by pasting a Google Drive link or uploading directly to Supabase Storage.

```typescript
async function uploadDocument(formData: FormData) {
  'use server'
  const session = await getSession()

  await supabase.from('documents').insert({
    title:         formData.get('title') as string,
    url:           formData.get('url') as string,
    category:      formData.get('category') as string,
    sub_committee: formData.get('sub_committee') as string || null,
    uploaded_by:   session.user.id,
  })
}
```

### Document Card

Each document displays:
- Title and category badge
- Sub-committee label (if set)
- Uploaded by + date
- External link button (opens the URL in a new tab)

---

## Welcome Page

A public-facing (or lightly authenticated) page for new volunteers.

```
app/welcome/page.tsx   — receives ?t= token, decodes userId, greets the volunteer
```

Content for v1:
- Personalized greeting with the volunteer's name
- Chapter overview and mission
- Links to Discord / Slack / group chats
- Link to the Member Directory to complete their profile

---

## Component File Locations

```
components/ops/
├── OnboardingQueue.tsx    — list of inactive volunteers + approve button
├── VolunteerCard.tsx      — card showing volunteer info + skills + approve action
├── TaskBoard.tsx          — three-column Kanban layout
├── TaskColumn.tsx         — single column with drop zone
├── TaskCard.tsx           — individual task card with due date + assignee
├── CreateTaskModal.tsx    — form to add a new task
├── DocsHub.tsx            — document library with category tabs
├── DocCard.tsx            — single document card
└── UploadDocModal.tsx     — form to add a document link
```

---

## Role Permissions

| Action | Officer | Volunteer |
|---|---|---|
| View onboarding queue | ✅ | ❌ |
| Approve volunteer | ✅ | ❌ |
| View task board | ✅ | ✅ |
| Create task | ✅ | ❌ |
| Move task status | ✅ | own tasks only |
| View docs hub | ✅ | ✅ |
| Upload document | ✅ | ❌ |
| Delete document | ✅ | ❌ |

---

## V2 Ideas

- Email notification via Supabase Edge Function + Resend when a volunteer is approved
- Slack webhook integration to post a message to the chapter server when a task is marked Done
- Recurring tasks (weekly standups, monthly spotlight reminder)
- Document versioning — track when an SOP was last updated

---

## Checklist

- [ ] Onboarding queue lists inactive volunteers correctly
- [ ] Approve action sets status, approved_at, and onboarding_link
- [ ] Task board renders all three columns
- [ ] Tasks can be moved between columns (drag-and-drop or button)
- [ ] Sprint % on Command Center updates when tasks change
- [ ] Overdue tasks are visually highlighted
- [ ] Create task form assigns to a real member
- [ ] Docs hub lists documents filtered by category
- [ ] Upload document form inserts correctly
- [ ] Welcome page decodes token and shows personalized greeting