# 05 — Module: Spotlight Engine

The Spotlight Engine (`/spotlight`) manages the Monthly Spotlight Initiative end-to-end — from member submission through officer review, voting, and media kit export.

---

## What It Does

- Members submit projects via a structured form (description, GitHub link, screenshot)
- Officers review submissions through an admin panel
- Officers vote on submissions with a 1–5 score
- System prevents duplicate votes at the database level
- Winner's details can be exported as a media kit for the Marketing committee

---

## Page Structure

```
app/(dashboard)/spotlight/
├── page.tsx                  — main view, splits on role
│   ├── MemberView            — submission form + my submissions list
│   └── OfficerView           — full submission table + voting + export
├── submit/page.tsx           — submission form (full page on mobile)
└── [id]/page.tsx             — individual submission detail
```

---

## Submission Workflow

```
Draft → Submitted → Under Review → Winner
         ↑ member    ↑ officer      ↑ officer
         submits     moves it       marks it
```

The `status` field on `submissions` drives the entire workflow. Status transitions are validated server-side — a volunteer cannot set their submission to `winner`.

---

## Submission Form

Members fill this out to enter the spotlight. File upload goes to Supabase Storage.

```typescript
// Server Action: createSubmission
async function createSubmission(formData: FormData) {
  'use server'

  const session = await getSession()
  const userId = session.user.id

  // Upload screenshot to Supabase Storage
  const screenshot = formData.get('screenshot') as File
  let screenshotUrl: string | null = null

  if (screenshot?.size > 0) {
    const path = `screenshots/${userId}/${Date.now()}-${screenshot.name}`
    const { data: upload } = await supabase.storage
      .from('spotlight')
      .upload(path, screenshot)
    screenshotUrl = supabase.storage.from('spotlight').getPublicUrl(upload!.path).data.publicUrl
  }

  // Current month cycle (first day of month)
  const monthCycle = new Date()
  monthCycle.setDate(1)
  monthCycle.setHours(0, 0, 0, 0)

  await supabase.from('submissions').insert({
    user_id:        userId,
    project_name:   formData.get('project_name') as string,
    description:    formData.get('description') as string,
    github_url:     formData.get('github_url') as string,
    screenshot_url: screenshotUrl,
    status:         'submitted',
    month_cycle:    monthCycle.toISOString().split('T')[0],
  })
}
```

**Form fields:**
- Project name (text, required)
- Description (textarea, required, max 500 chars)
- GitHub URL (url input, optional)
- Screenshot (file upload, JPG/PNG, max 5MB)

---

## Officer Review Panel

Officers see all submissions for the current month cycle in a side-by-side card grid.

```typescript
// Fetch all submitted/under_review submissions for current month
const currentMonth = new Date()
currentMonth.setDate(1)

const { data: submissions } = await supabase
  .from('submissions')
  .select(`
    id, project_name, description, github_url, screenshot_url, status, user_id,
    users ( name, affiliation, avatar_url ),
    votes ( score, voter_id )
  `)
  .in('status', ['submitted', 'under_review', 'winner'])
  .eq('month_cycle', currentMonth.toISOString().split('T')[0])
  .order('created_at', { ascending: false })
```

---

## Voting Logic

Officers score each submission 1–5. The unique constraint on `(submission_id, voter_id)` prevents double-voting at DB level. On the frontend, disable the vote button if the officer has already voted.

```typescript
async function castVote(submissionId: string, score: number) {
  'use server'
  const session = await getSession()

  // upsert allows changing your vote; insert would block it
  await supabase.from('votes').upsert({
    submission_id: submissionId,
    voter_id:      session.user.id,
    score,
  }, { onConflict: 'submission_id,voter_id' })
}
```

Display average score and vote count on each submission card:

```typescript
const avgScore = (votes: Vote[]) =>
  votes.length > 0
    ? (votes.reduce((sum, v) => sum + v.score, 0) / votes.length).toFixed(1)
    : '—'
```

