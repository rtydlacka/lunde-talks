# Reference: Desktop Data-Heavy

Wide, information-rich desktop application — admin tools, dashboards, analytics, B2B operativa. Dense UI optimized for large screens.

## Layout

- **Full-width:** `min-h-screen w-full` (no max-width container)
- **Two-column structure:** sidebar + main content area
  ```html
  <body class="bg-slate-50 min-h-screen">
    <div class="flex min-h-screen">
      <aside class="w-64 bg-white border-r border-slate-200">
        <!-- Sidebar -->
      </aside>
      <main class="flex-1 px-8 py-6">
        <!-- Content -->
      </main>
    </div>
  </body>
  ```

## Sidebar navigation

- Fixed width `w-64`
- Logo / product name at top
- Vertical nav with 4–6 items
- Active item gets primary background tint (`bg-[primary]/10 text-[primary]`)
- Icons (inline SVG) + labels

```html
<nav class="p-4 space-y-1">
  <a class="flex items-center gap-3 px-3 py-2 rounded-lg bg-[primary]/10 text-[primary] font-medium"
     onclick="showScreen('screen-dashboard')">
    <svg class="w-5 h-5" ...>...</svg>
    Přehled
  </a>
  <!-- ... -->
</nav>
```

## Top bar (optional)

- Inside `<main>`, above content
- Page title + actions (e.g., "Nový záznam" button, search, filter dropdown)

## Screens

- **3–5 screens** as `<section class="screen">` inside `<main>`
- Multi-column content layouts encouraged where it makes sense
- **Tables** are first-class citizens — use them for any list of records with multiple attributes

## Data tables

Use real-looking tables with:
- Header row: `bg-slate-100 text-slate-700 text-sm font-semibold uppercase tracking-wide`
- Rows: alternating subtle backgrounds, `hover:bg-slate-50`
- Cells: `px-4 py-3`
- Right-align numeric columns
- Status pills: small rounded badges with semantic colors

```html
<table class="w-full border border-slate-200 rounded-lg overflow-hidden">
  <thead class="bg-slate-100">
    <tr>
      <th class="text-left px-4 py-3 text-sm font-semibold text-slate-700">Název</th>
      <!-- ... -->
    </tr>
  </thead>
  <tbody>
    <tr class="border-t border-slate-200 hover:bg-slate-50">
      <td class="px-4 py-3">[data]</td>
      <!-- ... -->
    </tr>
  </tbody>
</table>
```

## KPI cards / stats

For dashboards, include 3–4 stat cards at the top of the main screen:

```html
<div class="grid grid-cols-4 gap-4 mb-6">
  <div class="bg-white rounded-lg border border-slate-200 p-4">
    <div class="text-sm text-slate-500">Aktivní rezervace</div>
    <div class="text-2xl font-bold mt-1">42</div>
    <div class="text-xs text-emerald-600 mt-1">↑ 12 % oproti minulému týdnu</div>
  </div>
  <!-- ... -->
</div>
```

## Typography

- Page title: `text-2xl font-bold`
- Section heading: `text-lg font-semibold`
- Body: `text-sm` (yes, smaller — desktop tolerates denser text)
- Table content: `text-sm`

## Interactions

- Filters and search inputs above tables
- Bulk actions (checkbox column with "select all")
- Sortable column headers (visual indicator only — no actual sort needed in mock)
- Hover effects on rows; click to open detail screen

## Required interactions

1. Navigation between all screens via sidebar
2. At least 2 in-screen actions: e.g., filtering a table, opening a detail row, toggling a status

## Anti-patterns specific to this form

- ❌ Single-column mobile-style layouts (use the width)
- ❌ Big bold visual hero sections (this isn't a marketing page)
- ❌ Excessive whitespace (data-heavy means denser layouts)
- ❌ Replacing tables with cards for record lists (cards waste horizontal space)
- ❌ Fixed narrow containers (`max-w-4xl`) — use full width
- ❌ Bottom navigation (sidebar only)
