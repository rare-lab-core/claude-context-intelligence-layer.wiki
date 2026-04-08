# Skill YAML Frontmatter

> The YAML frontmatter in every SKILL.md is what makes auto-injection work. This page explains every field and how the scoring engine reads them.

---

## Full Example

```yaml
---
name: api-design
description: REST API design patterns, endpoint conventions, error response formatting, versioning strategies, rate limiting architecture, pagination patterns, and OpenAPI documentation. Covers Express, Fastify, Next.js Route Handlers, and Hono.
metadata:
  priority: 80
  sessionStart: false
  docs: []
  pathPatterns:
    - '**/api/**'
    - '**/routes/**'
    - '**/route.ts'
  bashPatterns:
    - 'api'
    - 'endpoint'
    - 'route'
  importPatterns:
    - 'NextRequest'
    - 'NextResponse'
    - 'express'
  promptSignals:
    phrases:
      - 'API endpoint'
      - 'route handler'
      - 'REST API'
      - 'error response'
      - 'rate limiting'
      - 'pagination'
      - 'API versioning'
      - '500 error'
      - 'CORS'
      - 'request validation'
    allOf: []
    anyOf: []
    noneOf: []
    minScore: 4
---
```

---

## Field Reference

### Top-Level Fields

| Field | Required | Description |
|:---|:---:|:---|
| `name` | Yes | Skill identifier. Used in hook output and Skill tool invocation. |
| `description` | Yes | Detailed description. **This is scored against prompts** — be comprehensive. Include domain terms, framework names, and common phrases users would say. |

### metadata Fields

| Field | Default | Description |
|:---|:---:|:---|
| `priority` | 50 | Tiebreaker when multiple skills score equally. Higher = preferred. Range: 1-100. |
| `sessionStart` | false | If true, skill is injected at session start (not used by the intelligence layer hooks). |
| `docs` | [] | URLs to external documentation (for reference, not scored). |

### metadata.pathPatterns

Glob patterns that match file paths. Used by the `file-dispatch.mjs` hook and Claude Code's built-in matching.

```yaml
pathPatterns:
  - '**/api/**'           # Any file in an api/ directory
  - '**/routes/**'        # Any file in a routes/ directory
  - '**/route.ts'         # Next.js route files specifically
```

### metadata.bashPatterns

Keywords that match when the user runs bash commands (used by Claude Code's built-in matching).

```yaml
bashPatterns:
  - 'api'
  - 'endpoint'
```

### metadata.importPatterns

Import statements that trigger the skill (used by Claude Code's built-in matching).

```yaml
importPatterns:
  - 'NextRequest'
  - 'express'
```

### metadata.promptSignals

**This is the key section for auto-injection.** The `prompt-intelligence.mjs` hook reads these phrases and scores them against the user's prompt.

| Field | Description |
|:---|:---|
| `phrases` | Array of keyword phrases. Each is scored against the prompt. |
| `minScore` | Minimum total score to trigger recommendation. Default: 4. |
| `allOf` | All of these must match (AND logic). Optional. |
| `anyOf` | At least one must match (OR logic). Optional. |
| `noneOf` | None of these should match (NOT logic). Optional. |

---

## Writing Effective Phrases

### Good Phrases (Specific, Natural Language)

```yaml
phrases:
  - 'API endpoint'           # Exact phrase users say
  - 'route handler'          # Technical term
  - 'REST convention'        # Domain concept
  - '500 error'              # Problem description
  - 'request validation'     # Specific task
  - 'CORS configuration'     # Common issue
```

### Bad Phrases (Too Generic)

```yaml
phrases:
  - 'fix'           # Too generic — matches everything
  - 'build'         # Too generic
  - 'code'          # Too generic
  - 'the'           # Stop word
```

### Phrase Length Matters

The scoring formula gives more points to longer, more specific phrases:

```
Score = ceil(phrase.length / 4), minimum 2

"API" (3 chars)              = 2 points
"API endpoint" (12 chars)    = 3 points
"REST API versioning" (19)   = 5 points
```

Longer phrases are more specific AND worth more points. Use them.

---

## Writing the Description

The `description` field is also scored against prompts (as a bonus). Write it comprehensively:

**Good:** "REST API design patterns, endpoint conventions, error response formatting, versioning strategies, rate limiting architecture, pagination patterns, and OpenAPI documentation."

**Bad:** "API stuff"

The hook counts how many description words (4+ characters) appear in the prompt. If 3+ match, it adds up to 4 bonus points. More descriptive = better matching.

---

## Choosing minScore

| minScore | Sensitivity | Use When |
|:---:|:---|:---|
| 2-3 | Very sensitive — matches on 1-2 generic words | Skill is broadly applicable |
| 4 (default) | Balanced — needs 1 specific phrase or 2-3 partial matches | Most skills |
| 6-8 | Conservative — needs a very specific phrase match | Skill is narrow and shouldn't trigger often |
| 10+ | Very conservative — needs multiple specific matches | Skill should only trigger on very clear prompts |

Start with 4. Adjust after testing — if a skill triggers too often, increase. If it never triggers, decrease or add more phrases.
