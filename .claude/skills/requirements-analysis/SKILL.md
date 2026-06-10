---
name: requirements-analysis
description: Transform a Product Requirements Document (PRD) into structured analytical artifacts ready for development — user stories with acceptance criteria, a data model, and process flow diagrams. Use this skill whenever the user has a PRD ready and wants to move from "what the product does" to "how it is built", or asks for user stories, acceptance criteria, ERDs, BPMN/flowchart diagrams, or "detailní analýzu". Trigger for phrases like "rozpracuj to do analýzy", "udělej user stories", "připrav to pro vývoj", "vytvoř ERD". This is the SECOND step in a three-phase pipeline (discovery → analysis → prototype) — assumes prd.md exists as input; do not generate prototypes or HTML here.
---

# Requirements Analysis

This skill transforms a PRD into **structured analytical artifacts** that are simultaneously human-readable and machine-feedable (for the prototype phase).

```
prd.md → requirements-analysis → analysis.md → clickable-prototype
```

## Core principles

### Output language

**All generated content MUST be written in Czech.** Section headings, story text, glossary terms, diagram labels — everything user-facing in Czech. Mermaid syntax keywords (`flowchart TD`, `erDiagram`) stay in English.

### PRD is the source of truth

Read `prd.md` from the working directory **before doing anything else**. Treat its contents — including working assumptions and the chosen app form — as authoritative facts. Do not contradict the PRD, do not add features beyond it, do not re-debate its decisions.

If `prd.md` does not exist, stop and tell the user to run `product-discovery` first.

### Form-aware analysis

The app form from PRD sekce 0 drives several decisions in this skill. Read it first, then apply the form-specific rules from the section "Form-specific rules" below.

### Diagrams are mandatory and inline

**Every analysis MUST contain exactly two diagrams, always, no exceptions:**

1. **A user-flow diagram** — a Mermaid `flowchart` of the main user journey. This is *always* a flowchart (`flowchart TD`), for every app form. For `chat` it models the conversation flow and for `wearable` the glance flow, but the diagram type stays `flowchart` and the section is still the primary user-flow diagram. Never replace it with prose, a bullet list, or a numbered list.
2. **A data-model diagram** — a Mermaid `erDiagram`. This appears even for tiny domains (down to 1–2 entities for `chat`/`wearable`); a small ERD is still an ERD. Never describe the data model in prose instead of drawing it.

Neither diagram is ever optional, and neither may be skipped for being "obvious" or "too small". If you are tight on the time budget (below), shrink the diagram (fewer nodes/entities) — never drop it.

A **second, secondary flow** is optional — add it only when the stories genuinely split into two distinct journeys (e.g., a primary user role and a separate admin/creator role). The optional state model (Step 6) is the only other diagram.

All diagrams must be written as **Mermaid code blocks inline in the Markdown file** — not separate files, not images.

### Open questions still don't block

Same pattern as Discovery: any new uncertainty discovered during analysis is logged as a working assumption + open question pair. Pipeline never stalls.

### Time budget — 3 minutes per step

This step is part of a 30-minute live demo. **The whole analysis must be producible in roughly 3 minutes**, and each numbered step below should take well under a minute. The scope knobs in "Discipline over completeness" exist to enforce this budget — they are not aspirational, they are the time limit.

If you find yourself running long, the fix is always to **cut scope, never to drop a diagram**: fewer stories, fewer acceptance criteria, a smaller ERD, a shorter flow. The two mandatory diagrams (user-flow flowchart + ERD) stay in every time, just sized to fit.

### Discipline over completeness

The audience is a 30-minute demo, not an enterprise rollout. **3–8 user stories. One mandatory user-flow flowchart (+ optional second flow). One mandatory ERD.** If the PRD implies more, pick the most important and note the rest as out of scope. Stay near the lower end unless the PRD genuinely spans enough to need more — *right-sized* beats *more*. A smaller analysis that lands in 3 minutes beats a complete one that overruns the demo.

## Workflow

### Step 1: Read the PRD

Read `prd.md` and extract:
- **App form** from sekce 0 (this drives form-specific rules below)
- The list of key features (sekce 5)
- The list of goals and non-goals (sekce 4)
- Working assumptions from sekce 9
- The tone archetype (sekce 8 — pass through to prototype, do not need to use here)

Print a one-line confirmation in Czech: *"Načten PRD pro [název produktu], forma: [forma]. Identifikováno [N] klíčových funkcí."*

### Step 2: Build the glossary

Identify 5–10 key domain terms that will appear in stories, the data model, and the prototype. Define each in one sentence. Consistency of terminology across artifacts is critical — pick one term per concept and stick with it.

### Step 3: Write user stories

For each key feature from the PRD, write **one user story** in Connextra format with **Given-When-Then acceptance criteria**.

Hard limit: **maximum 8 stories total.** If the PRD has more features, pick the 8 most important and list the rest under `Mimo rozsah analýzy`. Do not pad toward 8 — only write the stories the PRD features actually justify.

