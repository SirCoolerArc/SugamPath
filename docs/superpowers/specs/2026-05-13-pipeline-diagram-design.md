# SugamPath Pipeline Diagram — Design Spec

**Date:** 2026-05-13  
**Status:** Approved by user

---

## Goal

Replace the two ASCII-art pipeline diagrams in `README.md` with a single, unified, professional SVG diagram that:

1. Covers the entire system end-to-end (browser → API → Gemini → output)
2. Makes the four safety guarantees explicitly visible as labelled callouts
3. Exports cleanly from Excalidraw as an SVG for embedding in the README
4. Serves as the primary visual aid for interview/presentation explanations

---

## Deliverables

| Deliverable | Path |
|---|---|
| Excalidraw JSON | `docs/pipeline.excalidraw` |
| Exported SVG | `docs/pipeline.svg` |
| README update | Replace both ASCII blocks with `![SugamPath pipeline](docs/pipeline.svg)` |

---

## Diagram structure — top-to-bottom waterfall

### Layout

Three tiers stacked vertically, separated by light grey dashed horizontal divider lines with tier labels on the left margin:

```
┌─────────────────────────────────────────────────┐
│  BROWSER TIER                                   │
├─────────────────────────────────────────────────┤
│  API SERVER TIER           │  ISL PROXY COLUMN  │
│  (main pipeline + routes)  │  (right side)      │
├─────────────────────────────────────────────────┤
│  LLM TIER                                       │
└─────────────────────────────────────────────────┘
```

The API server tier is the tallest section — it contains all pipeline detail. The browser and LLM tiers are compact.

---

## Node-by-node spec

### BROWSER TIER

**Node: Browser**
- Shape: wide rounded rectangle
- Fill: white, dark border
- Label:
  ```
  Browser
  Next.js client · idle → processing → result → error
  Per-(level, language) cache · Web Speech API (voice query)
  ```
- Three arrows leaving downward:
  - **Primary (thick dark arrow):** `POST /api/process` — "document upload (multipart)"
  - **Secondary (thin grey arrow, left):** `POST /api/resimplify` — "level / language toggle"
  - **Secondary (thin grey arrow, right):** `POST /api/query` — "voice / text question"

---

### API SERVER TIER — main pipeline column (`/api/process`)

Steps flow top-to-bottom. Each is a rounded rectangle, white fill, dark border.

**Node 1: Extract**
```
1. Extract
Vision pass over document images
Emits typed JSON: paragraphs, critical_fields, action_items, pii_spans
prompt: extract.md · Zod validation · retry ×2 on schema failure
```

↓ arrow labelled "tokenised extraction"

**Safety badge (right of arrow, amber fill):**
```
🔒 PII Vault
Pass 1: 16 regex patterns (Latin + Devanagari cues)
Pass 2: LLM pii_spans merged
Tokens: [NAME_001], [AADHAAR_001], [DATE_001]…
Map scoped to request closure · never logged · never sent to client
```

---

**Parallel fork node** (horizontal split into two boxes):

**Node 2a: Simplify** (left of pair)
```
2a. Simplify
prompt: simplify.md
Emits {{cN}} placeholders — LLM never sees verbatim values
Level + language guidance appended at runtime
```

**Safety badge (below node 2a, amber fill):**
```
🔐 Critical-field lock
Substitution runs in code after LLM is done
{{c1}} → <span>Aspirin 75mg, once daily</span>
LLM cannot paraphrase a dose — structural, not prompted
```

**Node 2b: Injection Check** (right of pair)
```
2b. Injection Check
prompt: injection_check.md
Verdict: CLEAN | SUSPICIOUS
Flags adversarial directives aimed at the model
```

**Safety badge (below node 2b, amber fill):**
```
🛡 Adversarial defence
Separate guardrail call — independent of simplification
SUSPICIOUS → rust-accent banner shown in UI
```

---

↓ arrow from Node 2a labelled "post-substitution simplification"

**Node 3: Faithfulness Judge**
```
3. Faithfulness Judge
prompt: faithfulness.md
Audits simplification's critical fields against extraction's
Verdict: VERIFIED | VERIFIED_WITH_OMISSIONS | UNVERIFIED
Language-aware (Hindi paraphrases not false-flagged)
```

