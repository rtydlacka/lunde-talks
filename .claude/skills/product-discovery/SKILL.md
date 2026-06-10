---
name: product-discovery
description: Generate a lightweight Product Requirements Document (PRD) from a minimal user prompt, using web research to build domain understanding. Use this skill whenever the user provides a short product idea, scope statement, or rough concept and needs a structured starting point for further analysis. Trigger this for phrases like "let's start a discovery for...", "I have an idea for...", "we need a PRD for...", "create a product brief", "udělej discovery", or whenever the conversation moves from a vague idea to wanting structured documentation. This is the FIRST step in a three-phase pipeline (discovery → analysis → prototype) — do not generate user stories, ERDs, or prototypes here; this skill produces only the PRD.
---

# Product Discovery

This skill produces a lightweight **Product Requirements Document (PRD)** from a minimal product concept. It is the first phase of a three-phase analytical pipeline:

```
[brief idea + app form] → product-discovery → prd.md
                                                ↓
                                        requirements-analysis → analysis.md
                                                                    ↓
                                                        clickable-prototype → prototype.html
```

The PRD produced here is the **single source of truth** for the next phases. Downstream skills treat it as authoritative.

## Core principles

### Output language

**All generated content (PRD body, findings, assumptions) MUST be written in Czech.** This skill's instructions are in English, but the artifact is for a Czech-speaking audience. Section headings in the PRD are also in Czech (see template below).

### Web research is mandatory

This skill exists to demonstrate that an analyst does not need deep prior domain knowledge — AI can build it on demand. Skipping research defeats the purpose. Always perform domain research before drafting the PRD.

### Open questions never block

Every open question MUST be paired with a **working assumption** that allows the pipeline to continue. The PRD must be complete and unambiguous on its surface; uncertainty is captured separately, not embedded in the main sections.

### Stay lightweight — 3 minutes per step

This is a 1–2 page PRD for a 30-minute demo, not a 20-page enterprise document. Be concise. Each section should be readable in under 30 seconds, and **the whole step (research + draft) must fit in roughly 3 minutes** — this is the per-step budget shared across the pipeline. Keep web research breadth-first and short (see Step 3), and cut content rather than overrun the budget.

## Required inputs

Before doing anything, the user must provide three things. If any is missing, ask **one** clarifying question to fill the gap, then proceed.

1. **Doména / idea** — what the product is about (e.g., "rezervace tenisového kurtu")
2. **Primary user type** — jednotlivec / malý tým / malá firma / komunita
3. **App form** — one of:
   - `web-responsive` — webová aplikace v prohlížeči (default, pokud nezadáno)
   - `mobile` — mobilní aplikace
   - `desktop-dataheavy` — desktopová aplikace s hustou datovou UI
   - `chat` — konverzační rozhraní
   - `wearable` — aplikace pro nositelná zařízení (hodinky)

The app form drives downstream decisions about scope, user flow, and visual identity.

## Workflow

### Step 1: Parse the input

Extract the three required inputs. Print a one-line confirmation in Czech:
*"Začínám discovery: [doména], pro [uživatel], forma: [forma]."*

### Step 2: Reality check the form-domain combination

Some combinations are constrained (e.g., wearable + "evidence členů malého spolku" — limited input capability on a watch). If you detect a tight fit:

- **Do not refuse or push back.** The audience picked it — work with it.
- **Adjust scope to what makes sense for the form.** A wearable evidence system might just *display* recent records, not allow editing. The full feature lives in a companion app.
- **Explicitly document these constraints in `Goals & non-goals`** as non-goals with a brief reason (e.g., *"Non-goal: vkládání nových záznamů — na hodinkách neproveditelné, řeší doprovodná mobilní/webová aplikace."*).

This is itself an analytical contribution — it teaches the audience that **defining non-goals based on platform constraints is a real BA skill**.

### Step 3: Web research (medium depth)

Perform **5–8 web searches** to build domain understanding. Before each search, print the query in Czech so the audience sees what is being asked.

Recommended research angles:
1. What problem does this domain typically solve? (1 search)
2. What are 2–3 existing solutions and their key features? (2–3 searches) — **bias the search toward the chosen app form** (e.g., "mobilní aplikace pro X", "smartwatch app for X")
3. What domain-specific terminology should the PRD use? (1 search)
4. What are common pitfalls or constraints in this domain? (1–2 searches, e.g., regulations, typical UX patterns)

After research, print a short **"Klíčové findings"** summary in Czech — 3–5 bullet points of what was learned. This is the moment that demonstrates AI-assisted domain orientation; do not skip it.

**Prioritize breadth over depth.** Two minutes of varied searches beats five minutes of one deep dive.

### Step 4: Draft the PRD

Write the PRD to `prd.md` in the working directory, following the template below.

### Step 5: Hand off

End with a one-line summary in Czech, stating that the PRD is ready and the next step is `requirements-analysis`. No long postamble.

## PRD template

