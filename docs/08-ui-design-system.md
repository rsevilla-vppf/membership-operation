# 08 — UI Design System

This document defines the visual language of the Chapter Dashboard — colors, typography, spacing, component conventions, and dark mode implementation.

---

## Design Principles

- **Dark-first**: the primary UI is a deep navy dark mode; light mode is optional.
- **Data-dense but clean**: show a lot of information without feeling cluttered. Use spacing and hierarchy, not heavy borders.
- **Cyan and orange as signals**: cyan for positive/active/primary actions; orange for urgency/events/warnings.
- **3D-infographic style for hero elements**: Aceternity UI cards on the Command Center. Flat and minimal everywhere else.

---

## Color Palette

### Dark Mode (Primary)

| Token | Hex | Use |
|---|---|---|
| `background` | `#0A0F1E` | Page background — deep navy |
| `surface` | `#111827` | Card and panel background |
| `surface-raised` | `#1A2236` | Elevated cards, modals |
| `border` | `#1E2D45` | Subtle dividers |
| `text-primary` | `#F1F5F9` | Headings, primary content |
| `text-secondary` | `#94A3B8` | Muted labels, subtitles |
| `text-tertiary` | `#475569` | Placeholders, hints |
| `accent-cyan` | `#06B6D4` | Primary actions, active states, highlights |
| `accent-cyan-dim` | `#0E7490` | Hover states for cyan |
| `accent-orange` | `#F97316` | Event countdown, warnings, urgency |
| `accent-orange-dim` | `#C2410C` | Hover states for orange |
| `success` | `#10B981` | Active status, done tasks |
| `warning` | `#FBBF24` | Vacation status, overdue |
| `danger` | `#EF4444` | Errors, destructive actions |

### Tailwind Config

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        background: 'hsl(var(--background))',
        surface: 'hsl(var(--surface))',
        'surface-raised': 'hsl(var(--surface-raised))',
        border: 'hsl(var(--border))',
        'text-primary': 'hsl(var(--text-primary))',
        'text-secondary': 'hsl(var(--text-secondary))',
        'accent-cyan': '#06B6D4',
        'accent-orange': '#F97316',
      },
    },
  },
}
```

```css
/* app/globals.css */
:root {
  --background:    222 47% 7%;
  --surface:       220 40% 13%;
  --surface-raised: 220 35% 17%;
  --border:        214 41% 20%;
  --text-primary:  210 40% 96%;
  --text-secondary: 215 20% 65%;
}
```

---

## Typography

| Element | Size | Weight | Color |
|---|---|---|---|
| Page title (h1) | 24px / 1.5rem | 600 | `text-primary` |
| Section heading (h2) | 18px / 1.125rem | 600 | `text-primary` |
| Card title (h3) | 14px / 0.875rem | 500 | `text-primary` |
| Body text | 14px | 400 | `text-primary` |
| Muted label | 12px | 400 | `text-secondary` |
| Tiny hint | 11px | 400 | `text-tertiary` |
| Monospace (code) | 13px | 400 | `accent-cyan` |

Font: **Inter** — import via `next/font/google`.

```typescript
// app/layout.tsx
import { Inter } from 'next/font/google'
const inter = Inter({ subsets: ['latin'] })
```

---

## Spacing Scale

Use Tailwind's default 4px base scale. Common patterns in this project:

| Usage | Value |
|---|---|
| Card padding | `p-4` (16px) or `p-5` (20px) |
| Section gap | `gap-6` (24px) |
| Widget grid gap | `gap-4` (16px) |
| Table row padding | `py-3 px-4` |
| Form field gap | `gap-3` (12px) |
| Inline element gap | `gap-2` (8px) |

---

## Component Conventions

### KPI Card (Command Center)

For high-impact metric cards on the dashboard, use Aceternity's `CardSpotlight` or a custom card with a subtle radial glow on hover.

```tsx
// components/ui/kpi-card.tsx
export function KpiCard({ label, value, trend, accent = 'cyan' }: KpiCardProps) {
  return (
    <div className="relative group bg-surface border border-border rounded-xl p-5 overflow-hidden">
      {/* Subtle hover glow */}
      <div className={`absolute inset-0 opacity-0 group-hover:opacity-100 transition-opacity
        bg-gradient-to-br ${accent === 'cyan' ? 'from-cyan-500/5' : 'from-orange-500/5'} to-transparent`}
      />
      <p className="text-xs font-medium text-text-secondary uppercase tracking-wider mb-2">
        {label}
      </p>
      <p className="text-3xl font-bold text-text-primary">{value}</p>
      {trend && (
        <p className={`text-xs mt-1 ${trend > 0 ? 'text-success' : 'text-danger'}`}>
          {trend > 0 ? '↑' : '↓'} {Math.abs(trend)}% vs last month
        </p>
      )}
    </div>
  )
}
```

### Status Badge

```tsx
const statusStyles = {
  active:   'bg-success/10 text-success border-success/20',
  inactive: 'bg-border/30 text-text-secondary border-border',
  vacation: 'bg-warning/10 text-warning border-warning/20',
}

