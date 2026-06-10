---
name: clickable-prototype
description: Generate a self-contained clickable HTML prototype from PRD and analysis artifacts. Use this skill whenever the user asks for a prototype, mockup, clickable demo, MVP visualization, or wants to "see" what the analyzed product would look like. Trigger this even if the user just says things like "vytvoř prototyp", "udělej klikací demo", "vibecode it", or "ukaž to" — the goal is always the same: a single-file, no-backend, visually polished, navigable prototype that fits the chosen app form. This is the THIRD and final step in a three-phase pipeline (discovery → analysis → prototype).
---

# Clickable Prototype

This skill produces a **single-file, clickable HTML prototype** from the artifacts of the previous two phases. The output is intentionally **not** a production-ready application.

```
prd.md + analysis.md → clickable-prototype → prototype.html
```

## Core principles

### Read the artifacts first

Read `prd.md` and `analysis.md` from the working directory **before doing anything else**. Both are required inputs.

From `prd.md`, extract:
- **App form** (sekce 0) — determines which form-specific reference to load
- **Tone & audience archetype** (sekce 8) — determines visual identity
- Goals and non-goals (for scope discipline)

From `analysis.md`, extract:
- User stories — determine the screens / interactions to build
- Glossary — terminology must match the prototype's labels
- Data model — informs the structure of mock data
- Main flow — informs the primary navigation path

If either file is missing, stop and tell the user which prior phase to run.

### Output language

**All user-facing text in the prototype (labels, headings, mock data, button copy) MUST be in Czech.** HTML attributes, code comments, and CSS classes stay in English.

### One file, no dependencies beyond Tailwind CDN

The output is **always a single `prototype.html` file**. The only external dependency permitted is Tailwind CSS via CDN. No build step, no npm, no bundler.

