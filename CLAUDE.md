# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not** a software project — it is a bundle of three Claude Code **skills** in `.claude/skills/` that form a deterministic BA pipeline. There is no build, no tests, no runtime. Work in this repo means editing the skills (`SKILL.md` files and the `references/*.md` files under `clickable-prototype`).

The skills are intended to be activated automatically by the model in *another* project (the user copies `.claude/` into a target working directory). They are not invoked from this repo itself.

## Pipeline architecture

Three skills, executed in order, each producing one artifact that is the sole input to the next:

```
[idea + app form] → product-discovery → prd.md
                                          ↓
                            requirements-analysis → analysis.md
                                                       ↓
                                          clickable-prototype → prototype.html
```

Key cross-skill contracts — when editing one skill, check that you do not break these:

- **`prd.md` sekce 0 (Forma aplikace)** is read by both downstream skills. The five allowed values (`web-responsive` / `mobile` / `desktop-dataheavy` / `chat` / `wearable`) drive form-specific branches in `requirements-analysis` (story style, flow type, ERD size) and select the matching `references/<form>.md` in `clickable-prototype`.
- **`prd.md` sekce 8 (Tone & audience archetype)** is the only signal `clickable-prototype` uses to derive visual identity. The five archetypes (Trustworthy / Energetic / Calm / Playful / Utility) map to Tailwind token sets in `clickable-prototype/SKILL.md` Step 2.
- **Glossary in `analysis.md`** must be terminologically consistent with labels generated in `prototype.html`.
- **Working assumptions** from PRD sekce 9 are treated as facts by later phases. Open questions never block — they always have a paired working assumption.

If you change the name of a section, the list of allowed app forms, or the list of archetypes in one skill, you must update the other two.

## Hard scope limits (do not loosen without reason)

These are intentional discipline knobs for a 30-minute live demo; they are referenced in multiple skills' "Quality bar" and "Anti-patterns" sections:

- PRD: 1–2 pages, 3–8 key features, ≥3 assumptions, ≥2 open questions
- Analysis: ≤8 user stories, 1–2 flows (second only for a genuinely distinct journey/role), 1 ERD (3–6 entities; 1–3 for wearable)
- Prototype: ≤5 screens (≤3 for wearable), 1 file, only external dep is Tailwind CDN — note: one screen may host several stories, so 8 stories still fit; raise this cap only if screens genuinely run out

## Output-language rule

All artifact content (PRD body, user stories, diagram labels, prototype labels and mock data) is generated in **Czech**. SKILL.md instruction files are in English; Mermaid keywords and HTML attributes stay in English. Section headings inside artifacts are Czech. When editing skills, preserve this split.

## Form-specific references

`clickable-prototype/references/<form>.md` are loaded conditionally based on PRD sekce 0. Each defines the HTML skeleton, viewport, navigation pattern, and anti-patterns for one app form. Keep them in sync with the form list in `product-discovery` sekce 0 and the form-specific rules block in `requirements-analysis`.

## When editing skills

- Each `SKILL.md` has YAML frontmatter (`name`, `description`) that controls auto-activation. The `description` field is the trigger surface — keep its phrasing aligned with how a Czech-speaking user would naturally ask ("rozpracuj to do analýzy", "udělej prototyp", etc.).
- The Anti-patterns sections are load-bearing; they prevent failure modes observed in prior demos. Prefer adding to them over removing.
- The README.md "Doporučená vylepšení po prvním demu" notes that the skills are expected to be iterated after live use — verzování a iterace in git is the intended workflow.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan at
`specs/001-analyst-dev-handoff/plan.md`.
<!-- SPECKIT END -->