Use this exact structure. Section headings in Czech, content in Czech.

```markdown
# PRD: [Název produktu]

> Generováno: [datum] · Fáze: Discovery · Status: pracovní verze

## 0. Forma aplikace

**Vybraná forma:** [web-responsive | mobile | desktop-dataheavy | chat | wearable]

**Implikace pro produkt:**
- [2–3 body, jak forma ovlivňuje rozsah a charakter produktu]

## 1. Problem statement
[1–2 odstavce: jaký problém produkt řeší a proč na tom záleží.]

## 2. Cíloví uživatelé
[Stručný popis 1–2 person. U každé: kdo to je, co je trápí, proč by produkt použili. Pokud forma diktuje kontext použití (např. wearable = za pochodu, glance), zmínit.]

## 3. Doménový kontext
[Co je dobré vědět o této doméně. Klíčové pojmy (glosář 3–6 termínů). Co dělají existující řešení **v této formě**. Tato sekce čerpá z web research — uveď ji explicitně jako "Na základě dostupných zdrojů…".]

## 4. Goals & non-goals

**Goals (co produkt dělá):**
- [3–5 bodů]

**Non-goals (co produkt explicitně NEDĚLÁ):**
- [2–4 body — toto je kritické pro scope discipline v dalších fázích]
- [Pokud forma diktuje omezení, uvést je zde s krátkým zdůvodněním]

## 5. Klíčové funkce
[3–8 hlavních funkcí. Každá jako jedna věta. Bez detailů — ty patří do analysis fáze. Drž se spodní hranice; více funkcí přidávej jen tehdy, když je doména a forma skutečně vyžadují — analytická fáze z nich dělá user stories (max 8).]

1. **[Název funkce]** — [stručný popis]
2. ...

## 6. Constraints
[Technické, časové, regulatorní omezení **a specifika dané formy** (např. omezený screen real estate u wearable). Pokud doména nemá výrazné constraints kromě formy, uvést jen ty.]

## 7. Success metrics
[1–2 měřitelné metriky. Buď konkrétní — ne "spokojenost uživatelů", ale "uživatel dokončí rezervaci do 60 sekund".]

## 8. Tone & audience archetype

**Vybraný archetyp:** [jeden z: Trustworthy / Energetic / Calm / Playful / Utility]

**Zdůvodnění:** [1–2 věty, proč právě tento archetyp vychází z domény, uživatelů a formy.]

**Implikace pro vizuální identitu:**
- Tón komunikace: [např. profesionální / přátelský / hravý]
- Barevné ladění: [např. studené a střízlivé / teplé a energické]
- Hustota informací: [vzdušná / kompaktní] — pozn.: u wearable a chat formy vždy vzdušná

*Tato sekce řídí vizuální rozhodnutí v prototypovací fázi.*

## 9. Předpoklady a otevřené otázky

> Každá otevřená otázka má pracovní předpoklad, aby pipeline mohla pokračovat bez blokace. Předpoklady je třeba validovat se stakeholdery, ale pro účely další analýzy a prototypu se berou jako fakta.

**Předpoklady (z minimálního zadání domyšleno):**
- [Bod, který AI domyslela, protože nebyl v zadání]
- ...

**Otevřené otázky s pracovními předpoklady:**
- **Otázka:** [konkrétní otázka]
  **Pracovní předpoklad:** [konkrétní default rozhodnutí]
- ...
```

## Quality bar

A successful PRD:

- Fits on 1–2 pages when printed.
- Is fully in Czech (except YAML frontmatter and comments).
- **Has sekce 0 (Forma aplikace) filled with the chosen platform and concrete implications.**
- Has at least 3 items in `Předpoklady` and at least 2 items in `Otevřené otázky` — if AI sees nothing to flag, it is not thinking critically enough.
- Has every open question paired with a working assumption (no orphan questions).
- Cites web research in `Doménový kontext` — at minimum a phrase like *"Na základě běžné praxe v této doméně…"*.
- States the tone archetype explicitly with reasoning — this is the hand-off to the prototype phase.
- For constrained form-domain combinations: explicitly lists platform-driven non-goals in sekce 4.

## Anti-patterns

- ❌ Skipping web research because "I already know the domain". The research step IS the demo value.
- ❌ Skipping sekce 0 (Forma aplikace). It drives the entire downstream pipeline.
- ❌ Pushing back on a constrained form-domain combination ("wearable nedává smysl pro X"). Adjust scope, document constraints, proceed.
- ❌ Generating PRD content in English. Output must be Czech.
- ❌ Writing open questions without working assumptions. Every question must have a default.
- ❌ Adding sections beyond the template. Lightweight means lightweight.
- ❌ Writing more than 2 pages. Cut, don't pad.
- ❌ Stalling on missing input. Ask at most ONE clarifying question, then proceed with reasonable defaults (and document them in `Předpoklady`).
- ❌ Generating user stories, ERDs, or any analysis artifacts here. That belongs to the next skill.