**Apply form-specific story rules (see "Form-specific rules" below).**

Each story must have:
- **Title** (short, in Czech)
- **Connextra format**: *"Jako [role] chci [funkce], abych [přínos]."*
- **2–4 acceptance criteria** in Given-When-Then format: *"Když [situace], pak [očekávání]."*
- **Reference to PRD feature** (just the number, e.g., "PRD §5.2")

### Step 4: Design the flow(s)

Pick the **single most important user journey** and draw it as a Mermaid `flowchart`. This primary user-flow diagram is **always produced** — there is no analysis without it. Use `flowchart TD` regardless of form.

**Optionally add a second flow** when the stories split into two genuinely distinct journeys — most commonly a second user role (e.g., creator/admin vs. consumer) or a clearly separate process that does not fit on the primary path. Do not split one journey artificially just to produce two diagrams; if everything fits one readable flow, keep one. Maximum two flows.

When you draw two flows, give each its own subheading (e.g., *"Hlavní user flow"* and *"Vedlejší flow: [název]"*) so they stay readable.

**Apply form-specific flow rules (see "Form-specific rules" below).**

General requirements (apply to all forms, per flow):
- Czech labels on nodes.
- 5–12 nodes maximum per flow. Larger flows are unreadable in a demo.
- Mark start and end clearly.

### Step 5: Design the data model

Identify entities from the user stories and glossary, then draw a Mermaid ERD. This data-model diagram is **always produced**, even when the domain is small — never substitute prose for it.

Requirements:
- Use `erDiagram`.
- 3–6 entities (1–3 for wearable — see form-specific rules).
- Each entity has 3–6 attributes max — only the essentials. No `created_at`, `updated_at`, `id` boilerplate unless semantically important.
- Relationships labeled in Czech (e.g., `"vytváří"`, `"obsahuje"`).
- Attribute types kept simple (`string`, `int`, `date`, `bool`).

### Step 6: State model (conditional)

**Only include if one entity has a meaningful lifecycle** (e.g., rezervace: nová → potvrzená → zrušená). If no entity has clear states, omit this section entirely — do not invent states to fill space.

If included, use Mermaid `stateDiagram-v2` with Czech state names.

### Step 7: Document assumptions

Two subsections:
- **Převzato z PRD** — list the working assumptions from PRD that this analysis builds on (brief).
- **Nové předpoklady z této fáze** — any new assumptions the analysis introduced. Each follows assumption + working default pattern.

### Step 8: Hand off

End with a one-line summary in Czech, stating analysis is ready and next step is `clickable-prototype`. No long postamble.

## Form-specific rules

### `web-responsive` (default)

- **Stories:** standard, click-based language ("klikne", "vyplní formulář", "vybere z dropdown").
- **Flow:** classic process flowchart (`flowchart TD`). 5–12 nodes, at least one decision diamond.
- **ERD:** 3–6 entities.

### `mobile`

- **Stories:** atomic — **one screen = one story = one primary action**. No multi-step forms in a single story.
- **Flow:** classic process flowchart, but bias toward linear flow with fewer decision points (mobile UX favors linearity).
- **ERD:** 3–5 entities. Note in the description if data is primarily local vs. synced.

### `desktop-dataheavy`

- **Stories:** can be denser — describing tables, filters, bulk operations is fine. Acceptance criteria often involve data states (empty, loaded, filtered).
- **Flow:** process flowchart with multiple decision points (filtering, sorting, batch actions).
- **ERD:** can be on the larger side (4–6 entities), reflecting data-rich nature.

### `chat`

- **Stories:** describe **intents and responses**, not clicks. Format: *"Jako [role] chci, aby asistent uměl [intent], abych [přínos]."*
- **Acceptance criteria:** *"Když uživatel napíše [vzor zprávy], pak asistent odpoví [typ odpovědi]."*
- **Flow:** use Mermaid `flowchart TD` to draw **conversation flow** — user intent → assistant response → possible follow-ups. Often has loop-back arrows (clarifying questions). Title the section *"Hlavní konverzační flow"* instead of *"Hlavní user flow"*.
- **ERD:** typically small (1–3 entities — often just `Konverzace`, `Zprava`, optional `Kontext`).

### `wearable`

- **Stories:** extremely atomic. One glance, one action. Common patterns: *"podívat se na", "zobrazit", "rychle potvrdit"*. Avoid stories that require text input or multi-step interaction.
- **Flow:** **glance-based flow** — what info appears in what context (e.g., notification → tap → detail → quick action). Linear, no complex branching. Title the section *"Hlavní glance flow"* instead of *"Hlavní user flow"*.
- **ERD:** very small (1–3 entities). Typically wearable just displays a subset of data living in a companion app/backend — note this explicitly.

## analysis.md template

