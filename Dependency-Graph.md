# Skill Dependency Graph

> When a primary skill matches, its dependencies are automatically suggested. Define the relationships once, the hook expands them on every prompt.

---

## What It Does

Skills rarely work in isolation. An API design task usually involves auth. A database migration usually serves an API. A React component usually needs state management.

The dependency graph codifies these relationships:

```javascript
const SKILL_DEPENDENCIES = {
  'api-design': ['auth-security'],
  'database-patterns': ['api-design'],
  'react-architecture': ['state-management'],
  'deployment-ops': ['monitoring'],
}
```

When `/api-design` matches a prompt, the hook automatically adds: "Co-dependencies: `/auth-security`"

Claude sees both the primary match AND its dependencies, so it can load the full context needed.

---

## How Expansion Works

1. Hook scores all skills against the prompt
2. Top 3 skills pass the threshold — these are the **primary matches**
3. For each primary match, the hook looks up its dependencies
4. Dependencies are added to the output as "Co-dependencies"
5. Dependencies do NOT count against the `MAX_SKILLS_INJECTED` limit

**Example output:**

```
Skills matched (MUST invoke via Skill tool during execution):
  - /api-design (score: 12, matched: "API endpoint", "route handler")
  - /database-patterns (score: 8, matched: "migration", "schema")
  Co-dependencies (consider loading): /auth-security
```

---

## Designing Your Graph

### Rules of Thumb

- **Keep it shallow** — 1 level of dependencies, not chains (A→B, not A→B→C)
- **Keep it directional** — "api-design needs auth" doesn't mean "auth needs api-design"
- **Keep it minimal** — only add dependencies that are needed 80%+ of the time
- **Don't create cycles** — A→B and B→A means both always load together (just merge them)

### Common Patterns

**Backend stack:**
```javascript
'api-design': ['auth-security'],
'database-patterns': ['api-design'],
'auth-security': ['database-patterns'],
```

**Frontend stack:**
```javascript
'react-architecture': ['state-management'],
'state-management': ['data-fetching'],
'ui-components': ['react-architecture'],
```

**Full-stack:**
```javascript
'api-design': ['auth-security', 'database-patterns'],
'frontend-pages': ['react-architecture', 'data-fetching'],
```

---

## When NOT to Add Dependencies

- If the relationship is occasional (< 50% of the time), don't add it
- If both skills are always needed together, consider merging them into one
- If the dependency chain is 3+ levels deep, the graph is too complex