**Safety badge (right of node, amber fill):**
```
⚖️ Faithfulness check
System second-guesses itself
UNVERIFIED → retry simplifier with judge findings
Second pass re-judged · final verdict shown in safety badge
```

---

↓ arrow labelled "verified simplification"

**Node 4: Render & Reconstruct**
```
4. Render & Reconstruct
applyCriticalFieldSubstitution
PII tokens → real values (vault reconstruction)
ISL chip resolution (10,243 ISLRTC entries)
Action items panel · safety badges
```

↓ arrow labelled "response JSON"

**Node: Response → Browser** (thin bar, same fill as browser node)

---

### API SERVER TIER — secondary routes (side columns, collapsed, grey fill)

**Left column: `/api/resimplify`**
```
/api/resimplify
simplify(level, lang) → faithfulness → render
Client cache hit = instant swap (no LLM call)
```

**Right column: `/api/query`**
```
/api/query
Vision → one-shot answer
Refuses advice · answers in asker's language
prompt: query.md
```

Both connect to the Gemini node below via thin grey arrows.

---

### ISL PROXY COLUMN (right side, light green fill)

Vertical column alongside the API tier:

```
GET /api/isl-dictionary
Rewrites Drive URLs → /api/isl-video/<fileId>
10,243 entries

GET /api/isl-video/<fileId]
Pipes Drive bytes through origin
API key server-only · CORS solved

Play-all sequencer
lib/isl_sequencer.ts
Walks chips in document order
Floating player · sync text highlight
```

Arrow back to Browser: "inline sign video (no browser bundle key exposure)"

---

### LLM TIER (bottom)

**Node: Gemini 2.5 Flash**
- Shape: wide rounded rectangle
- Fill: light blue
- Label:
  ```
  Gemini 2.5 Flash
  lib/gemini_client.ts — sole SDK import point
  Vision · structured JSON · multilingual · 1M context · thinkingBudget = 0
  Provider abstracted: swap model in one file
  ```
- Arrows arriving from: Extract, Simplify, Injection Check, Faithfulness Judge, /api/query

---

## Visual style (Excalidraw)

| Element | Style |
|---|---|
| Tier dividers | Light grey dashed horizontal lines, tier label left-margin |
| Main pipeline nodes | White fill, `#1e1e1e` border, rounded corners, `stroke-width: 2` |
| Safety badges | `#fef3c7` (amber-50) fill, `#92400e` border, lock icon prefix, font-size one step smaller |
| Secondary route boxes | `#f3f4f6` (grey-100) fill, `#9ca3af` border |
| Gemini node | `#dbeafe` (blue-100) fill, `#1d4ed8` border |
| ISL proxy column | `#dcfce7` (green-100) fill, `#15803d` border |
| Primary arrows | Thick (`stroke-width: 3`), dark, filled arrowhead |
| Secondary arrows | Thin (`stroke-width: 1.5`), grey, open arrowhead |
| Font | Excalidraw "Helvetica" (clean, professional) |

---

## README change

Replace both ASCII art blocks (lines 42–85 and lines 89–124 in current README, including the surrounding ``` fences and the `### The five LLM calls` heading) with:

```markdown
![SugamPath end-to-end pipeline](docs/pipeline.svg)
```

Add a one-line caption below:
```markdown
*Full pipeline: browser → PII vault → LLM calls → faithfulness audit → rendered output. Safety guarantees are structural — each amber callout is a mechanism in the codebase, not a policy in a prompt.*
```

---

## Implementation steps

1. Generate Excalidraw JSON matching this spec → save to `docs/pipeline.excalidraw`
2. User imports into excalidraw.com, polishes, exports SVG → saves to `docs/pipeline.svg`
3. Update README to embed the SVG and remove ASCII blocks
4. Commit both files

---

## What this diagram communicates in an interview

Tracing top-to-bottom takes ~90 seconds and covers:
- User intent (upload, toggle, voice question)
- Safety entry point (PII vault before any LLM sees the text)
- Parallel LLM calls (simplify + injection check — shows concurrency)
- Self-correction loop (faithfulness judge → retry)
- Structural guarantees (the amber badges — these are the differentiator)
- Provider abstraction (one-file swap — scalability story)
- ISL proxy (why it exists — CORS + key security)
