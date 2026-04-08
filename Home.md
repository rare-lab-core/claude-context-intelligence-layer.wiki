# Claude Context Intelligence Layer

> Make Claude Code remember everything. Three hooks. Zero dependencies. Your Claude becomes a senior engineer who's been on your team for months.

---

## What Is This?

A context intelligence layer that sits on top of Claude Code. It transforms a general-purpose AI coding assistant into a deeply specialized engineering partner that:

- Knows your project's architecture, conventions, and hard-won lessons
- Automatically loads relevant domain expertise on every prompt
- Turns vague voice-to-text prompts into precise execution plans
- Prevents repeating past mistakes through persistent memory
- Catches file-level context before you edit governed files

---

## How It Works (30-Second Version)

1. **You speak** (or type) a messy prompt
2. **Hooks fire automatically** — scan your skills and memories, score against your prompt, inject the top matches
3. **Claude rewrites** your prompt into a structured Engineered Prompt with skills and memories listed
4. **You say "go"** — Claude loads every listed skill, reads the memories, executes with full context
5. **File guards** remind Claude to load skills when touching governed files

Three layers. Three hooks. Complete context preservation across sessions, across prompts, across context compaction.

---

## Wiki Pages

### Core Concepts

- [[The Three-Layer System]] — how SessionStart, UserPromptSubmit, and PreToolUse hooks work together
- [[Prompt Rewrite Protocol]] — the voice-to-execution pipeline that turns rambling into precision
- [[Cognitive Mesh Architecture]] — how to structure skills as specialist brains, not document dumps
- [[Memory System]] — four memory types, relevance scoring, and auto-injection

### Technical Reference

- [[Hook Reference]] — detailed API and configuration for both hooks
- [[Skill YAML Frontmatter]] — the keyword matching system explained
- [[Dependency Graph]] — how skill co-dependencies auto-expand

### Getting Started

- [[Setup Guide]] — 5-minute installation from zero to working system
- [[Your First Skill]] — step-by-step guide to creating a specialist skill
- [[Your First Memory]] — how to save a lesson so Claude never forgets

---

## Quick Links

- [Main Repository](https://github.com/rare-lab-core/claude-context-intelligence-layer)
- [Hook Source Code](https://github.com/rare-lab-core/claude-context-intelligence-layer/tree/main/hooks)
- [Templates & Examples](https://github.com/rare-lab-core/claude-context-intelligence-layer/tree/main/examples)
