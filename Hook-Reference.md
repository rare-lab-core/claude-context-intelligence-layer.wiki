# Hook Reference

> Technical reference for both hooks. Input/output format, configuration options, and the scoring algorithm explained.

---

## prompt-intelligence.mjs

**Hook type:** `UserPromptSubmit`
**Fires:** On every user prompt, before Claude processes it
**Timeout:** 8 seconds (configurable)
**Dependencies:** Zero (pure Node.js ESM)

### Input

The hook receives JSON via stdin:

```json
{
  "prompt": "fix the pagination on the users endpoint",
  "session_id": "abc-123",
  "cwd": "/path/to/your/project"
}
```

### Output

JSON to stdout with matched skills and memories:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "[context-intelligence] Prompt analysis complete.\n\nSkills matched...\n\nRelevant memories..."
  }
}
```

Or `{}` if no matches found (no injection).

### Configuration

| Variable | Default | Description |
|:---|:---:|:---|
| `MAX_SKILLS_INJECTED` | 3 | Maximum skills recommended per prompt |
| `MAX_MEMORIES_INJECTED` | 5 | Maximum memories surfaced per prompt |
| `DEFAULT_MIN_SCORE` | 4 | Keyword match threshold for skills |
| `MEMORY_MATCH_THRESHOLD` | 2 | Keyword match threshold for memories |
| `MIN_PROMPT_LENGTH` | 8 | Skip scoring for very short prompts |

### Scoring Algorithm

**Skill scoring:**

1. **Exact phrase match:** If the skill's phrase appears verbatim in the prompt, add `ceil(phrase.length / 4)` points (minimum 2)
2. **Partial word match:** If 60%+ of the phrase's words appear in the prompt, add 1 point
3. **Description overlap:** If 3+ words from the skill's description appear in the prompt, add up to 4 bonus points
4. **Threshold:** Skill must meet its `minScore` (from YAML frontmatter, default 4) to be recommended

**Memory scoring:**

1. Count how many words (4+ characters) from the memory's description appear in the prompt
2. Add type boost: feedback +1, project +0.5
3. Must meet `MEMORY_MATCH_THRESHOLD` (default 2) to be surfaced

**Prioritization:**

1. Unseen skills ranked first (skills not yet injected this session)
2. Then by score (highest first)
3. Then by priority (from YAML frontmatter)

### Skill Dependencies

The hook contains a dependency graph. When a primary skill matches, its dependencies are auto-suggested:

```javascript
const SKILL_DEPENDENCIES = {
  'api-design': ['auth-security'],
  'database-patterns': ['api-design'],
  'react-architecture': ['state-management'],
}
```

Customize this for your project's domain relationships.

### Seen Skills Tracking

The hook writes session files to `.sessions/` directory to track which skills have been injected. Already-seen skills are deprioritized (still shown, but ranked lower) to avoid redundant recommendations.

### Project Detection

The `isTargetProject()` function determines if the hook should activate. Default: checks if `.claude/skills/` exists in the working directory. Customize for your setup.

---

## file-dispatch.mjs

**Hook type:** `PreToolUse`
**Fires:** Before every `Read`, `Edit`, `Write` tool call
**Timeout:** 5 seconds (configurable)
**Dependencies:** Zero (pure Node.js ESM)

### Input

JSON via stdin with the tool call details:

```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "/project/api/users/route.ts"
  }
}
```

### Output

JSON with skill reminder:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "additionalContext": "[context-intelligence] File \"api/users/route.ts\" matches skills: /api-design, /auth-security. Invoke before making changes."
  }
}
```

Or `{}` if no pattern matches.

### Configuration

The `FILE_SKILL_MAP` array contains regex-to-skill mappings:

```javascript
const FILE_SKILL_MAP = [
  { pattern: /api\/.*route\.ts/i, skills: ['/api-design'] },
  { pattern: /middleware\.ts/i, skills: ['/auth-security'] },
  { pattern: /\.test\.ts$/i, skills: ['/testing-standards'] },
  { pattern: /prisma\//i, skills: ['/database-patterns'] },
]
```

Add entries for your project's file patterns. Each entry needs:
- `pattern`: A JavaScript regex that matches file paths
- `skills`: Array of skill names to recommend

---

## Registration in settings.json

Both hooks are registered in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "matcher": "",
        "hooks": [{
          "type": "command",
          "command": "node \"$HOME/.claude/hooks/intelligence/prompt-intelligence.mjs\"",
          "timeout": 8
        }]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Read|Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "node \"$HOME/.claude/hooks/intelligence/file-dispatch.mjs\"",
          "timeout": 5
        }]
      }
    ]
  }
}
```

### matcher Field

- `""` (empty string) — matches everything (use for UserPromptSubmit)
- `"Read|Edit|Write"` — matches specific tool names (use for PreToolUse)
- `"*"` — matches everything (alternative syntax)

---

## Testing Hooks Locally

Test the prompt intelligence hook:

```bash
echo '{"prompt":"build a new API endpoint with auth","session_id":"test","cwd":"."}' \
  | node ~/.claude/hooks/intelligence/prompt-intelligence.mjs
```

Test the file dispatch hook:

```bash
echo '{"tool_name":"Edit","tool_input":{"file_path":"api/users/route.ts"}}' \
  | node ~/.claude/hooks/intelligence/file-dispatch.mjs
```

Both should output JSON with `additionalContext` if matches are found, or `{}` if not.
