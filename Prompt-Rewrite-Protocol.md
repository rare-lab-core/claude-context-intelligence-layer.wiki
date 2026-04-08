# Prompt Rewrite Protocol

> The system that turns messy voice-to-text prompts into precise, skill-equipped execution plans. Claude proves understanding before writing a single line of code.

---

## Why This Exists

If you use voice-to-text (Wispr Flow, macOS Dictation, Superwhisper, or any STT), your prompts look like this:

> "hey so I want to fix that thing where the auth middleware is breaking on the API routes you know the one we fixed last month but it came back and also add rate limiting following our pattern"

This is 200-500 words of stream-of-consciousness. Vague references ("that thing"). Implicit context ("the one we fixed"). Missing technical specifics.

If Claude executes this literally, you get:
- Wrong assumptions about which file to edit
- Missed constraints from past lessons
- Skills not loaded, conventions not followed
- 3-4 wasted rounds of back-and-forth

The Prompt Rewrite Protocol fixes this by forcing Claude to **restructure first, execute second.**

---

## The Two Phases

### Phase 1: REWRITE

When you submit ANY prompt, Claude does NOT execute. Instead:

1. **Reads the auto-injected context** from the UserPromptSubmit hook — matched skills and memories
2. **Parses your raw input** — extracts the actual intent buried in the rambling
3. **Cross-references** against project state, memories, and skill matches
4. **Reads relevant memory files** — extracts constraints and lessons
5. **Outputs a structured Engineered Prompt:**

```
Engineered Prompt

Intent:       Fix auth middleware race condition on /api/users + add rate limiting
Scope:        middleware.ts + api/users/route.ts
Context:      This bug recurred — was fixed on March 15 but came back after refactor
Constraints:  - feedback_auth_fix.md says validate in handler, not middleware
              - feedback_rate_limit.md says per-user limits, not global
Skills:       /auth-security + /api-design
Memories:     feedback_auth_fix.md, feedback_rate_limit.md

Awaiting confirmation, Captain
```

6. **STOPS.** No code. No file reads. No tool calls. Waits for you.

### Phase 2: EXECUTE

When you say "go", "full power", "ship it", or any confirmation:

1. Claude **invokes every listed skill** using the Skill tool — non-negotiable
2. Claude **reads the referenced memory files** — absorbs the lessons
3. Claude **executes** following the approach outlined in the Engineered Prompt
4. Claude **verifies** against the success criteria before claiming completion

---

## Why the Two-Phase Split Matters

### It Catches Wrong Assumptions

Without the rewrite, Claude might:
- Edit the wrong file (assumed `middleware.ts` but the bug is in `auth/validate.ts`)
- Miss a constraint (didn't know rate limiting must be per-user)
- Skip a skill (didn't load `/auth-security` and violated a convention)

With the rewrite, you SEE the plan before execution. One quick scan tells you if Claude understood correctly. If not, you correct it in 3 seconds instead of debugging for 30 minutes.

### It Forces Skill Identification

The Engineered Prompt has a **mandatory** "Skills to Invoke" field. Claude cannot skip it. The auto-injection hook pre-scores the best matches, and Claude includes them plus any additional skills it identifies from CLAUDE.md.

### It Surfaces Constraints

Memory files contain lessons from past failures. The rewrite forces Claude to read these BEFORE writing code, not after breaking something.

---

## Voice-to-Text Optimization

The protocol was designed specifically for voice input. Here's why it matters:

| Voice Input Problem | How the Protocol Fixes It |
|:---|:---|
| Vague references ("that thing") | Forces Claude to name the specific file/system |
| Implicit context ("you know the one") | Cross-references memories to resolve |
| Missing technical specifics | Adds scope, constraints, approach from project context |
| Stream-of-consciousness structure | Restructures into intent/scope/constraints |
| Multiple requests in one prompt | Separates into distinct items in the approach |

### The Flow for Voice Users

```
You speak naturally into your mic
    (no cleanup, no structure, no worry)
         |
         v
Raw text lands in Claude Code
         |
         v
Hooks auto-inject matched skills + memories
         |
         v
Claude outputs a clean Engineered Prompt
    (you scan it in 5 seconds)
         |
         v
You say "go"
         |
         v
Claude executes with full context loaded
```

You never have to type a structured prompt. You never have to remember skill names. You never have to search for past lessons. The system handles all of it.

---

## Adding to Your Project

Add to your `CLAUDE.md`:

```markdown
## Prompt Rewrite Protocol (MANDATORY)

When the user submits ANY prompt:

1. Check for [context-intelligence] tags in system context
2. Rewrite as a structured Engineered Prompt:
   - Intent, Scope, Context, Constraints
   - Skills to Invoke (MANDATORY)
   - Memories Loaded
3. STOP. Wait for confirmation.
4. On confirmation: invoke skills, read memories, execute.

Rules:
- NEVER skip the rewrite, even for "simple" prompts
- If Skills to Invoke is empty, the rewrite is INCOMPLETE
- If the user says "skip rewrite" or "just do it", respect the override
```

See the full template: [PROMPT-REWRITE-PROTOCOL.md](https://github.com/rare-lab-core/claude-context-intelligence-layer/blob/main/examples/PROMPT-REWRITE-PROTOCOL.md)
