# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

## Repository Guide

This section documents the repository itself for AI assistants working on it.

### Purpose

This repo distributes a set of behavioral guidelines (the four principles above) via two channels:
1. **Claude Code Plugin** — installed via `/plugin install` from the marketplace
2. **Direct CLAUDE.md** — copied into any project via `curl`

### Structure

```
.claude-plugin/
  plugin.json          # Plugin manifest: name, version, author, points to skills/
  marketplace.json     # Marketplace listing metadata

skills/
  karpathy-guidelines/
    SKILL.md           # Skill entrypoint: YAML frontmatter + same four principles

CLAUDE.md              # The guidelines (this file) — the primary distributable artifact
EXAMPLES.md            # Before/after examples illustrating all four principles
README.md              # Project overview, install instructions, principle explanations
```

### Content Relationships

The four principles appear in three places that must stay consistent:
- `CLAUDE.md` — concise, directive form (the copy users embed in their projects)
- `skills/karpathy-guidelines/SKILL.md` — identical content with YAML frontmatter for the plugin system
- `README.md` — expanded explanatory form with rationale and examples

When updating principle wording, update all three. `EXAMPLES.md` illustrates the principles but does not define them — update it separately if needed.

### No Build or Test Steps

This is a pure Markdown repository. There are no:
- Package managers (no `npm install`, `pip install`, etc.)
- Build steps
- Test suites
- CI/CD pipelines

Verification is manual: read the changed files and confirm consistency.

### Plugin System

`plugin.json` declares the skill directory path (`./skills/karpathy-guidelines`). `SKILL.md` is the skill entrypoint — Claude Code reads the YAML frontmatter (`name`, `description`, `license`) then the Markdown body. If adding a new skill, add a new subdirectory under `skills/` and register it in `plugin.json`'s `skills` array.

### Making Changes

- **Wording edits to principles**: Update `CLAUDE.md`, `SKILL.md`, and `README.md` together.
- **New examples**: Add to `EXAMPLES.md` only.
- **Plugin metadata** (version bump, keywords, author): Edit `plugin.json` and `marketplace.json`.
- **Install instructions**: Edit `README.md` only.

### Branch Convention

Development happens on feature branches off `main`. The default branch for AI-assisted work is specified in the session context. Always push to the designated branch.
