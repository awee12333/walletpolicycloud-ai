# WalletPolicyCloud — Design System

## Design Philosophy
WalletPolicyCloud follows a **control room** design language. The interface prioritizes information density, real-time feedback, and operator confidence. Every element earns its place.

## Color System

### Primary Palette
| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#0A0A14` | Page background |
| `--surf` | `#12121C` | Card / panel surface |
| `--primary` | `#7C3AED` | Primary actions, active states |
| `--text` | `#F8FAFC` | Primary text |
| `--muted` | `#94A3B8` | Secondary text, labels |
| `--border` | `rgba(255,255,255,0.08)` | Subtle borders |

### Semantic Colors
| Token | Value | Usage |
|-------|-------|-------|
| `--success` | `#10B981` | Positive states |
| `--warning` | `#F59E0B` | Caution states |
| `--danger` | `#EF4444` | Error / critical |
| `--info` | `#3B82F6` | Informational |

## Typography
- **Font:** Inter (UI), JetBrains Mono (data/code)
- **Scale:** 11px (label) → 13px (body) → 16px (subtitle) → 24px (title) → 32px (hero)
- **Weight:** 400 (body), 600 (subtitle), 700 (title/metric)

## Layout
- **Sidebar:** 240px fixed, dark surface, nav items with active indicator
- **Main:** Fluid, 32px padding, scrollable
- **Cards:** 12px radius, 20px padding, subtle border
- **Grid:** 4-col metrics row, 2-col content grid

## Components

### Metric Card
```
┌─────────────────────┐
│ LABEL (12px muted)  │
│ VALUE (28px bold)   │
│ delta (12px)        │
└─────────────────────┘
```

### Data Table
- Header: 11px uppercase, muted
- Row: 13px monospace data
- Hover: subtle background lift
- Status: badge pills

### Badge System
| Variant | Background | Text |
|---------|-----------|------|
| success | primary/15% | primary |
| warning | amber/15% | amber |
| danger | red/15% | red |
| info | blue/15% | blue |

### Navigation
- Active: primary color + left border + subtle bg
- Hover: text brightens + subtle bg
- Icon: 16px, 0.7 opacity default

## Pages
### Policy Dashboard
- Primary data view with agent-driven insights
- Table/chart layout with filter controls

### Template Library
- Primary data view with agent-driven insights
- Table/chart layout with filter controls

### Enforcement Log
- Primary data view with agent-driven insights
- Table/chart layout with filter controls

### Violation Alerts
- Primary data view with agent-driven insights
- Table/chart layout with filter controls

### Audit Reports
- Primary data view with agent-driven insights
- Table/chart layout with filter controls


## Agent Status Panel
- Sidebar footer: agent count + token/day
- Animated pulse dot for active agents
- Color: primary for healthy, red for incident

## Interaction Patterns
- Page transitions: instant (no animation overhead)
- Data refresh: polling every 30s with subtle indicator
- Empty states: descriptive with action CTA
- Loading: skeleton placeholders

## Accessibility
- WCAG 2.1 AA contrast ratios
- Focus rings on all interactive elements
- ARIA labels on tables and charts
- Reduced motion support
