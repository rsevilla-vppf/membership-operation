# 04 — Module: Member Directory

The Member Directory (`/members`) is the single source of truth for all chapter members and volunteers. It replaces spreadsheets with a searchable, filterable, real-time data table.

---

## What It Does

- Lists all members in a dynamic table with sorting and filtering
- Filter by Status, Role, and Affiliation simultaneously
- Skill-mapping matrix: search by tech stack tag and get instant talent results
- Officers can add, edit, and change member status inline
- Volunteers can view the directory but cannot edit

---

## Page Structure

```
app/(dashboard)/members/page.tsx
├── DirectoryHeader         — title + "Add Member" button (officers only)
├── FilterBar               — Status / Role / Affiliation / Skill search
├── MemberTable             — sortable data table
│   └── MemberRow           — individual row with inline actions
├── MemberDrawer            — slide-out panel for editing a member
└── AddMemberModal          — form to add a new member
```

---

## Data Fetching

Fetch members with their skills joined in a single query. Use server components for the initial load.

```typescript
// app/(dashboard)/members/page.tsx
const { data: members } = await supabase
  .from('users')
  .select(`
    id, name, email, role, status, affiliation, avatar_url, created_at,
    skills ( skill_name, proficiency )
  `)
  .order('name', { ascending: true })
```

---

## Filter Logic

Filters are managed as URL search params so they're shareable and bookmarkable.

```typescript
// app/(dashboard)/members/page.tsx
const status     = searchParams.status     // 'active' | 'inactive' | 'vacation'
const role       = searchParams.role       // 'officer' | 'volunteer' | 'ambassador'
const affiliation = searchParams.affiliation
const skill      = searchParams.skill      // free text, e.g. 'UI/UX'

let query = supabase.from('users').select(`
  id, name, email, role, status, affiliation,
  skills ( skill_name, proficiency )
`)

if (status)      query = query.eq('status', status)
if (role)        query = query.eq('role', role)
if (affiliation) query = query.eq('affiliation', affiliation)
if (skill) {
  // Filter via skills join — get user IDs that have the skill first
  const { data: skillMatches } = await supabase
    .from('skills')
    .select('user_id')
    .ilike('skill_name', `%${skill}%`)

  const userIds = skillMatches?.map(s => s.user_id) ?? []
  query = query.in('id', userIds)
}

const { data: members } = await query.order('name')
```

---

## FilterBar Component

```tsx
// components/members/FilterBar.tsx
'use client'
import { useRouter, useSearchParams } from 'next/navigation'

export function FilterBar() {
  const router = useRouter()
  const params = useSearchParams()

  const update = (key: string, value: string) => {
    const next = new URLSearchParams(params.toString())
    value ? next.set(key, value) : next.delete(key)
    router.push(`/members?${next.toString()}`)
  }

  return (
    <div className="flex gap-3 flex-wrap">
      <Select onValueChange={(v) => update('status', v)}>
        {/* Active / Inactive / On Vacation / All */}
      </Select>
      <Select onValueChange={(v) => update('role', v)}>
        {/* Officer / Volunteer / Ambassador / All */}
      </Select>
      <Input
        placeholder="Search by skill (e.g. UI/UX)"
        onChange={(e) => update('skill', e.target.value)}
      />
    </div>
  )
}
```

---

## Skill-Mapping Matrix

Skills are displayed as badge tags on each member row. The skill search uses `ilike` for case-insensitive partial matching.

```tsx
// components/members/SkillBadges.tsx
const colorMap: Record<string, string> = {
  'Frontend':  'bg-blue-100 text-blue-800',
  'Backend':   'bg-green-100 text-green-800',
  'UI/UX':     'bg-purple-100 text-purple-800',
  'Mobile':    'bg-orange-100 text-orange-800',
  'DevOps':    'bg-gray-100 text-gray-800',
}

export function SkillBadges({ skills }: { skills: Skill[] }) {
  return (
    <div className="flex flex-wrap gap-1">
      {skills.map(s => (
        <span key={s.skill_name} className={`px-2 py-0.5 rounded text-xs font-medium ${colorMap[s.skill_name] ?? 'bg-muted'}`}>
          {s.skill_name}
        </span>
      ))}
    </div>
  )
}
```

---

## Adding a Member

Officers only. A modal form that inserts into `users` and optionally adds skill rows.

```typescript
// Server Action
async function addMember(formData: FormData) {
  'use server'
  const { email, name, role, affiliation, skills } = Object.fromEntries(formData)

  const { data: user, error } = await supabase
    .from('users')
    .insert({ name, email, role, affiliation })
    .select()
    .single()

  if (user && skills) {
    const skillRows = (skills as string).split(',').map(s => ({
      user_id: user.id,
      skill_name: s.trim()
    }))
    await supabase.from('skills').insert(skillRows)
  }
}
```

---

## Changing Member Status

When a member is set to `active`, also record `approved_at` and trigger onboarding link generation (see [Ops Pipeline](./06-module-ops-pipeline.md)).

```typescript
async function updateMemberStatus(userId: string, newStatus: string) {
  const updates: Partial<User> = { status: newStatus }
  if (newStatus === 'active') {
    updates.approved_at = new Date().toISOString()
    updates.onboarding_link = generateOnboardingLink(userId)
  }

  await supabase
    .from('users')
    .update(updates)
    .eq('id', userId)
}
```

---

## Component File Locations

```
components/members/
├── MemberTable.tsx       — main data table (use Tanstack Table or Shadcn Table)
├── MemberRow.tsx         — single row with avatar, name, badges, actions
├── FilterBar.tsx         — Status / Role / Skill filters
├── SkillBadges.tsx       — skill tag badges
├── MemberDrawer.tsx      — slide-out edit panel
└── AddMemberModal.tsx    — add new member form
```

---

## Role Permissions

| Action | Officer | Volunteer |
|---|---|---|
| View directory | ✅ | ✅ |
| Filter & search | ✅ | ✅ |
| Add member | ✅ | ❌ |
| Edit member details | ✅ | ❌ |
| Change status | ✅ | ❌ |
| Delete member | ✅ | ❌ |

---

## Design Notes

- Use a sticky filter bar so it stays visible when scrolling a long member list.
- Avatar: show initials in a colored circle if no `avatar_url` is set.
- Status indicator: small colored dot next to the name (green = active, gray = inactive, yellow = vacation).
- Mobile: collapse table columns to Name + Status + Skills only; put the rest in the drawer.

---

## Checklist

- [ ] Members load with skills joined
- [ ] All three filters work independently and in combination
- [ ] Skill search matches partial names case-insensitively
- [ ] Add Member form inserts user + skills correctly
- [ ] Status change triggers `approved_at` and onboarding link
- [ ] Officer-only actions are hidden from volunteers
- [ ] Empty state shown when filters return no results
- [ ] Skeleton loader on initial fetch