---

## Marking a Winner

Only officers can move a submission to `winner` status.

```typescript
async function markAsWinner(submissionId: string) {
  'use server'
  // Optionally: reset any previous winner for this month first
  await supabase
    .from('submissions')
    .update({ status: 'submitted' })
    .eq('month_cycle', currentMonth)
    .eq('status', 'winner')

  await supabase
    .from('submissions')
    .update({ status: 'winner' })
    .eq('id', submissionId)
}
```

---

## Media Kit Exporter

When a winner is selected, a "Generate Media Kit" button assembles the winner's details into a downloadable format for the Marketing committee.

The simplest v1 approach: generate a printable HTML page (or JSON payload) that the Marketing team can use.

```typescript
// components/spotlight/MediaKitExporter.tsx
async function generateMediaKit(submissionId: string) {
  const { data } = await supabase
    .from('submissions')
    .select(`
      project_name, description, github_url, screenshot_url,
      users ( name, affiliation, avatar_url )
    `)
    .eq('id', submissionId)
    .single()

  // Option A: Open a new tab with a print-friendly layout at /spotlight/[id]/print
  // Option B: Build a JSON object and POST to a /api/media-kit route
  //           that returns a downloadable HTML or PDF
  window.open(`/spotlight/${submissionId}/print`, '_blank')
}
```

The `/spotlight/[id]/print` route renders a clean, poster-style layout with no nav — just the winner's photo, name, project name, description, and a QR code to their GitHub.

---

## Monthly Archive

Past months are accessible via a month selector. Filter by `month_cycle` to view historical spotlights.

```typescript
const { data: archive } = await supabase
  .from('submissions')
  .select('month_cycle')
  .eq('status', 'winner')
  .order('month_cycle', { ascending: false })

// Unique months for the archive dropdown
const months = [...new Set(archive?.map(s => s.month_cycle))]
```

---

## Component File Locations

```
components/spotlight/
├── SubmissionForm.tsx       — member submission form
├── SubmissionCard.tsx       — card showing project + score + vote controls
├── VoteControl.tsx          — 1-5 star/score input for officers
├── ReviewPanel.tsx          — officer's full submission grid
├── WinnerBanner.tsx         — highlighted winner display
├── MediaKitExporter.tsx     — export button + print view trigger
└── MonthSelector.tsx        — dropdown to browse archive months
```

---

## Role Permissions

| Action | Officer | Volunteer |
|---|---|---|
| Submit a project | ✅ | ✅ |
| View own submissions | ✅ | ✅ |
| View all submissions | ✅ | ❌ |
| Vote on submissions | ✅ | ❌ |
| Change submission status | ✅ | ❌ |
| Mark winner | ✅ | ❌ |
| Export media kit | ✅ | ❌ |
| Browse archive | ✅ | ✅ (winners only) |

---

## Supabase Storage Setup

Create a `spotlight` bucket in Supabase Storage.

```sql
-- In Supabase dashboard or migration
insert into storage.buckets (id, name, public)
values ('spotlight', 'spotlight', true);

-- Allow authenticated users to upload their own screenshots
create policy "Users can upload own screenshots"
on storage.objects for insert
to authenticated
with check (
  bucket_id = 'spotlight' and
  auth.uid()::text = (storage.foldername(name))[1]
);

-- Allow anyone to read (screenshots shown on cards)
create policy "Public read for spotlight bucket"
on storage.objects for select
using (bucket_id = 'spotlight');
```

---

## Checklist

- [ ] Submission form inserts correctly with screenshot upload
- [ ] Screenshots upload to Supabase Storage and URL is stored
- [ ] Officer review panel loads all current month submissions
- [ ] Vote submission works; duplicate vote upserts (doesn't error)
- [ ] Average score displays correctly on each card
- [ ] Mark winner sets status and resets previous winner
- [ ] Media kit print view renders cleanly
- [ ] Monthly archive filter works
- [ ] Role-based visibility enforced on all actions