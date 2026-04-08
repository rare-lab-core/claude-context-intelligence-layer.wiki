# The Three-Layer System

> Three independent hooks fire at different times. Each layer is a safety net for the others. If one fails, the other two still provide context.

---

## Why Three Layers?

A single injection point is fragile. If the SessionStart hook fails, you lose everything. If context gets compacted during a long conversation, one-time injections vanish.

The three-layer system provides **defense in depth:**

| Layer | Hook | When It Fires | What It Does | Survives Compaction? |
|:---:|:---|:---|:---|:---:|
| 1 | SessionStart | Once per session | Loads project identity + memory index | No (but fires first) |
| 2 | UserPromptSubmit | Every prompt | Scores prompt against skills + memories, injects matches | Yes (re-fires every time) |
| 3 | PreToolUse | Every file access | Checks file path against skill patterns | Yes (re-fires every time) |

Layers 2 and 3 fire on EVERY interaction. Even after context compaction drops Layer 1, Layers 2 and 3 keep injecting fresh context.

---

## Layer 1: SessionStart (Identity)

**Purpose:** Give Claude your project's identity before the first prompt.

**What to inject:**
- Project engineering manual (your rules, standards, anti-patterns)
- The skill mapping table (which keywords trigger which skills)
- The memory index (MEMORY.md — pointers to all stored knowledge)

**Implementation:** A simple Node.js script that reads your project files and outputs them as `additionalContext`:

```javascript
const rules = readFileSync('/path/to/your/rules.md', 'utf-8')
const output = { additionalContext: rules }
process.stdout.write(JSON.stringify(output))
```

**Limitation:** Fires only once. After context compaction in long conversations, this content may be summarized or dropped. That's why Layers 2 and 3 exist.

---

## Layer 2: UserPromptSubmit (Intelligence)

**Purpose:** On every single prompt, score it against all skills and memories and inject the best matches.

**This is the core innovation.** No other Claude Code setup does per-prompt skill matching at the hook level.

**How it works:**

1. Hook receives the prompt text via stdin (JSON with `prompt` field)
2. Scans every `.claude/skills/*/SKILL.md` file
3. Parses YAML frontmatter to extract `promptSignals.phrases`
4. Normalizes the prompt text (lowercase, remove punctuation)
5. Scores each skill's phrases against the normalized prompt
6. Scans all memory files and scores their descriptions similarly
7. Outputs top 3 skills + top 5 memories as `additionalContext`

**What Claude sees:**

```
[context-intelligence] Prompt analysis complete.

Skills matched (MUST invoke via Skill tool during execution):
  - /api-design (score: 12, matched: "API endpoint", "route handler")
  Co-dependencies: /auth-security

Relevant memories (read before executing):
  - feedback_api_pagination.md [FEEDBACK] — Always use cursor pagination, never offset
  - project_api_v3_migration.md [PROJECT] — V3 API is production, V2 deprecated
```

**Key feature:** This fires EVERY prompt. Even after compaction. Even in hour-long sessions. Fresh skill and memory matches on every interaction.

---

## Layer 3: PreToolUse (File Guard)

**Purpose:** When Claude opens or edits a file, check if that file is governed by a skill and remind Claude to load it.

**How it works:**

1. Hook receives the tool call via stdin (JSON with `tool_name` and `tool_input.file_path`)
2. Only activates on `Read`, `Edit`, `Write` tool calls
3. Matches the file path against a static map of regex patterns
4. If matched, outputs a reminder as `additionalContext`

**What Claude sees:**

```
[context-intelligence] File "api/users/route.ts" matches skills: /api-design, /auth-security.
Invoke these skills before making changes.
```

**Why this matters:** Even if Layer 2 missed the skill (prompt was vague), Layer 3 catches it when Claude actually touches the file. Last line of defense.

---

## How They Work Together

**Scenario: Voice prompt about API bug**

```
You: "hey fix that thing where the users endpoint is returning wrong pagination"
```

1. **Layer 1** already loaded your project identity at session start
2. **Layer 2** scores the prompt — matches `/api-design` (score: 8, "endpoint", "pagination") and surfaces `feedback_api_pagination.md` memory
3. **Claude rewrites** the prompt into an Engineered Prompt listing `/api-design` as required skill
4. **You confirm** — Claude loads the skill
5. **Claude opens** `api/users/route.ts`
6. **Layer 3** fires — confirms `/api-design` is already loaded, no reminder needed
7. Claude fixes the pagination using the skill's rules and the memory's lesson

Three layers. Three chances to get the right context. Zero skills missed.
