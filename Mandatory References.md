# Daily KP Analytics Dashboard

## Objective

Build a modern analytics platform for **Rise of Kingdoms KvK Daily KP**.

The goal is **not** to build another table, but a complete analytics platform capable of recalculating every metric dynamically based on user-defined filters.

The architecture must be modular, scalable and optimized for very large datasets.

---

# Mandatory References

Before writing any code, read the official documentation below.

## Porsche Design System (MANDATORY)

Repository

https://github.com/porsche-design-system/porsche-design-system

Documentation

https://designsystem.porsche.com

React

https://designsystem.porsche.com/v4/developing/react/getting-started/

Components

https://designsystem.porsche.com/components/

Table

https://designsystem.porsche.com/v4/components/table/api/

Buttons

https://designsystem.porsche.com/v4/components/button/examples/

Typography

https://designsystem.porsche.com/v4/components/typography/examples/

Grid

https://designsystem.porsche.com/v4/components/grid/examples/

Testing

https://designsystem.porsche.com/v3/developing/react/testing/

---

## TanStack

Table

https://tanstack.com/table/latest

Router

https://tanstack.com/router/latest

Query

https://tanstack.com/query/latest

Virtual

https://tanstack.com/virtual/latest

Store

https://tanstack.com/store/latest

Pacer

https://tanstack.com/pacer/latest

---

## React

https://react.dev

---

## TypeScript

https://www.typescriptlang.org/docs/

---

## UX

Intent

https://designwithintent.ai

Impeccable Style

https://impeccable.style/docs

---

## Visualization Inspiration

Linear

https://linear.app

Vercel Dashboard

https://vercel.com/dashboard

GitHub Insights

https://github.com

Grafana

https://grafana.com

Datadog Dashboards

https://www.datadoghq.com/product/platform/dashboards/

---

# Rise of Kingdoms API

Current API

https://beta.prokingdoms.com/proxy-fast/

Example

https://beta.prokingdoms.com/proxy-fast/stats/kvk/aggregated/{kvkId}

Example Query

https://beta.prokingdoms.com/proxy-fast/stats/kvk/aggregated/1389453?searchString=3541,&isLiveTable=0&pageNumber=1

The application must NEVER depend directly on this API.

Create an abstraction layer.

Example:

API

↓

Repository

↓

Snapshot Engine

↓

Business Logic

↓

UI

This allows replacing the API in the future without changing the application.

---

# Tech Stack

- React 19
- TypeScript
- Vite
- TanStack Router
- TanStack Query
- TanStack Table
- TanStack Virtual
- TanStack Store (or Zustand)
- TanStack Pacer
- Porsche Design System
- date-fns
- Apache ECharts (preferred) or Recharts
- Web Workers
- Vitest
- Playwright

---

# Architecture

```
API

↓

Raw Snapshot Storage

↓

Snapshot Engine

↓

Delta Engine

↓

Daily KP Engine

↓

Filter Engine

↓

Excluded Days Engine

↓

Analytics Engine

↓

Ranking Engine

↓

Dashboard
```

Every layer must be isolated.

Never mix UI with business logic.

---

# Core Modules

- Dashboard
- Daily KP
- Players
- Alliances
- Timeline
- Activity
- Heatmap
- Analytics
- Rankings
- Filters
- Excluded Days
- Export

---

# Daily KP Engine

Convert cumulative KP into daily KP.

Example

Day 1

10B

Day 2

10.7B

Daily KP

700M

Never mutate original data.

---

# Filter Engine

Support unlimited filters.

Examples

- Date Range
- Kingdom
- Alliance
- Player
- KP Min
- KP Max
- Activity %
- Online Days
- Only Active
- Hide Zero Activity
- Search
- Multiple Player Selection

Every filter must be combinable.

---

# Excluded Days Engine

Users can exclude any number of days.

Example

✓ 15 July

✓ 16 July

✓ 20 July

When a day is excluded:

- Rankings must update
- Charts must update
- KP totals must update
- Daily averages must update
- Comparisons must update

The original snapshots must NEVER change.

---

# Future Event Exclusion

The architecture must support excluding entire events.

Examples

- Ark of Osiris
- Zenith
- Mighty Governor
- Marauders
- Kill Event
- Training Event
- Pre-KvK

This feature should reuse the same exclusion engine.

---

# Dashboard

Create a professional analytics dashboard.

Cards

- Total KP
- Daily Average
- Active Players
- Highest Day
- Lowest Day
- Active Days
- Inactive Days
- Total Excluded Days

Charts

- Daily KP Timeline
- Cumulative KP
- KP Distribution
- Alliance Comparison
- Player Comparison
- Activity Timeline

---

# Heatmap

Create a GitHub-style contribution heatmap.

Rows

Players

Columns

Days

Intensity

Daily KP

---

# Rankings

Support dynamic rankings.

Examples

Top KP

Top Daily Average

Most Active

Longest Active Streak

Longest Inactive Streak

Highest Peak

Lowest Peak

Most Consistent Player

---

# Comparison

Allow comparing multiple players.

Player A

vs

Player B

vs

Player C

Charts must synchronize automatically.

---

# Export

Support

- CSV
- Excel
- JSON
- PNG Charts
- PDF Report (future)

---

# Performance

The application must support:

- 100k+ players
- millions of snapshots

Use

- Virtualization
- Memoization
- Lazy Loading
- Query Cache
- Debounce
- Web Workers
- Infinite Scroll

Avoid unnecessary renders.

---

# UX Principles

Follow Intent UX principles.

Use Impeccable Style recommendations.

The interface should feel similar to

- Linear
- GitHub
- Vercel
- Datadog
- Grafana

Minimal.

Fast.

Professional.

Focused on analytics.

---

# Mandatory Rules

- Never invent Porsche Design System components.
- Always use official Porsche Design System components when available.
- Never use Material UI.
- Never use Ant Design.
- Never use Chakra UI.
- Never use Mantine.
- Never use shadcn/ui.
- Never duplicate filtering logic.
- Keep all calculations centralized.
- Keep the application strongly typed.
- Use composition instead of inheritance.
- Prefer immutable data.
- Every calculation must be pure.
- Every module must be independently testable.
- Prioritize maintainability over shortcuts.
- Write production-quality code.

---

# Deliverables

- Complete folder architecture
- Feature architecture
- Data flow diagrams
- TypeScript models
- API abstraction layer
- Snapshot Engine
- Delta Engine
- Filter Engine
- Excluded Days Engine
- Analytics Engine
- Dashboard UI
- Responsive layouts
- Unit tests
- Integration tests
- Performance optimizations
- Accessibility compliance
- Documentation
