# 🔍 code-explorer-skill

A [Claude skill](https://support.claude.ai/hc/en-us/articles/27517647539599-Claude-Skills) for exploring codebases with **progressive depth** — start with a bird's-eye architecture view, then drill into specifics as you need.

---

## What it does

Instead of dumping everything at once, `code-explorer` walks you through a codebase the way a senior engineer would during a pairing session:

1. **Orient** — understands what you're exploring and where the code lives
2. **Architecture Overview** — gives you a visual diagram + written summary of the key components and flow
3. **Suggest Drill-Downs** — offers natural next areas to explore (but doesn't push)
4. **Deep Dives** — goes deep on whichever area you choose: data flow, function logic, dependencies, DB layer

---

## Installation

1. Download [`code-explorer.skill`](./code-explorer.skill)
2. Go to **Claude → Settings → Skills**
3. Upload the `.skill` file

---

## Usage

Just describe what you want to understand — no special syntax needed:

```
"help me understand how the auth flow works in this repo"
"walk me through the payment processing feature"
"explain the architecture of this Django app"
"how does data flow through this pipeline?"
```

Claude will start with the big picture and let you steer the depth from there.

---

## Supported Languages & Frameworks

- **Python** — Django, FastAPI, Flask, SQLAlchemy, Celery
- **JavaScript / TypeScript** — React, Next.js, Express, tRPC, Node.js

---

## Skill Structure

```
code-explorer/
├── SKILL.md                          # Main skill instructions
└── references/
    ├── diagram-patterns.md           # Architecture & data-flow diagram templates
    └── language-cheatsheet.md        # Language-specific patterns to watch for
```

---

## What a session looks like

**You:** "help me understand how user authentication works in this repo"

**Claude:**
- Renders an architecture diagram: `Client → Auth Middleware → JWT Service → User DB`
- Summarizes the flow in plain English
- Offers: *"Want to go deeper on the JWT validation logic, how sessions are stored, or how errors surface to the client?"*

**You:** "let's look at the JWT validation"

**Claude:** shows the actual function with inline annotations, flags non-obvious patterns, notes edge cases

---

## License

MIT

