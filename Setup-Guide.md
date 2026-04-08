# Setup Guide

> From zero to working system in 5 minutes. No npm. No build step. Just copy files and edit JSON.

---

## Prerequisites

- **Claude Code** installed (CLI, VS Code extension, or Desktop app)
- **Node.js 20+** (for running the hook scripts)
- A project with a `CLAUDE.md` file

---

## Step 1: Copy the Hook Scripts

```bash
# Create the hooks directory
mkdir -p ~/.claude/hooks/intelligence

# Copy from this repo (or download manually)
cp hooks/prompt-intelligence.mjs ~/.claude/hooks/intelligence/
cp hooks/file-dispatch.mjs ~/.claude/hooks/intelligence/
```

---

## Step 2: Register Hooks in settings.json

Open `~/.claude/settings.json` and add the hooks section. If the file already has a `hooks` key, merge these entries:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "node \"$HOME/.claude/hooks/intelligence/prompt-intelligence.mjs\"",
            "timeout": 8,
            "statusMessage": "Analyzing prompt for skills and memories..."
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Read|Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "node \"$HOME/.claude/hooks/intelligence/file-dispatch.mjs\"",
            "timeout": 5,
            "statusMessage": "Checking file-skill mappings..."
          }
        ]
      }
    ]
  }
}
```

---

## Step 3: Create Your First Skill

```bash
mkdir -p .claude/skills/api-design/references
```

Create `.claude/skills/api-design/SKILL.md`:

```yaml
---
name: api-design
description: REST API design patterns, endpoint conventions, error handling
metadata:
  priority: 80
  pathPatterns:
    - '**/api/**'
  promptSignals:
    phrases:
      - 'API endpoint'
      - 'route handler'
      - 'REST API'
      - '500 error'
    minScore: 4
---

# API Design

## When to Use
- Building new API endpoints
- Fixing API error handling
- Designing API versioning

## Non-Negotiables
1. Every endpoint returns { success, data, error } envelope
2. All errors include machine-readable codes
3. List endpoints use cursor pagination

## References
| File | When to Read |
|------|-------------|
| references/conventions.md | Building new endpoints |
```

---

## Step 4: Create Your First Memory

Create a memory file in your Claude auto-memory directory:

```bash
# Find your memory directory (varies by OS and project path)
ls ~/.claude/projects/*/memory/
```

Create a file like `feedback_pagination.md`:

```markdown
---
name: feedback_pagination
description: Always use cursor pagination, never offset — offset breaks at scale
type: feedback
---

# Cursor Pagination Rule

Use cursor pagination for all list endpoints.

**Why:** Offset pagination does full table scans at high offsets.
**How to apply:** Any list endpoint must accept cursor + limit params.
```

Add it to `MEMORY.md` in the same directory:

```markdown
- [feedback_pagination.md](feedback_pagination.md) — cursor pagination, never offset
```

---

## Step 5: Add Prompt Rewrite Protocol to CLAUDE.md

Add to your project's `CLAUDE.md`:

```markdown
## Prompt Rewrite Protocol

When the user submits ANY prompt:
1. Check for [context-intelligence] tags (auto-injected skill/memory matches)
2. Rewrite as Engineered Prompt: Intent, Scope, Constraints, Skills to Invoke, Memories
3. STOP and wait for confirmation
4. On "go": invoke every listed skill, read memories, execute
```

---

## Step 6: Customize file-dispatch.mjs

Open `~/.claude/hooks/intelligence/file-dispatch.mjs` and add your file patterns:

```javascript
const FILE_SKILL_MAP = [
  { pattern: /api\/.*route\.ts/i, skills: ['/api-design'] },
  { pattern: /middleware\.ts/i, skills: ['/auth-security'] },
  { pattern: /\.test\.ts$/i, skills: ['/testing-standards'] },
  { pattern: /prisma\//i, skills: ['/database-patterns'] },
]
```

---

## Step 7: Test

```bash
echo '{"prompt":"build a new API endpoint with auth","session_id":"test","cwd":"'$(pwd)'"}' \
  | node ~/.claude/hooks/intelligence/prompt-intelligence.mjs
```

You should see matched skills and memories in the output.

---

## Step 8: Start Using It

Open Claude Code in your project. Type or speak a prompt. You should see:

1. `[context-intelligence]` tags in the system context with matched skills
2. Claude rewrites your prompt as an Engineered Prompt
3. Claude waits for your confirmation
4. On "go", Claude loads skills and executes

---

## Troubleshooting

**Hook doesn't fire:**
- Check `~/.claude/settings.json` syntax (valid JSON?)
- Check that Node.js 20+ is installed: `node --version`
- Check the hook file path is correct

**No skills matched:**
- Verify `.claude/skills/*/SKILL.md` files exist in your project
- Check that `promptSignals.phrases` contain words that appear in your prompt
- Try lowering `minScore` to 2 for testing

**No memories matched:**
- Verify memory files exist in your Claude auto-memory directory
- Check that memory files have YAML frontmatter with `description` field
- The description must contain words that match your prompt (4+ characters)

**Hook times out:**
- Default timeout is 8 seconds — scanning 50 skills takes <500ms normally
- Check if your skills directory has very large SKILL.md files (>50KB each)
- Check disk I/O — the hook reads files synchronously
