# BA Pipeline — Claude Code Skills

Tři navazující skilly pro Claude Code, které demonstrují AI-asistovanou analytickou práci od minimálního zadání až po klikací prototyp.

## Pipeline

```
[zadání + forma aplikace]
        ↓
   product-discovery  →  prd.md
        ↓
 requirements-analysis  →  analysis.md
        ↓
  clickable-prototype  →  prototype.html
```

Každá fáze produkuje jeden soubor, který je vstupem pro fázi další. Pipeline je deterministická: výstup jedné fáze plně determinuje vstup další.

## Instalace

Rozbalte do kořene Claude Code projektu. Výsledná struktura:

```
your-project/
└── .claude/
    └── skills/
        ├── product-discovery/
        │   └── SKILL.md
        ├── requirements-analysis/
        │   └── SKILL.md
        └── clickable-prototype/
            ├── SKILL.md
            └── references/
                ├── web-responsive.md
                ├── mobile.md
                ├── desktop-dataheavy.md
                ├── chat.md
                └── wearable.md
```

Skilly se aktivují automaticky podle obsahu promptu — není potřeba je explicitně volat.

## Použití (live demo workflow)

### 1. Discovery

```
Spusť discovery pro [doména], pro [uživatel], forma: [forma].
```

Příklady forem: `web-responsive`, `mobile`, `desktop-dataheavy`, `chat`, `wearable`.

Skill provede 5–8 web vyhledávání, vypíše findings a vytvoří `prd.md` (1–2 strany, v češtině).

### 2. Analysis

```
Rozpracuj PRD do analýzy.
```

Skill přečte `prd.md`, vygeneruje user stories, datový model a flow diagramy. Výstup: `analysis.md`.

### 3. Prototype

```
Vytvoř klikací prototyp.
```

Skill přečte `prd.md` a `analysis.md`, odvodí vizuální identitu z tone archetype, načte odpovídající form-specific referenci a vygeneruje `prototype.html` — jediný soubor, otevíratelný v prohlížeči dvojklikem.

## Klíčové vlastnosti

**Konzistence napříč pipeline:**
- Terminologie ze sekce „Glosář" v analýze se propisuje do labelů v prototypu
- Tone archetype z PRD řídí barevnou paletu prototypu
- Working assumptions z PRD se berou jako fakta v dalších fázích

**Nikdy neblokovat:**
- Otevřené otázky vždy mají working assumption
- Chybějící informace = zaznamenat předpoklad a pokračovat
- Žádné fáze pipeline nečekají na manuální vstup po spuštění

**Disciplinovaný scope:**
- PRD: 1–2 strany
- Analýza: max 5 user stories
- Prototyp: max 5 obrazovek (2–3 pro wearable)

**Form-aware:**
Všechny tři skilly reagují na formu aplikace (`web-responsive` / `mobile` / `desktop-dataheavy` / `chat` / `wearable`). User stories pro chat jsou intent-based, pro wearable atomic glance-based, pro desktop dense — atd.