export function StatusBadge({ status }: { status: string }) {
  return (
    <span className={`inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-xs font-medium border ${statusStyles[status]}`}>
      <span className="w-1.5 h-1.5 rounded-full bg-current" />
      {status}
    </span>
  )
}
```

### Skill Tag

```tsx
const skillColors: Record<string, string> = {
  'Frontend': 'bg-blue-500/10 text-blue-400',
  'Backend':  'bg-green-500/10 text-green-400',
  'UI/UX':    'bg-purple-500/10 text-purple-400',
  'Mobile':   'bg-orange-500/10 text-orange-400',
  'DevOps':   'bg-gray-500/10 text-gray-400',
}

export function SkillTag({ skill }: { skill: string }) {
  return (
    <span className={`px-2 py-0.5 rounded text-xs font-medium ${skillColors[skill] ?? 'bg-surface text-text-secondary'}`}>
      {skill}
    </span>
  )
}
```

### Empty State

```tsx
export function EmptyState({ icon, title, description }: EmptyStateProps) {
  return (
    <div className="flex flex-col items-center justify-center py-16 text-center">
      <div className="text-text-tertiary mb-3 text-4xl">{icon}</div>
      <h3 className="text-text-primary font-medium mb-1">{title}</h3>
      <p className="text-text-secondary text-sm max-w-xs">{description}</p>
    </div>
  )
}
```

### Skeleton Loader

Use Shadcn's `Skeleton` component. Show skeletons while server data is loading.

```tsx
// Skeleton for a KPI grid
<div className="grid grid-cols-4 gap-4">
  {[...Array(4)].map((_, i) => (
    <Skeleton key={i} className="h-28 rounded-xl" />
  ))}
</div>
```

---

## Layout Structure

```
┌─────────────────────────────────────────┐
│  Sidebar (fixed, 240px)                 │
│  ┌───────────────────────────────────┐  │
│  │  Chapter logo / name              │  │
│  │  ─────────────────────────────    │  │
│  │  ◉ Command Center                 │  │
│  │  ○ Member Directory               │  │
│  │  ○ Spotlight Engine               │  │
│  │  ○ Ops Pipeline                   │  │
│  │  ─────────────────────────────    │  │
│  │  User avatar + name + logout      │  │
│  └───────────────────────────────────┘  │
├─────────────────────────────────────────┤
│  Main Content (flex-1, scrollable)      │
│  ┌───────────────────────────────────┐  │
│  │  Page header (title + actions)    │  │
│  │  ─────────────────────────────    │  │
│  │  Module content                   │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

```tsx
// app/(dashboard)/layout.tsx
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen bg-background">
      <Sidebar className="w-60 shrink-0 fixed inset-y-0 left-0" />
      <main className="flex-1 ml-60 p-6 overflow-y-auto">
        {children}
      </main>
    </div>
  )
}
```

---

## Shadcn/ui Setup

Initialize Shadcn in the project:

```bash
npx shadcn@latest init
```

Select: Dark mode, CSS variables, Tailwind.

Install components as you need them:

```bash
npx shadcn@latest add button input select table badge dialog drawer skeleton
```

Components used per module:

| Module | Shadcn Components |
|---|---|
| All | `button`, `badge`, `skeleton`, `toast` |
| Member Directory | `table`, `select`, `input`, `dialog`, `drawer` |
| Spotlight Engine | `dialog`, `textarea`, `badge` |
| Ops Pipeline | `tabs`, `select`, `dialog` |

---

## Aceternity UI Usage

Use Aceternity sparingly — only for high-impact elements.

| Component | Where |
|---|---|
| `CardSpotlight` | KPI cards on Command Center |
| `BackgroundBeams` or `AuroraBackground` | Login page background |
| `TextGenerateEffect` | Page title on first load (optional) |

Install Aceternity components by copying from their docs into `components/ui/aceternity/`.

---

## Animation Guidelines

- Use `transition-all duration-200` for hover states
- Use `transition-opacity duration-300` for fade-ins
- Sprint progress bar: `transition-all duration-500` for smooth fill animation
- Count-up on KPI numbers: use a simple `useEffect` with a `setInterval` over ~800ms
- Do not use heavy animation libraries (GSAP, Lottie) — Framer Motion for anything more complex than CSS transitions

---

## Responsive Breakpoints

The app is primarily a desktop tool but should not break on tablets.

| Breakpoint | Width | Adaptation |
|---|---|---|
| Desktop (default) | ≥1024px | Full sidebar + content layout |
| Tablet | 768–1023px | Collapsible sidebar (hamburger) |
| Mobile | <768px | Sidebar becomes bottom nav; table columns collapse |

---

## Checklist

- [ ] Dark mode CSS variables set in `globals.css`
- [ ] Tailwind config extended with custom colors
- [ ] Inter font loaded via `next/font`
- [ ] Shadcn initialized with correct settings
- [ ] `KpiCard`, `StatusBadge`, `SkillTag`, `EmptyState` components created
- [ ] Skeleton loaders applied on all data-fetching pages
- [ ] Sidebar layout implemented with active link highlighting
- [ ] Aceternity components copied for Command Center