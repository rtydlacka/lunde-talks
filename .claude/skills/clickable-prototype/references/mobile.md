# Reference: Mobile

Mobile application simulated in a centered phone-shaped viewport. The prototype opens in a browser but **visually presents as a phone** with a fixed-width container.

## Layout

- **Outer wrapper:** centers the phone on the page, dark background to frame the device
  ```html
  <body class="bg-slate-900 min-h-screen flex items-center justify-center py-8">
    <div class="bg-white w-[375px] h-[812px] rounded-[40px] shadow-2xl overflow-hidden relative border-8 border-slate-800">
      <!-- Phone content here -->
    </div>
  </body>
  ```
- **Inner content area:** `375 × 812` (iPhone-like proportions)
- **Safe areas:** top status bar zone (~44px), bottom home indicator zone (~34px) — keep content inside

## Top status bar (decorative)

```html
<div class="h-11 bg-white flex items-center justify-between px-6 text-xs font-semibold">
  <span>9:41</span>
  <span>●●● ●●●</span>
</div>
```

This is purely visual — sells the "this is a phone" illusion.

## Navigation

- **Bottom tab bar** (preferred) with 3–4 tabs
- Tab icons: inline SVG, label below
- Active tab uses primary color; inactive tabs use `text-slate-400`

```html
<nav class="absolute bottom-0 left-0 right-0 h-20 bg-white border-t border-slate-200 flex justify-around items-center px-4">
  <button class="flex flex-col items-center gap-1 text-[primary]" onclick="showScreen('screen-home')">
    <svg class="w-6 h-6" ...>...</svg>
    <span class="text-xs font-medium">Přehled</span>
  </button>
  <!-- ... -->
</nav>
```

Alternative: hamburger menu in header (use only if 5+ destinations).

## Screens

- **3–5 screens** as `<section class="screen">` inside the phone wrapper
- Vertical scrolling only — no side-scrolling
- Content padding: `px-5 py-4`
- Each screen has a header with title and optional back/action button

## Typography

- Screen title: `text-2xl font-bold` (smaller than desktop)
- Section heading: `text-lg font-semibold`
- Body: `text-base`
- Caption: `text-sm text-slate-500`

## Touch targets and spacing

- **Minimum tap target: 44×44px** — buttons should have at least `py-3 px-4`
- Vertical spacing between tappable items: at least `gap-3`
- Avoid dense layouts; prefer larger, single-column lists

## Interactions

- Lists are vertical, full-width cards or rows
- Forms: full-width inputs with large tap targets (`py-3`)
- Primary actions: large, full-width buttons at the bottom of the screen
- Use simple gestures *visually* (e.g., chevron-right `>` on tappable rows)

## Required interactions

1. Navigation between all screens via the bottom tab bar
2. At least 2 in-screen actions (add to list, toggle, swipe-to-action simulation via button)

## Anti-patterns specific to this form

- ❌ Multi-column layouts (mobile is single-column)
- ❌ Tiny buttons or links (44×44 minimum)
- ❌ Dense data tables (use cards or list rows instead)
- ❌ Hover states as primary interaction (mobile has no hover)
- ❌ Top nav bar with multiple links (use bottom tabs)
- ❌ Skipping the phone frame (it's what sells the mobile illusion)
