# Reference: Web Responsive

Standard responsive web application — opens in a browser, adapts to desktop and tablet widths. The default form when nothing else is specified.

## Layout

- **Container:** `max-w-6xl mx-auto px-6 py-8`
- **Page structure:** top navigation bar + main content area
- **Card style:** `bg-white rounded-xl shadow-sm border border-slate-200 p-6`
- **Spacing rhythm:** Tailwind's 4 / 6 / 8 scale (`gap-4`, `space-y-6`, `mt-8`)
- **Grid for lists:** `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`

## Navigation

- Top navigation bar with the product name on the left and 3–5 nav links on the right
- Active link gets the primary color; inactive links use `text-slate-600`
- Navigation is the same across all screens (persistent top bar)

```html
<nav class="bg-white border-b border-slate-200 px-6 py-4">
  <div class="max-w-6xl mx-auto flex items-center justify-between">
    <div class="font-bold text-lg">[Název produktu]</div>
    <div class="flex gap-6">
      <a class="text-[primary] font-medium" onclick="showScreen('screen-home')">Přehled</a>
      <a class="text-slate-600 hover:text-slate-900" onclick="showScreen('screen-detail')">Detail</a>
      <!-- ... -->
    </div>
  </div>
</nav>
```

## Screens

- **3–5 screens** as `<section class="screen">` elements
- Only one visible at a time; others have `hidden` class
- Each screen has a page title (`text-3xl font-bold`) and content

## Typography

- Page title: `text-3xl font-bold`
- Section heading: `text-xl font-semibold`
- Body: `text-base`
- Caption: `text-sm text-slate-500`

## Interactions

- Buttons: `rounded-lg px-4 py-2 transition-colors` with clear hover states
- Forms: standard inputs (`border border-slate-300 rounded-lg px-3 py-2 focus:ring-2`)
- Tables OK for lists; cards OK for visual lists
- Use real hover effects (`hover:bg-slate-50`, `hover:shadow-md`)

## Required interactions

At minimum the prototype must support:
1. Navigation between all screens via the nav bar
2. At least 2 in-screen actions (e.g., adding an item to a list, toggling a status, filtering)

## Anti-patterns specific to this form

- ❌ Multiple side-by-side panels (that's `desktop-dataheavy`)
- ❌ Bottom tab bar (that's `mobile`)
- ❌ Chat bubbles as primary interface (that's `chat`)
- ❌ Fixed widths in pixels (use Tailwind responsive classes)
