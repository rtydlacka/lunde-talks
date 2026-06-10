# Reference: Wearable (Smartwatch)

Smartwatch / wearable application simulated as a small circular viewport. The most visually distinctive form — sells the "this is a watch" illusion immediately.

## Layout

- **Outer wrapper:** dark background framing the watch
- **Watch frame:** circular, fixed `240 × 240px`, with a subtle bezel
  ```html
  <body class="bg-slate-900 min-h-screen flex items-center justify-center p-4">
    <div class="relative">
      <!-- Bezel -->
      <div class="w-[280px] h-[280px] rounded-full bg-slate-800 shadow-2xl flex items-center justify-center">
        <!-- Screen -->
        <div class="w-[240px] h-[240px] rounded-full bg-black overflow-hidden relative">
          <!-- Screens go here -->
        </div>
      </div>
    </div>
  </body>
  ```

## Screen constraints

- **Background:** always `bg-black` (mimics OLED watch display)
- **Text colors:** white (`text-white`) and `text-slate-400` for secondary
- **Primary color:** the archetype-derived color, but **boosted in saturation/brightness** for visibility on black (e.g., `emerald-600` becomes `emerald-400`)
- **No card backgrounds.** Content sits directly on black.
- **Padding:** `p-6` is the minimum from the visible circle edge (corners are clipped by the round mask)

## Content rules

- **One primary info + max one action per screen.** That's it.
- Large, glanceable typography:
  - Hero number / time: `text-4xl font-bold`
  - Title: `text-xs uppercase tracking-wider text-slate-400`
  - Secondary text: `text-sm`
- Center content vertically and horizontally — use flex layouts
- No multi-line paragraphs. Headlines and labels only.

## Screens

- **2–3 screens maximum.** More is unusable in a demo.
- Each screen is a `<section class="screen w-full h-full flex flex-col items-center justify-center text-white">`

## Navigation

- **Page dots at the bottom:** small indicators showing current screen position
  ```html
  <div class="absolute bottom-3 left-0 right-0 flex justify-center gap-1.5">
    <span class="w-1.5 h-1.5 rounded-full bg-white"></span>
    <span class="w-1.5 h-1.5 rounded-full bg-slate-600"></span>
    <span class="w-1.5 h-1.5 rounded-full bg-slate-600"></span>
  </div>
  ```
- **Left/right arrow buttons** as transparent overlays for navigation between screens (simulates swipe)
  ```html
  <button class="absolute left-2 top-1/2 -translate-y-1/2 text-slate-500 hover:text-white" onclick="prevScreen()">‹</button>
  <button class="absolute right-2 top-1/2 -translate-y-1/2 text-slate-500 hover:text-white" onclick="nextScreen()">›</button>
  ```
- Page dots update to reflect current screen

## Primary action button

When a screen has an action, it's a single, large, centered button:

```html
<button class="mt-4 px-5 py-2 rounded-full bg-[primary] text-white text-sm font-medium">
  [Akce]
</button>
```

No multiple buttons per screen. Pick one.

## Mock data

Minimalistic:
- 1–2 numbers
- 1 short label
- Optional: 1 time/date
- Optional: 1 status indicator (small colored dot)

If the analysis has more data than can fit, the prototype shows the **most glanceable subset** and notes in the OUT_OF_SCOPE comment that the rest lives in a companion app/web.

## Required interactions

1. Navigation between 2–3 screens via left/right arrows (or page dot taps)
2. At least 1 action button that triggers a visible state change (e.g., "Potvrdit" → screen updates to "✓ Potvrzeno")

## Companion app note

Wearables typically pair with a phone/web companion app. **Do not build the companion** — but **explicitly mention in the OUT_OF_SCOPE comment** that features requiring text input, complex editing, or detailed configuration live in the companion app.

## Anti-patterns specific to this form

- ❌ More than 3 screens
- ❌ Multi-line paragraphs of text
- ❌ Forms with text input fields (impossible on a watch)
- ❌ Tables, lists with more than 3 items
- ❌ Multiple buttons per screen
- ❌ Light backgrounds (always black)
- ❌ Square viewport (always round — that's the point)
- ❌ Tiny text (`text-xs` for body) — must be glanceable
- ❌ Trying to fit complex flows — note them as companion-app features in OUT_OF_SCOPE
