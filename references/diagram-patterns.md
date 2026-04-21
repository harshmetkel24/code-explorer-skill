# Diagram Patterns Reference

Use these as templates when rendering architecture and data-flow diagrams via the visualizer.

---

## Architecture Diagram (Left-to-Right Flow)

Good for: request/response flows, pipeline stages, middleware chains

```html
<!-- Component boxes with labeled arrows -->
<!-- Entry → Service → DB pattern -->
<svg viewBox="0 0 700 200" ...>
  <!-- Entry point: rounded rect, accent color -->
  <rect rx="12" ... fill="var(--accent-primary)" />
  <!-- Core component: plain rect -->
  <rect ... fill="var(--surface-2)" stroke="var(--border)" />
  <!-- DB: cylinder approximation -->
  <ellipse ... /> <rect ... /> <ellipse ... />
  <!-- Arrows: labeled -->
  <line ... /> <text>request data</text>
</svg>
```

Key rules:
- Left-to-right for sequential flows
- Top-to-bottom for hierarchies / call stacks
- Max 8–10 nodes before splitting into sub-diagrams
- Always label arrows with what's flowing

---

## Data Flow Diagram

Good for: tracing how a data object transforms through stages

```
Input → [Validate] → [Enrich] → [Transform] → [Persist] → Output
  raw       typed     augmented   normalized    stored
```

Render this as an SVG with the data shape shown at each stage.
Use a distinct color for the data object vs the process boxes.

---

## Component Hierarchy Diagram

Good for: showing module/class structure, inheritance, composition

```
         Root
        /    \
    ModuleA   ModuleB
    /    \        \
 ClassX  ClassY  ClassZ
```

Use top-to-bottom layout. Show composition with solid arrows, 
inheritance with hollow-headed arrows.

---

## Common Shapes

| Element          | Shape                    | Notes                        |
|------------------|--------------------------|------------------------------|
| Service/Module   | Rectangle                | Plain box                    |
| Entry point      | Rounded rect (rx=12)     | Slightly highlighted fill    |
| External API     | Rectangle + dashed border| Signals external boundary    |
| Database         | Cylinder (ellipse+rect)  | Classic DB shape             |
| Queue/Stream     | Parallelogram            | Signals async handoff        |
| User/Client      | Person icon or oval      | Origin of requests           |
| Decision/Branch  | Diamond                  | For conditional flows        |

---

## Color Usage (CSS Variables)

```css
--accent-primary    /* entry points, highlights */
--surface-2         /* component backgrounds */
--border            /* box outlines */
--text-1            /* labels */
--text-2            /* secondary labels, annotations */
```

Layer colors (use to distinguish system layers):
- UI layer: lightest tint
- Service/Logic layer: mid tint  
- Storage/External layer: darkest tint or distinct hue

