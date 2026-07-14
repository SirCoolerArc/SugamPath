# Pipeline Diagram Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the two ASCII-art pipeline diagrams in README.md with a single unified SVG diagram that covers the full system end-to-end and explicitly calls out the four safety guarantees.

**Architecture:** Generate an Excalidraw JSON file (`docs/pipeline.excalidraw`) matching the approved design spec, then export it to SVG (`docs/pipeline.svg`) via excalidraw.com, then update README.md to embed the SVG and remove the ASCII blocks.

**Tech Stack:** Excalidraw JSON format (v2), SVG embed in Markdown, no code dependencies.

---

## File map

| File | Action | Purpose |
|---|---|---|
| `docs/pipeline.excalidraw` | Create | Excalidraw JSON — importable at excalidraw.com for polish + export |
| `docs/pipeline.svg` | Create (manual step) | Exported SVG from Excalidraw — embedded in README |
| `README.md` | Modify lines 40–125 | Replace ASCII blocks + heading with SVG embed |

---

### Task 1: Generate the Excalidraw JSON

**Files:**
- Create: `docs/pipeline.excalidraw`

The JSON must be valid Excalidraw v2 format. It encodes every node, arrow, and safety badge described in the design spec. Coordinates are in Excalidraw canvas units (pixels at 1× zoom). The canvas is 1400 px wide × 2600 px tall — tall enough for the full pipeline with breathing room.

**Colour palette:**
- Main pipeline nodes: fill `#ffffff`, stroke `#1e1e1e`
- Safety badges: fill `#fef3c7`, stroke `#92400e`
- Secondary route boxes: fill `#f3f4f6`, stroke `#9ca3af`
- Gemini node: fill `#dbeafe`, stroke `#1d4ed8`
- ISL proxy column: fill `#dcfce7`, stroke `#15803d`
- Tier dividers: stroke `#d1d5db`, strokeStyle `dashed`
- Primary arrows: strokeWidth `3`, stroke `#1e1e1e`
- Secondary arrows: strokeWidth `1.5`, stroke `#9ca3af`

**Font:** `fontFamily: 2` (Helvetica in Excalidraw)

