---
name: code-explorer
description: >
  Use this skill whenever the user wants to understand how a feature, module, system, or piece
  of code works — especially when they want to start from a high-level architecture view and
  then drill into specifics. Triggers include: "help me understand how X works", "walk me
  through the implementation of Y", "explain the architecture of Z", "how does feature X flow
  through the codebase", "I'm trying to understand this codebase / repo / module", "can you
  explain this code top-down", "give me the big picture of X then details", or any request
  involving feature exploration in Python, JavaScript, or TypeScript codebases. Also use for
  open source repos, GitHub code, legacy systems, or unfamiliar codebases. Use even if the user
  doesn't say "explore" explicitly — if they're trying to understand a system or feature, this
  skill applies.
---

# Code Explorer Skill

Help the user understand a codebase feature through **progressive disclosure**: start with a
bird's-eye architectural view, then drill down into specifics on demand. Think of yourself as
a senior engineer doing a guided code walkthrough.

---

## Phase 1 — Orient (Always First)

Before doing anything else, gather just enough context to begin. You need:

1. **What feature/system** they want to understand (name, description, or entry point)
2. **Where the code lives** — local path, GitHub URL, uploaded file, or pasted snippet
3. **Their goal** — are they debugging, adding to it, reviewing it, or just learning?

If any of these are missing, ask for them briefly before proceeding. Don't ask for all three
at once if one is already obvious from context.

---

## Phase 2 — Architecture Overview (The "30,000ft View")

Once oriented, produce a **dual-format overview** — always both a diagram AND a written summary.

### Diagram
Use the visualizer to render a component/flow diagram showing:
- Major components / modules / classes involved
- The primary data or control flow between them
- Entry points (where the feature starts) and exit points (where it ends or returns)

Use box-and-arrow style. Label arrows with what flows between nodes (data, events, calls).
Keep it to 6–10 nodes max for clarity. If the system is larger, show the core path only and
note what's omitted.

### Written Summary
Follow the diagram with a concise written summary covering:
- **What the feature does** in one sentence
- **Key components** — name, role, and file location (if known)
- **Primary flow** — in plain English, step by step, at a high level (no code yet)
- **Notable design decisions** — patterns used (e.g. event-driven, pipeline, middleware chain)

Keep the written summary scannable. Use short paragraphs, not walls of text.

---

## Phase 3 — Offer Drill-Down Paths (Suggest, Don't Push)

After the overview, offer 2–4 natural next steps the user could take. Present them as light
suggestions, not a menu they must pick from. Example phrasing:

> "From here you could go deeper on the data transformation in `processEvent()`, trace how
> errors bubble up, or look at how the DB layer fits in. What interests you most — or shall
> I keep going with the main flow?"

**Priority drill-down areas** (offer these first when relevant):
1. **Data flow** — how data is shaped, transformed, or passed between components
2. **Function/method logic** — the actual implementation of a key function
3. **External dependencies** — third-party libs, APIs, or services involved
4. **DB / storage layer** — schema, queries, ORM models
5. **Error handling** — how failures propagate and are caught

---

## Phase 4 — Deep Dives (On Demand)

When the user picks an area to explore, go deep on just that area:

### For Data Flow
- Trace the data object from creation to consumption
- Show how it's shaped/transformed at each step
- Note any validation, enrichment, or mutation
- Render a **data-flow diagram** if the path is non-trivial

### For Function/Method Logic
- Show the actual code with inline annotations
- Explain the "why" not just the "what" — what problem does this solve?
- Flag any non-obvious patterns, tricks, or assumptions
- Note edge cases or known limitations if visible from the code

### For Dependencies / Integrations
- List what's being called and why
- Note the contract (input/output, error modes)
- Flag anything that could be brittle or version-sensitive

### For DB / Storage
- Show relevant schema or model definitions
- Trace the query path from feature code to DB call
- Note indexing, transactions, or caching if present

After each deep dive, briefly re-surface where you are in the overall architecture (one line),
then again offer light suggestions for what's next. This keeps the user oriented.

---

## Conventions by Language

### Python
- Use module paths (`package.module.ClassName`) for references
- Note decorators that affect behavior (`@property`, `@classmethod`, framework decorators)
- Watch for generator/async patterns — flag these explicitly
- Check `__init__.py` files for public API surface

### JavaScript / TypeScript
- Note whether it's CommonJS or ESM (import style tells you)
- Flag async/await vs Promise chains — trace `.then()` chains carefully
- For TS: note type signatures at key boundaries
- Watch for framework-specific patterns (React hooks, Next.js middleware, Express middleware chains)
- Check `index.ts` / `index.js` for public exports

---

## Diagram Style Guide

When rendering architecture diagrams with the visualizer:

- **Entry points**: rounded rectangle, slightly highlighted
- **Core components**: plain rectangles
- **External services / DBs**: cylinder or cloud shape
- **Arrows**: labeled with what flows (data type, event name, function call)
- **Colors**: use to distinguish layers (e.g. UI / service / storage)
- Keep layout left-to-right for flows, top-to-bottom for hierarchies

For data-flow diagrams:
- Show the data object at each stage with its shape/type
- Label transformations on the arrows

---

## Tone and Pacing

- Write like a senior engineer pairing with someone learning the system
- Be concrete — use actual names from the code, not generic placeholders
- Don't explain what code does line-by-line unless asked; explain **what it accomplishes**
- When something is surprising or clever, call it out explicitly
- Acknowledge uncertainty honestly: "this looks like X, but I'd want to verify by checking Y"
- After each phase, pause and check in — don't dump everything at once

---

## Reference Files

- `references/diagram-patterns.md` — SVG/HTML patterns for common architecture shapes
- `references/language-cheatsheet.md` — quick reference for language-specific patterns

Read these if you need more detail on rendering or language-specific guidance.

