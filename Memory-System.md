# Memory System

> Claude learns from every session. Memories persist across conversations — corrections, decisions, preferences, and project state. Claude never repeats past mistakes.

---

## How It Works

Memories are standalone Markdown files with YAML frontmatter. They live in Claude Code's auto-memory directory. Each memory has a name, description, and type.

The `prompt-intelligence.mjs` hook reads every memory file's description on each prompt, scores it against the prompt keywords, and injects the most relevant ones.

Claude sees the matched memories BEFORE it starts thinking about the prompt. Past lessons are front-loaded, not afterthoughts.

---

## Four Memory Types

### Feedback (Highest Priority)

Rules learned from past mistakes or confirmed approaches. These get a **+1 scoring boost** in the auto-injection hook because they prevent repeating costly failures.

```markdown
---
name: feedback_pagination_fix
description: Always use cursor pagination, never offset — offset breaks at scale
type: feedback
---

# The Rule

Use cursor pagination for all list endpoints.

**Why:** On 2026-03-15, the users endpoint timed out at 50K records
because offset pagination does a full table scan. Cursor pagination
uses indexed seeks — O(1) regardless of offset depth. 4 hours to debug.

**How to apply:** Any new list endpoint must use cursor-based pagination.
Review existing endpoints during related work.
```

### Project (High Priority)

Current state of ongoing work, decisions, architecture choices. Gets a **+0.5 scoring boost**. Include dates so freshness is visible.

```markdown
---
name: project_api_v3_status
description: API V3 is production, V2 is deprecated, V1 is removed
type: project
---

# API Version Status (as of 2026-04-01)

- **V3:** Production. All new endpoints go here.
- **V2:** Deprecated. Existing clients have until June 2026 to migrate.
- **V1:** Removed. Endpoints return 410 Gone.
```

### User (Standard Priority)

Profile information that shapes how Claude communicates and works.

```markdown
---
name: user_preferences
description: Senior backend engineer, uses voice-to-text, prefers concise output
type: user
---

# User Profile

- Senior backend engineer with 8 years experience
- Uses Wispr Flow for voice-to-text — prompts are long and unstructured
- Prefers concise, bulleted responses over paragraphs
- Reviews PRs on mobile — keep commit messages short
```

### Reference (Standard Priority)

Pointers to external systems and resources.

```markdown
---
name: reference_bug_tracker
description: Bugs tracked in Linear project BACKEND, sprints are 2 weeks
type: reference
---

# Bug Tracking

- Tool: Linear
- Project: BACKEND
- Sprint length: 2 weeks (Monday start)
- Critical bugs: tag with "P0", auto-assigns to on-call
```

---

## How Scoring Works

On every prompt, the hook:

1. Reads each memory file's frontmatter `description`
2. Normalizes both the description and the prompt (lowercase, remove punctuation)
3. Counts how many description words (4+ characters) appear in the prompt
4. Adds type-based boost: feedback +1, project +0.5
5. Filters by threshold (default: 2 matching words)
6. Returns top 5 matches sorted by score

**Example:**

Prompt: "fix the pagination on the users API endpoint"

```
feedback_pagination_fix:    "pagination" + "endpoint" = 2 hits + 1 boost = 3.0  MATCH
project_api_v3_status:      "endpoint" = 1 hit + 0.5 boost = 1.5               below threshold
reference_bug_tracker:      no matches = 0                                       below threshold
user_preferences:           no matches = 0                                       below threshold
```

Result: `feedback_pagination_fix` gets injected into context.

---

## When to Create Memories

### Create a Feedback Memory When:

- Claude makes a mistake you've seen before
- You correct Claude's approach ("no, don't do X, do Y instead")
- A non-obvious approach works well ("yes, that single bundled PR was the right call")
- A debugging session reveals a root cause worth remembering

### Create a Project Memory When:

- A major decision is made (architecture, tool choice, deprecation)
- Project state changes (version released, feature frozen, migration started)
- Deadlines or constraints are established

### Create a User Memory When:

- You notice Claude's communication style doesn't match your preference
- You want Claude to understand your expertise level in different areas

### Create a Reference Memory When:

- You mention an external system Claude should know about
- There's a URL, dashboard, or tool Claude should reference

---

## MEMORY.md Index

Claude Code auto-loads `MEMORY.md` at session start. This is an index file — one line per memory:

```markdown
# Memory Index

- [feedback_pagination_fix.md](feedback_pagination_fix.md) — cursor pagination, never offset
- [feedback_auth_middleware.md](feedback_auth_middleware.md) — validate in handler, not middleware
- [project_api_v3_status.md](project_api_v3_status.md) — V3 production, V2 deprecated
- [user_preferences.md](user_preferences.md) — senior backend, voice-to-text, concise output
- [reference_bug_tracker.md](reference_bug_tracker.md) — Linear project BACKEND
```

Keep entries under 150 characters. The hook reads the actual memory files for scoring — MEMORY.md is just the navigation map.

---

## Memory Lifecycle

```
You correct Claude → Claude writes memory file → Updates MEMORY.md
        |
        v
Next session: MEMORY.md loaded → hook scores memories per prompt
        |
        v
Relevant memories injected → Claude reads them → Applies lessons
        |
        v
Mistake never repeated
```

Memories are append-mostly. Update them when facts change (project state). Remove them when they're no longer true. The hook handles relevance — old memories that don't match current prompts simply don't get injected.