- [ ] **Step 1: Write the Excalidraw JSON to `docs/pipeline.excalidraw`**

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [

    // ── TIER DIVIDER LABELS (left margin) ────────────────────────────
    {
      "id": "label-browser-tier", "type": "text",
      "x": 10, "y": 30, "width": 120, "height": 20,
      "text": "BROWSER TIER", "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "fillStyle": "solid", "strokeColor": "#6b7280",
      "backgroundColor": "transparent", "opacity": 100,
      "angle": 0, "seed": 1
    },
    {
      "id": "label-api-tier", "type": "text",
      "x": 10, "y": 230, "width": 120, "height": 20,
      "text": "API SERVER TIER", "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "fillStyle": "solid", "strokeColor": "#6b7280",
      "backgroundColor": "transparent", "opacity": 100,
      "angle": 0, "seed": 2
    },
    {
      "id": "label-llm-tier", "type": "text",
      "x": 10, "y": 2380, "width": 120, "height": 20,
      "text": "LLM TIER", "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "fillStyle": "solid", "strokeColor": "#6b7280",
      "backgroundColor": "transparent", "opacity": 100,
      "angle": 0, "seed": 3
    },

    // ── TIER DIVIDER LINES ────────────────────────────────────────────
    {
      "id": "divider-1", "type": "line",
      "x": 0, "y": 220, "width": 1400, "height": 0,
      "points": [[0,0],[1400,0]],
      "strokeColor": "#d1d5db", "strokeStyle": "dashed",
      "strokeWidth": 1, "fillStyle": "solid",
      "backgroundColor": "transparent", "opacity": 100,
      "angle": 0, "seed": 4
    },
    {
      "id": "divider-2", "type": "line",
      "x": 0, "y": 2370, "width": 1400, "height": 0,
      "points": [[0,0],[1400,0]],
      "strokeColor": "#d1d5db", "strokeStyle": "dashed",
      "strokeWidth": 1, "fillStyle": "solid",
      "backgroundColor": "transparent", "opacity": 100,
      "angle": 0, "seed": 5
    },

    // ── BROWSER NODE ─────────────────────────────────────────────────
    {
      "id": "browser", "type": "rectangle",
      "x": 200, "y": 40, "width": 700, "height": 120,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 10
    },
    {
      "id": "browser-label", "type": "text",
      "x": 220, "y": 55, "width": 660, "height": 90,
      "text": "Browser\nNext.js client · idle → processing → result → error\nPer-(level, language) cache · Web Speech API (voice query)",
      "fontSize": 14, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 11
    },

    // ── ARROWS FROM BROWSER ───────────────────────────────────────────
    // Primary: POST /api/process
    {
      "id": "arrow-process", "type": "arrow",
      "x": 550, "y": 160, "width": 0, "height": 80,
      "points": [[0,0],[0,80]],
      "strokeColor": "#1e1e1e", "strokeWidth": 3,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 20
    },
    {
      "id": "label-arrow-process", "type": "text",
      "x": 565, "y": 185, "width": 200, "height": 35,
      "text": "POST /api/process\n(document upload, multipart)",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 21
    },
    // Secondary: POST /api/resimplify
    {
      "id": "arrow-resimplify", "type": "arrow",
      "x": 300, "y": 160, "width": -80, "height": 260,
      "points": [[0,0],[-40,0],[-40,260],[-80,260]],
      "strokeColor": "#9ca3af", "strokeWidth": 1.5,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 22
    },
    {
      "id": "label-resimplify", "type": "text",
      "x": 130, "y": 270, "width": 130, "height": 35,
      "text": "POST /api/resimplify\nlevel / language toggle",
      "fontSize": 10, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#6b7280", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 23
    },
    // Secondary: POST /api/query
    {
      "id": "arrow-query", "type": "arrow",
      "x": 800, "y": 160, "width": 80, "height": 260,
      "points": [[0,0],[40,0],[40,260],[80,260]],
      "strokeColor": "#9ca3af", "strokeWidth": 1.5,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 24
    },
    {
      "id": "label-query", "type": "text",
      "x": 840, "y": 270, "width": 130, "height": 35,
      "text": "POST /api/query\nvoice / text question",
      "fontSize": 10, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#6b7280", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 25
    },

    // ── SECONDARY ROUTE BOXES ─────────────────────────────────────────
    // /api/resimplify
    {
      "id": "box-resimplify", "type": "rectangle",
      "x": 20, "y": 420, "width": 200, "height": 110,
      "strokeColor": "#9ca3af", "backgroundColor": "#f3f4f6",
      "fillStyle": "solid", "strokeWidth": 1.5,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 30
    },
    {
      "id": "label-box-resimplify", "type": "text",
      "x": 30, "y": 430, "width": 180, "height": 90,
      "text": "/api/resimplify\nsimplify(level, lang)\n→ faithfulness → render\nCache hit = instant swap",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 31
    },
    // /api/query
    {
      "id": "box-query", "type": "rectangle",
      "x": 880, "y": 420, "width": 200, "height": 110,
      "strokeColor": "#9ca3af", "backgroundColor": "#f3f4f6",
      "fillStyle": "solid", "strokeWidth": 1.5,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 32
    },
    {
      "id": "label-box-query", "type": "text",
      "x": 890, "y": 430, "width": 180, "height": 90,
      "text": "/api/query\nVision → one-shot answer\nRefuses advice\nAnswers in asker's language",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 33
    },

    // ── STEP 1: EXTRACT ───────────────────────────────────────────────
    {
      "id": "extract", "type": "rectangle",
      "x": 300, "y": 240, "width": 500, "height": 120,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 40
    },
    {
      "id": "extract-label", "type": "text",
      "x": 315, "y": 252, "width": 470, "height": 96,
      "text": "1. Extract\nVision pass over document images\nEmits typed JSON: paragraphs, critical_fields, action_items, pii_spans\nprompt: extract.md · Zod validation · retry ×2 on schema failure",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 41
    },

    // Arrow extract → PII vault annotation zone
    {
      "id": "arrow-post-extract", "type": "arrow",
      "x": 550, "y": 360, "width": 0, "height": 70,
      "points": [[0,0],[0,70]],
      "strokeColor": "#1e1e1e", "strokeWidth": 3,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 42
    },
    {
      "id": "label-post-extract", "type": "text",
      "x": 565, "y": 385, "width": 180, "height": 20,
      "text": "tokenised extraction",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 43
    },

    // ── SAFETY BADGE 1: PII VAULT ─────────────────────────────────────
    {
      "id": "badge-pii", "type": "rectangle",
      "x": 820, "y": 255, "width": 260, "height": 175,
      "strokeColor": "#92400e", "backgroundColor": "#fef3c7",
      "fillStyle": "solid", "strokeWidth": 1.5,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 50
    },
    {
      "id": "badge-pii-label", "type": "text",
      "x": 830, "y": 263, "width": 240, "height": 159,
      "text": "🔒 PII Vault\nPass 1: 16 regex patterns\n(Latin + Devanagari label cues)\nPass 2: LLM pii_spans merged\nTokens: [NAME_001], [AADHAAR_001]…\nMap scoped to request closure\nNever logged · never sent to client",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#92400e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 51
    },
    // Connector from extract node to PII badge
    {
      "id": "conn-pii", "type": "arrow",
      "x": 800, "y": 300, "width": 20, "height": 0,
      "points": [[0,0],[20,0]],
      "strokeColor": "#92400e", "strokeWidth": 1.5,
      "strokeStyle": "dashed",
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": null,
      "opacity": 100, "angle": 0, "seed": 52
    },

    // ── PARALLEL FORK: SIMPLIFY + INJECTION CHECK ─────────────────────
    // Simplify box
    {
      "id": "simplify", "type": "rectangle",
      "x": 300, "y": 430, "width": 310, "height": 120,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 60
    },
    {
      "id": "simplify-label", "type": "text",
      "x": 312, "y": 440, "width": 286, "height": 98,
      "text": "2a. Simplify\nprompt: simplify.md\nEmits {{cN}} placeholders\nLLM never sees verbatim values\nLevel + language appended at runtime",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 61
    },
    // Injection check box
    {
      "id": "injection", "type": "rectangle",
      "x": 640, "y": 430, "width": 260, "height": 120,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 62
    },
    {
      "id": "injection-label", "type": "text",
      "x": 652, "y": 440, "width": 236, "height": 98,
      "text": "2b. Injection Check\nprompt: injection_check.md\nVerdict: CLEAN | SUSPICIOUS\nFlags adversarial directives\naimed at the model",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 63
    },
    // Fork line from main arrow into two boxes
    {
      "id": "fork-line", "type": "line",
      "x": 455, "y": 430, "width": 270, "height": 0,
      "points": [[0,0],[270,0]],
      "strokeColor": "#1e1e1e", "strokeWidth": 2,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "opacity": 100, "angle": 0, "seed": 64
    },

    // ── SAFETY BADGE 2: CRITICAL-FIELD LOCK ───────────────────────────
    {
      "id": "badge-lock", "type": "rectangle",
      "x": 300, "y": 562, "width": 310, "height": 110,
      "strokeColor": "#92400e", "backgroundColor": "#fef3c7",
      "fillStyle": "solid", "strokeWidth": 1.5,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 70
    },
    {
      "id": "badge-lock-label", "type": "text",
      "x": 310, "y": 570, "width": 290, "height": 94,
      "text": "🔐 Critical-field lock\nSubstitution runs in code after LLM\n{{c1}} → <span>Aspirin 75mg, once daily</span>\nLLM cannot paraphrase a dose\nStructural — not prompted",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#92400e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 71
    },

    // ── SAFETY BADGE 3: ADVERSARIAL DEFENCE ──────────────────────────
    {
      "id": "badge-injection", "type": "rectangle",
      "x": 640, "y": 562, "width": 260, "height": 110,
      "strokeColor": "#92400e", "backgroundColor": "#fef3c7",
      "fillStyle": "solid", "strokeWidth": 1.5,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 72
    },
    {
      "id": "badge-injection-label", "type": "text",
      "x": 650, "y": 570, "width": 240, "height": 94,
      "text": "🛡 Adversarial defence\nSeparate guardrail call\nIndependent of simplification\nSUSPICIOUS → rust-accent\nbanner shown in UI",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#92400e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 73
    },

    // ── ARROW: SIMPLIFY → FAITHFULNESS ───────────────────────────────
    {
      "id": "arrow-to-faith", "type": "arrow",
      "x": 455, "y": 672, "width": 0, "height": 70,
      "points": [[0,0],[0,70]],
      "strokeColor": "#1e1e1e", "strokeWidth": 3,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 80
    },
    {
      "id": "label-to-faith", "type": "text",
      "x": 468, "y": 693, "width": 220, "height": 20,
      "text": "post-substitution simplification",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 81
    },

    // ── STEP 3: FAITHFULNESS JUDGE ────────────────────────────────────
    {
      "id": "faithfulness", "type": "rectangle",
      "x": 300, "y": 742, "width": 500, "height": 130,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 90
    },
    {
      "id": "faithfulness-label", "type": "text",
      "x": 315, "y": 752, "width": 470, "height": 110,
      "text": "3. Faithfulness Judge\nprompt: faithfulness.md\nAudits simplification's critical fields against extraction's\nVerdict: VERIFIED | VERIFIED_WITH_OMISSIONS | UNVERIFIED\nLanguage-aware (Hindi paraphrases not false-flagged)",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 91
    },

    // ── SAFETY BADGE 4: FAITHFULNESS CHECK ───────────────────────────
    {
      "id": "badge-faith", "type": "rectangle",
      "x": 820, "y": 742, "width": 260, "height": 170,
      "strokeColor": "#92400e", "backgroundColor": "#fef3c7",
      "fillStyle": "solid", "strokeWidth": 1.5,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 100
    },
    {
      "id": "badge-faith-label", "type": "text",
      "x": 830, "y": 750, "width": 240, "height": 154,
      "text": "⚖️ Faithfulness check\nSystem second-guesses itself\nUNVERIFIED → retry simplifier\nwith judge findings as guidance\nSecond pass re-judged\nFinal verdict shown in safety badge",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#92400e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 101
    },
    {
      "id": "conn-faith", "type": "arrow",
      "x": 800, "y": 807, "width": 20, "height": 0,
      "points": [[0,0],[20,0]],
      "strokeColor": "#92400e", "strokeWidth": 1.5,
      "strokeStyle": "dashed",
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": null,
      "opacity": 100, "angle": 0, "seed": 102
    },

    // ── ARROW: FAITHFULNESS → RENDER ──────────────────────────────────
    {
      "id": "arrow-to-render", "type": "arrow",
      "x": 550, "y": 872, "width": 0, "height": 70,
      "points": [[0,0],[0,70]],
      "strokeColor": "#1e1e1e", "strokeWidth": 3,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 110
    },
    {
      "id": "label-to-render", "type": "text",
      "x": 565, "y": 893, "width": 180, "height": 20,
      "text": "verified simplification",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 111
    },

    // ── STEP 4: RENDER & RECONSTRUCT ──────────────────────────────────
    {
      "id": "render", "type": "rectangle",
      "x": 300, "y": 942, "width": 500, "height": 120,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 120
    },
    {
      "id": "render-label", "type": "text",
      "x": 315, "y": 952, "width": 470, "height": 100,
      "text": "4. Render & Reconstruct\napplyCriticalFieldSubstitution · PII tokens → real values\nISL chip resolution (10,243 ISLRTC entries)\nAction items panel · safety badges",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 121
    },

    // ── ARROW: RENDER → RESPONSE ──────────────────────────────────────
    {
      "id": "arrow-to-response", "type": "arrow",
      "x": 550, "y": 1062, "width": 0, "height": 60,
      "points": [[0,0],[0,60]],
      "strokeColor": "#1e1e1e", "strokeWidth": 3,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 130
    },
    {
      "id": "label-to-response", "type": "text",
      "x": 565, "y": 1078, "width": 120, "height": 20,
      "text": "response JSON",
      "fontSize": 11, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#374151", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 131
    },

    // ── RESPONSE → BROWSER BAR ────────────────────────────────────────
    {
      "id": "response-bar", "type": "rectangle",
      "x": 300, "y": 1122, "width": 500, "height": 50,
      "strokeColor": "#1e1e1e", "backgroundColor": "#ffffff",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 140
    },
    {
      "id": "response-bar-label", "type": "text",
      "x": 315, "y": 1132, "width": 470, "height": 30,
      "text": "Response → Browser (simplified text · ISL chips · action items · safety badges)",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1e1e1e", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 141
    },

    // ── ISL PROXY COLUMN (right side) ────────────────────────────────
    {
      "id": "isl-col", "type": "rectangle",
      "x": 1060, "y": 240, "width": 280, "height": 540,
      "strokeColor": "#15803d", "backgroundColor": "#dcfce7",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 150
    },
    {
      "id": "isl-col-label", "type": "text",
      "x": 1072, "y": 252, "width": 256, "height": 516,
      "text": "ISL Proxy\n\nGET /api/isl-dictionary\nRewrites Drive URLs\n→ /api/isl-video/<fileId>\n10,243 entries\n\nGET /api/isl-video/<fileId>\nPipes Drive bytes through origin\nAPI key server-only\nCORS solved\n\nPlay-all sequencer\nlib/isl_sequencer.ts\nWalks chips in document order\nFloating player\nSync text highlight",
      "fontSize": 12, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "top",
      "strokeColor": "#15803d", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 151
    },
    // Arrow: ISL col → Browser
    {
      "id": "arrow-isl-browser", "type": "arrow",
      "x": 1200, "y": 240, "width": 0, "height": -100,
      "points": [[0,0],[0,-100]],
      "strokeColor": "#15803d", "strokeWidth": 2,
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 100, "angle": 0, "seed": 152
    },
    {
      "id": "label-isl-browser", "type": "text",
      "x": 1210, "y": 175, "width": 170, "height": 35,
      "text": "inline sign video\n(no bundle key exposure)",
      "fontSize": 10, "fontFamily": 2,
      "textAlign": "left", "verticalAlign": "middle",
      "strokeColor": "#15803d", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 153
    },

    // ── GEMINI NODE ───────────────────────────────────────────────────
    {
      "id": "gemini", "type": "rectangle",
      "x": 200, "y": 2390, "width": 700, "height": 130,
      "strokeColor": "#1d4ed8", "backgroundColor": "#dbeafe",
      "fillStyle": "solid", "strokeWidth": 2,
      "roughness": 0, "opacity": 100, "angle": 0,
      "roundness": {"type": 3}, "seed": 160
    },
    {
      "id": "gemini-label", "type": "text",
      "x": 215, "y": 2402, "width": 670, "height": 106,
      "text": "Gemini 2.5 Flash\nlib/gemini_client.ts — sole SDK import point\nVision · structured JSON · multilingual · 1M context · thinkingBudget = 0\nProvider abstracted: swap model in one file",
      "fontSize": 13, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#1d4ed8", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 100, "angle": 0, "seed": 161
    },

    // Arrows into Gemini from pipeline steps (long arrows going to LLM tier)
    {
      "id": "arrow-extract-gemini", "type": "arrow",
      "x": 430, "y": 360, "width": -30, "height": 2030,
      "points": [[0,0],[-30,0],[-30,2030],[0,2030]],
      "strokeColor": "#6b7280", "strokeWidth": 1.5,
      "strokeStyle": "dashed",
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 60, "angle": 0, "seed": 170
    },
    {
      "id": "label-extract-gemini", "type": "text",
      "x": 355, "y": 1400, "width": 60, "height": 60,
      "text": "Extract\nSimplify\nInject\nFaith",
      "fontSize": 10, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#6b7280", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 80, "angle": 0, "seed": 171
    },
    {
      "id": "arrow-query-gemini", "type": "arrow",
      "x": 970, "y": 530, "width": 30, "height": 1860,
      "points": [[0,0],[30,0],[30,1860],[0,1860]],
      "strokeColor": "#9ca3af", "strokeWidth": 1.5,
      "strokeStyle": "dashed",
      "fillStyle": "solid", "backgroundColor": "transparent",
      "startArrowhead": null, "endArrowhead": "arrow",
      "opacity": 60, "angle": 0, "seed": 172
    },
    {
      "id": "label-query-gemini", "type": "text",
      "x": 990, "y": 1400, "width": 50, "height": 20,
      "text": "Query",
      "fontSize": 10, "fontFamily": 2,
      "textAlign": "center", "verticalAlign": "middle",
      "strokeColor": "#9ca3af", "backgroundColor": "transparent",
      "fillStyle": "solid", "opacity": 80, "angle": 0, "seed": 173
    }

  ],
  "appState": {
    "viewBackgroundColor": "#f9fafb",
    "currentItemFontFamily": 2
  }
}
```

- [ ] **Step 2: Verify the file is valid JSON**

```bash
npx --yes node -e "JSON.parse(require('fs').readFileSync('docs/pipeline.excalidraw','utf8')); console.log('valid JSON')"
```

Expected output: `valid JSON`

- [ ] **Step 3: Commit the Excalidraw source**

```bash
git add docs/pipeline.excalidraw
git commit -m "docs: add Excalidraw source for end-to-end pipeline diagram"
```

---

### Task 2: Export SVG from Excalidraw (manual step)

**Files:**
- Create: `docs/pipeline.svg` (manual — you export this from excalidraw.com)

This task is manual. The Excalidraw JSON was generated in Task 1; you import it, optionally polish it, then export.

- [ ] **Step 1: Open excalidraw.com in your browser**

- [ ] **Step 2: Import the JSON**

Click the hamburger menu (☰) → **Open** → select `docs/pipeline.excalidraw` from this repo.

- [ ] **Step 3: Review and polish (optional)**

Check spacing, font sizes, and that all safety badges are readable. Adjust node positions or label text as needed. Save to your Excalidraw account if you want to keep the editable version.

- [ ] **Step 4: Export as SVG**

Hamburger menu (☰) → **Export image** → select **SVG** → uncheck "Background" if you want transparent bg, or leave it on for the light grey (`#f9fafb`) background → click **Export to SVG**.