Hard exclusions:
- No backend, no API calls, no `fetch()` to real services.
- No `localStorage`/`sessionStorage` for persistence — use in-memory JS objects only.
- No authentication flow (unless it's literally the core feature; if so, fake it with one button).
- No external libraries beyond Tailwind CDN.
- No icon libraries — use inline SVG only.
- No external fonts — system font stack only.

### Visual identity is derived, not fixed

The visual style is **derived from the tone archetype in PRD sekce 8**, not hardcoded. Same prototype skill produces visually different prototypes for different domains. This is a feature, not a bug.

Document the derived design tokens at the top of the file as a comment block, so the reasoning is visible to anyone reading the file.

### Scope discipline

- **Time budget: ~3 minutes per step**, shared across the pipeline. This is the most build-heavy phase, so the scope knobs below are the hard limit that keeps it inside the budget — if you risk overrunning, cut a screen, never expand. A tight prototype that lands in time beats a richer one that overruns the demo.
- **Maximum 5 screens/views** (fewer for wearable — see reference).
- **Happy path only.** No error states, no edge cases, no empty states unless one is the core demonstration.
- **One primary user role.** If analysis describes multiple, prototype the most important.
- **Mock data lives in a single JS object** at the top of the script section.

## Workflow

### Step 1: Read inputs

Read `prd.md` and `analysis.md`. Print a one-line confirmation in Czech:
*"Načteno PRD a analýza pro [název produktu], forma: [forma], archetyp: [archetyp]."*

### Step 2: Derive visual identity

Based on the tone archetype from PRD sekce 8, lock in design tokens. Use this mapping as a starting point:

- **Trustworthy / Professional** → primary: `slate-700` or `indigo-700`, background: `slate-50`, accents: cool, restrained, generous whitespace
- **Energetic / Active** → primary: `orange-500` or `rose-500`, background: `white` or `amber-50`, bold weights, saturated accents
- **Calm / Personal** → primary: `emerald-600` or `teal-600`, background: `stone-50`, muted/desaturated, rounded shapes
- **Playful / Social** → primary: `fuchsia-500` or `violet-500`, background: `white`, warm accents, friendly rounded shapes
- **Utility / Neutral** → primary: `slate-600`, background: `slate-50`, single accent (e.g., `sky-600`), dense layout, minimal decoration

Adjust the exact Tailwind classes based on what looks coherent. **Lock the tokens** before generating any markup, and document them at the top of the file as a comment.

### Step 3: Load the form-specific reference

Based on the app form from PRD sekce 0, **read the corresponding reference file** from `references/`:

- `web-responsive` → `references/web-responsive.md`
- `mobile` → `references/mobile.md`
- `desktop-dataheavy` → `references/desktop-dataheavy.md`
- `chat` → `references/chat.md`
- `wearable` → `references/wearable.md`

The reference file specifies the HTML skeleton, layout rules, viewport, navigation pattern, and form-specific anti-patterns. Follow it.

### Step 4: Plan the screens

From the user stories, identify the screens / views needed. Print the list in Czech before generating code:
*"Plánuji obrazovky: [seznam]. Mimo rozsah: [seznam]."*

Respect the form-specific maximum (5 for most, 3 for wearable).

### Step 5: Generate the prototype

Generate the single `prototype.html` file. Follow the structure required by the form-specific reference.

### Step 6: Hand off

End with a one-line summary in Czech, naming the screens and what's clickable. No long postamble.

## Common HTML structure

All forms share this top-level skeleton, with the body content driven by the form-specific reference:

```html
<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>[Název produktu] — Prototyp</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <!--
    === DESIGN TOKENS (derived from PRD archetyp: [archetyp]) ===
    Primary: [class]
    Background: [class]
    Surface: [class]
    Text primary: [class]
    Text secondary: [class]

    === OUT OF SCOPE ===
    - [features deliberately omitted, from PRD non-goals or analysis "Mimo rozsah"]
  -->

  <!-- Form-specific layout — see references/[form].md -->

  <script>
    // === MOCK DATA ===
    const data = { /* derived from analysis ERD */ };

    // === NAVIGATION ===
    function showScreen(id) { /* hide all .screen, show #id */ }

    // === INTERACTIONS ===
    // (in-memory state changes, toggling, filtering)
  </script>
</body>
</html>
```

## Mock data guidelines

- 3–6 example records per entity (enough to look real, few enough to scan).
- Names, dates, numbers feel realistic to the domain — **not** "Item 1", "Lorem ipsum".
- Use **Czech names, Czech place names, realistic Czech-language data**.
- All mock data in **one** JS object at the top of the script block.

## Quality bar

A successful prototype:

- Opens by double-click in a browser. No server, no build.
- Looks visually polished and **coherent with the chosen archetype** — a "Trustworthy" prototype does not look like a "Playful" one.
- Has at least 3 working interactions (navigation between screens, plus at least 2 in-screen actions).
- Uses Czech labels and mock data throughout.
- Includes a comment block at the top documenting derived design tokens and out-of-scope items.
- Matches the form-specific layout from the reference file.

## Anti-patterns

- ❌ Starting without reading `prd.md` AND `analysis.md`. Both are required inputs.
- ❌ Ignoring the form-specific reference. The reference is mandatory, not advisory.
- ❌ Using a fixed color palette regardless of archetype. Derive from PRD sekce 8.
- ❌ Generating multiple files. One `prototype.html`. Always.
- ❌ English labels or mock data. Czech everywhere user-facing.
- ❌ Adding "TODO" comments for missing features. List them in `OUT OF SCOPE` at the top instead.
- ❌ Using emoji as icons. Use inline SVG.
- ❌ Implementing real validation, error handling, or auth.
- ❌ Suggesting "next steps to make this production-ready" unless explicitly asked.
- ❌ Writing a long preamble or postamble. Confirm inputs, generate, summarize in one line.
- ❌ Adding features beyond what's in PRD goals and analysis user stories.

## Reference files

Form-specific layout, navigation, and interaction rules live in:

- `references/web-responsive.md` — standard responsive web app
- `references/mobile.md` — phone viewport simulation
- `references/desktop-dataheavy.md` — wide, data-rich desktop UI
- `references/chat.md` — conversational interface
- `references/wearable.md` — smartwatch / wearable simulation

Load only the one matching the PRD's app form.
