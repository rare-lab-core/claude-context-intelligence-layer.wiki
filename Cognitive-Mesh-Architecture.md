# Cognitive Mesh Architecture

> How to structure Claude Code skills as specialist brains that collaborate through a mesh — not monolithic documents that try to know everything.

---

## The Core Idea

Most people create 3-4 giant skill files that cover everything. This breaks down because 95% of loaded content is irrelevant to any single task.

The Cognitive Mesh splits skills into **specialists** that each own ONE domain deeply, **orchestrators** that route between them, and **hooks** that auto-match the right ones to each prompt.

---

## Three Layers

### Layer 1: Specialists (The Scientists)

Each specialist owns one domain with laser focus:

- Its own SKILL.md with domain-specific rules, decision trees, and anti-patterns
- 4-30 reference documents (800-2000 lines each) loaded on-demand
- Clear boundaries: what it covers AND what it explicitly does NOT cover
- Never absorbed into a larger skill — sovereignty preserved

**Example:** An `api-design` specialist covers REST conventions, error handling, versioning, rate limiting. It does NOT cover auth (that's `/auth-security`) or database queries (that's `/database-patterns`).

### Layer 2: Orchestrators (The Department Heads)

Thin routing layers for projects with 10+ specialists:

- Small SKILL.md (~200 lines) focused on routing, not domain knowledge
- Routes to 4-7 specialists based on task type
- Owns only cross-domain synthesis content (how domains combine for YOUR project)
- NOT required for smaller projects — the hooks handle routing

### Layer 3: Hooks (The Dispatcher)

The auto-injection system:

- Reads all SKILL.md YAML frontmatters
- Scores each prompt against keyword phrases
- Loads up to 3 skills per invocation (orchestrator + 2 specialists)
- No manual skill selection needed

---

## Why This Beats Monolithic Skills

| Factor | Monolithic | Cognitive Mesh |
|:---|:---|:---|
| Content relevance per task | ~5-15% | ~60-80% |
| Specialist depth | Diluted into routing | Preserved — own SKILL.md |
| Adding new domains | Makes the monolith heavier | New skill, zero impact on others |
| Skill slot usage | 1 giant skill = 1 of 3 slots wasted | 3 focused skills = 3 slots used well |
| Maintenance | Edit the monolith for any change | Edit only the affected specialist |

---

## Building Your Mesh

### Step 1: List Your Domains (5-10)

What are the major knowledge areas in your project?

```
Example SaaS product:
  API design, Auth, Database, React, State management,
  Testing, Deployment, Performance
```

### Step 2: One Specialist Per Domain

```bash
mkdir -p .claude/skills/api-design/references
mkdir -p .claude/skills/auth-security/references
mkdir -p .claude/skills/database-patterns/references
```

### Step 3: Write Each SKILL.md

Every specialist needs:
1. **YAML frontmatter** — keyword phrases for auto-matching
2. **Domain identity** — covers X, does NOT cover Y
3. **Decision tree** — "for task X, read reference Y"
4. **Non-negotiables** — 5-10 quality rules
5. **Anti-patterns** — 5-10 common mistakes
6. **Reference table** — index of all reference docs

### Step 4: Add Orchestrators (10+ specialists only)

If you have fewer than 10 specialists, skip orchestrators. The hooks handle routing.

### Step 5: Define Dependencies

In the hook config, define which skills commonly need each other:

```javascript
const SKILL_DEPENDENCIES = {
  'api-design': ['auth-security'],
  'database-patterns': ['api-design'],
  'react-architecture': ['state-management'],
}
```

---

## Scaling Guide

| Project Size | Specialists | Orchestrators | Reference Docs |
|:---|:---:|:---:|:---:|
| Side project | 3-5 | 0 | 10-20 |
| Startup MVP | 5-10 | 1-2 | 20-50 |
| Growth-stage | 10-20 | 2-3 | 50-150 |
| Enterprise | 20-50 | 3-5 | 150-500+ |

The system scales linearly. Scanning 50 SKILL.md files takes <500ms. No performance degradation.

---

## Full Guide

For the complete architecture guide with specialist anatomy, orchestrator anatomy, reference naming conventions, and the split-vs-keep decision framework:

See [COGNITIVE-MESH-ARCHITECTURE.md](https://github.com/rare-lab-core/claude-context-intelligence-layer/blob/main/examples/COGNITIVE-MESH-ARCHITECTURE.md)