- [ ] **Step 5: Save the exported file**

Move/rename the downloaded file to `docs/pipeline.svg` in the project root.

- [ ] **Step 6: Commit the SVG**

```bash
git add docs/pipeline.svg
git commit -m "docs: add exported pipeline SVG from Excalidraw"
```

---

### Task 3: Update README to embed SVG and remove ASCII blocks

**Files:**
- Modify: `README.md` lines 40–125

- [ ] **Step 1: Replace the architecture section**

In `README.md`, find the section starting at line 40:

```markdown
## How it's built — architecture at a glance

```
┌────────...
```

### The five LLM calls (per document, in order)

```
       ┌──────...
```
```

Replace that entire block (from `## How it's built` heading down to and including the closing ` ``` ` of the second ASCII block at line 124) with:

```markdown
## How it's built — architecture at a glance

![SugamPath end-to-end pipeline](docs/pipeline.svg)

*Full pipeline: browser → PII vault → LLM calls → faithfulness audit → rendered output. Safety guarantees are structural — each amber callout is a mechanism in the codebase, not a policy in a prompt.*
```

- [ ] **Step 2: Verify the README renders correctly**

Open `README.md` in VS Code's Markdown Preview (Ctrl+Shift+V) or on GitHub. Confirm:
- The SVG image renders (not a broken image link)
- The caption appears below it
- No stray ASCII art remains in the section

- [ ] **Step 3: Commit the README change**

```bash
git add README.md
git commit -m "docs: replace ASCII pipeline diagrams with unified SVG embed"
```

---

## Self-review notes

- **Spec coverage:** All three deliverables (`pipeline.excalidraw`, `pipeline.svg`, README update) have tasks. All four safety badges (PII vault, critical-field lock, adversarial defence, faithfulness check) are present in the JSON. Secondary routes (`/api/resimplify`, `/api/query`) are represented as collapsed side boxes. ISL proxy column is present. Gemini tier is present. ✓
- **Placeholders:** None. Task 2 (manual export) is intentionally manual — that is not a placeholder, it is the hybrid workflow the user chose.
- **Type consistency:** No shared types across tasks — each task is self-contained. ✓