```markdown
# Analýza: [Název produktu]

> Vstup: prd.md · Fáze: Analysis · Forma: [forma] · Status: pracovní verze

## 1. Glosář

| Termín | Definice |
|---|---|
| [Termín 1] | [Jednovětá definice] |
| ... | ... |

## 2. User stories

### Story 1: [Krátký název]

**Jako** [role] **chci** [funkce], **abych** [přínos].

*Pokrývá PRD §5.[X]*

**Akceptační kritéria:**
- Když [situace], pak [očekávání].
- Když [situace], pak [očekávání].

---

### Story 2: ...

*(maximálně 8 stories)*

### Mimo rozsah analýzy

[Pokud bylo v PRD víc funkcí, vyjmenovat je zde.]

## 3. Hlavní [user / konverzační / glance] flow

[Stručný popis flow v jedné větě.]

\`\`\`mermaid
flowchart TD
    Start([Start]) --> A[Krok 1]
    A --> B{Rozhodnutí?}
    B -->|Ano| C[Krok 2a]
    B -->|Ne| D[Krok 2b]
    C --> Konec([Konec])
    D --> Konec
\`\`\`

### Vedlejší flow: [název] *(volitelné — jen pokud existují dvě odlišné cesty, např. druhá role)*

[Stručný popis druhého flow v jedné větě. Vynechat, pokud vše sedí do jednoho flow.]

\`\`\`mermaid
flowchart TD
    Start2([Start]) --> X[Krok 1]
    X --> Konec2([Konec])
\`\`\`

## 4. Datový model

[Stručný popis modelu v jedné větě. U wearable a chat zmínit, kde data primárně žijí.]

\`\`\`mermaid
erDiagram
    ENTITA1 ||--o{ ENTITA2 : "vztah"
    ENTITA1 {
        string nazev
        date datum
    }
    ENTITA2 {
        string popis
        int hodnota
    }
\`\`\`

## 5. Stavový model
*(volitelná sekce — vynechat, pokud žádná entita nemá výrazné stavy)*

\`\`\`mermaid
stateDiagram-v2
    [*] --> Nova
    Nova --> Potvrzena
    Potvrzena --> Dokoncena
    Potvrzena --> Zrusena
    Dokoncena --> [*]
    Zrusena --> [*]
\`\`\`

## 6. Předpoklady

**Převzato z PRD:**
- [Stručná reference na working assumption z PRD]
- ...

**Nové předpoklady z této fáze:**
- **Předpoklad:** [popis]
  **Důvod:** [proč to bylo potřeba domyslet]
- ...
```

## Quality bar

A successful analysis:

- Fully in Czech (except Mermaid keywords).
- Has 3–8 user stories, each with 2–4 acceptance criteria.
- Story style matches the app form (atomic for mobile/wearable, intent-based for chat, click-based for web/desktop).
- Every story explicitly references a PRD feature (e.g., "Pokrývá PRD §5.2").
- **Always** has a Mermaid `flowchart` user-flow diagram **and** a Mermaid `erDiagram` data model — both present, both renderable as-is, neither replaced by prose. (Optionally a second flow and/or a state model.)
- The user-flow diagram is a `flowchart` for every form; its content matches the form (process flow / conversation flow / glance flow).
- Is sized to be produced in roughly 3 minutes — scope was cut rather than overrun, but the two mandatory diagrams stayed in.
- Has a glossary with 5–10 terms used consistently throughout.
- Terminology in stories, diagrams, and glossary matches exactly. If the glossary says "Rezervace", stories don't say "booking" or "termín".
- Preserves the working assumptions from PRD and adds new ones only if necessary.

## Anti-patterns

- ❌ Starting without reading `prd.md`. The PRD is the contract — read it first.
- ❌ Ignoring sekce 0 (forma) from PRD. The form drives story style and flow type.
- ❌ Adding features that are not in the PRD. Scope is locked at Discovery.
- ❌ Re-debating decisions made in PRD (e.g., changing target users, dropping a "non-goal" into goals).
- ❌ Generating more than 8 user stories. Discipline over completeness.
- ❌ Forcing a second flow when one journey covers the stories. Two flows are for two genuinely distinct journeys, not for padding.
- ❌ Click-based stories for chat or wearable forms. Use intent-based / glance-based language.
- ❌ Stuffing the ERD with `id`, `created_at`, `updated_at` on every entity. Include only semantically meaningful attributes.
- ❌ Generating diagrams as external files or images. Mermaid code blocks inline only.
- ❌ Skipping or replacing either mandatory diagram. The user-flow flowchart and the ERD are non-negotiable — describing the flow or data model in prose instead of drawing it is a failure, even for a tiny domain.
- ❌ Dropping a diagram to save time. When over the 3-minute budget, cut stories/criteria/entities — never the diagrams.
- ❌ Inventing a state model for an entity that doesn't have meaningful states.
- ❌ Switching terminology between sections. Pick once, use everywhere.
- ❌ Writing implementation details (specific frameworks, libraries, SQL schemas). This is analysis, not implementation.
- ❌ Generating any HTML, prototype, or UI mockup. That is the next skill.
- ❌ Asking the user clarifying questions about PRD content. If unclear, log as a new working assumption and proceed.
