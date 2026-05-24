# 03 — Module: Command Center

The Command Center is the dashboard home (`/`). It gives chapter officers an at-a-glance view of chapter health without navigating anywhere else.

---

## What It Does

- Displays live KPI widgets (total volunteers, active members, growth rate, event countdown)
- Shows sprint progress across current operational tasks
- Updates in real-time when data changes elsewhere in the app
- Requires officer role to see full metrics; volunteers see a limited view

---

## Page Structure

```
app/(dashboard)/page.tsx
├── KpiGrid              — 4 metric cards in a row
│   ├── TotalVolunteersCard
│   ├── ActiveMembersCard
│   ├── MonthlyGrowthCard
│   └── EventCountdownCard
├── SprintProgressBar    — visual task completion bar
└── RecentActivityFeed   — latest member status changes (optional v2)
```

---

## KPI Widgets

### Total Volunteers
Count of all rows in `users` table regardless of status.

```typescript
const { count } = await supabase
  .from('users')
  .select('*', { count: 'exact', head: true })
```

### Active Members
Count of users where `status = 'active'`.

```typescript
const { count } = await supabase
  .from('users')
  .select('*', { count: 'exact', head: true })
  .eq('status', 'active')
```

### Monthly Growth Rate
Compare active members this month vs last month.

```typescript
const now = new Date()
const startOfMonth = new Date(now.getFullYear(), now.getMonth(), 1).toISOString()
const startOfLastMonth = new Date(now.getFullYear(), now.getMonth() - 1, 1).toISOString()

const { count: thisMonth } = await supabase
  .from('users')
  .select('*', { count: 'exact', head: true })
  .gte('approved_at', startOfMonth)

const { count: lastMonth } = await supabase
  .from('users')
  .select('*', { count: 'exact', head: true })
  .gte('approved_at', startOfLastMonth)
  .lt('approved_at', startOfMonth)

const growthRate = lastMonth > 0
  ? Math.round(((thisMonth - lastMonth) / lastMonth) * 100)
  : 100
```

### Event Countdown
Fetch the next upcoming event and display a live countdown timer.

```typescript
const { data: nextEvent } = await supabase
  .from('events')
  .select('title, event_date')
  .gt('event_date', new Date().toISOString())
  .order('event_date', { ascending: true })
  .limit(1)
  .single()
```

Use a client-side `setInterval` to update the countdown every second once the event date is fetched.

---

## Sprint Progress Bar

Fetches all tasks and computes `done / total`.

```typescript
const { data: tasks } = await supabase
  .from('tasks')
  .select('status')

const total = tasks?.length ?? 0
const done = tasks?.filter(t => t.status === 'done').length ?? 0
const percent = total > 0 ? Math.round((done / total) * 100) : 0
```

**Component sketch:**
```tsx
<div className="w-full bg-muted rounded-full h-2">
  <div
    className="bg-primary h-2 rounded-full transition-all duration-500"
    style={{ width: `${percent}%` }}
  />
</div>
<p className="text-sm text-muted-foreground mt-1">
  {done}/{total} tasks completed
</p>
```

---

## Real-Time Setup

Attach listeners after the initial server-rendered data loads. Subscribe to both `users` and `tasks` tables.

```typescript
// components/dashboard/KpiGrid.tsx
'use client'

useEffect(() => {
  const channel = supabase
    .channel('command-center')
    .on('postgres_changes', {
      event: '*', schema: 'public', table: 'users'
    }, () => refreshCounts())
    .on('postgres_changes', {
      event: '*', schema: 'public', table: 'tasks'
    }, () => refreshTasks())
    .subscribe()

  return () => { supabase.removeChannel(channel) }
}, [])
```

---

## Component File Locations

```
components/dashboard/
├── KpiGrid.tsx           — wrapper grid layout
├── KpiCard.tsx           — reusable metric card (label + value + trend)
├── EventCountdown.tsx    — countdown timer component
└── SprintProgressBar.tsx — animated progress bar
```

---

## Role Visibility

| Widget | Officer | Volunteer |
|---|---|---|
| Total Volunteers | ✅ | ✅ |
| Active Members | ✅ | ✅ |
| Monthly Growth Rate | ✅ | ❌ hidden |
| Event Countdown | ✅ | ✅ |
| Sprint Progress | ✅ | read-only |

Implement role gating at the Server Component level using the session's user role from `users` table.

---

## Design Notes

- Use Aceternity UI's `CardSpotlight` or a similar 3D-hover card for the KPI widgets to match the dark-mode aesthetic.
- Colors: deep navy background, cyan accent for active counts, orange for event countdown urgency.
- Sprint bar uses `bg-primary` (cyan) fill on a `bg-muted` track.
- All numbers animate in on first load using Framer Motion's `useMotionValue` or a simple count-up hook.

---

## Checklist

- [ ] KPI cards render with real Supabase data
- [ ] Monthly growth rate calculates correctly
- [ ] Event countdown updates every second client-side
- [ ] Sprint bar reflects live task status
- [ ] Real-time listeners attached and cleaned up on unmount
- [ ] Role-based visibility applied
- [ ] Skeleton loaders shown during data fetch