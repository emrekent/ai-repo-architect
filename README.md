# ai-repo-architect

A portable, platform-neutral agent skill for initializing, auditing, and optimizing repositories for AI-native software development. Designed for solo builders and small teams shipping web and mobile apps with **Claude Code**, **Codex**, **Cursor**, **Gemini CLI**, and **Conductor**. Current version: **1.1.0**.

## What It Does

`ai-repo-architect` replaces bloated, drift-prone instruction files with the smallest effective repository architecture:

- **Initialize:** Selects the smallest appropriate repository profile and generates only the necessary files (`AGENTS.md`, `README.md`, and `ROADMAP.md` for active software projects, plus thin vendor entry points only for active tools), derived strictly from inspected project files.
- **Audit:** Read-only by default. Diagnoses missing, redundant, outdated, or conflicting instructions, duplicated ownership, conflicting task states, token bloat, unverified commands, security gaps, and broken package boundaries.
- **Optimize:** Prunes bloated context, consolidates duplicated rules into a single source of truth, introduces on-demand `.agents/skills/` when workflows repeat, and structures shared web/mobile boundaries when a project expands. Consolidating legacy `BRIEF.md`/`CHECKLIST.md`/`CHANGELOG.md` content into canonical owners happens only when authorized and never silently deletes files.

## Repository Profiles

| Profile | Files | Default for |
|---|---|---|
| Minimal | `AGENTS.md`, `README.md` | Small or untracked work |
| Standard | `AGENTS.md`, `README.md`, `ROADMAP.md` | Active software projects |
| Extended | Standard + specialized docs, only when justified | Demonstrated complexity or operational needs |

Ownership: `AGENTS.md` = agent operating rules; `README.md` = product, architecture, setup (replaces `BRIEF.md`); `ROADMAP.md` = tasks, progress, backlog (replaces `CHECKLIST.md`); `CHANGELOG.md` is conditional. Task lifecycle: Planned → Implemented → Validated → In review → Merged → Accepted → Released, established from Git/PR/test/deployment evidence. Details live in `SKILL.md`.

## Core Coverage

- Canonical `AGENTS.md` and human `README.md` design
- Cross-tool compatibility (`CLAUDE.md`, `GEMINI.md`, Cursor `AGENTS.md` / `.cursor/rules/*.mdc`, `.agents/skills/`)
- Progressive disclosure and context placement
- Web, mobile, and shared web-to-mobile monorepo boundaries (contracts/domain shared, UI/native separate)
- Risk-based verification, deterministic enforcement, and OWASP-aligned AI security guardrails
- Conditional adoption of subagents, hooks, worktrees, and MCP servers (only after observed friction)
- Repository profiles, canonical information ownership, evidence-based lifecycle states, and on-demand context loading
- Documentation drift prevention and non-destructive migration

## Installation

Install into your project (`.agents/skills/`) or your global skills directory so any compatible agent can discover it automatically.

### Using the Skills CLI

```bash
npx skills add emrekent/ai-repo-architect
```

Add `-g` for a global install. Requires Node.js 22.20 or later.

### Manual Installation

Clone or copy this repository into your project or global skills folder:

```bash
# Project-local (shared across Codex, Cursor, Gemini CLI, Claude Code)
git clone https://github.com/emrekent/ai-repo-architect.git .agents/skills/ai-repo-architect

# Or user-global
git clone https://github.com/emrekent/ai-repo-architect.git ~/.agents/skills/ai-repo-architect
```

## Usage Examples

### 1. Initialize a New Web App

Prompt your agent in a freshly scaffolded Next.js, Vite, or Astro repository:

> "Use `ai-repo-architect` to initialize this repository for Claude Code and Cursor."

The agent inspects `package.json`, lockfiles, and existing configs, then creates a concise `AGENTS.md` with verified commands, a `README.md`, a `ROADMAP.md` (Standard profile for an active project), and a thin `CLAUDE.md` (`@AGENTS.md`) without inventing scripts or adding unnecessary monorepo folders.

### 2. Audit an Existing, Poorly Documented Repository

Prompt your agent in an older project with stale docs or duplicated rules across tools:

> "Audit this repo's AI instructions and docs using `ai-repo-architect`. Don't edit files yet—just report what's missing, redundant, or conflicting."

The agent inspects all instruction files and manifests, then returns a prioritized report classifying issues (`missing`, `redundant`, `outdated`, `conflicting`) and separating mandatory fixes from optional recommendations.

### 3. Migrate Legacy Docs to the Standard Profile

> "Use `ai-repo-architect` in Optimize mode to consolidate `BRIEF.md` and `CHECKLIST.md` into `README.md` and `ROADMAP.md`. Show the mapping first; keep the legacy files until I approve removal."

The agent inspects the docs and Git state, maps each responsibility to its canonical owner, preserves requirements, unfinished tasks, acceptance criteria, decisions, and history, updates references, and lists legacy files left in place.

### 4. Expand a Web App to Mobile

Prompt your agent when adding an Expo / React Native app alongside an existing web app:

> "We're adding an Expo mobile app to this web repo. Use `ai-repo-architect` to optimize the repository structure and agent instructions."

The agent designs explicit workspace boundaries (`apps/web/`, `apps/mobile/`, `packages/contracts/`, `packages/domain/`), adds a nested `apps/mobile/AGENTS.md` for native/simulator verification, and enforces package `exports` while keeping UI and native integrations separate.

## Repository Contents

```text
ai-repo-architect/
├── SKILL.md                        # Canonical skill: modes, workflow, decision rules, documentation standard
├── README.md                       # Overview, installation, and usage examples
├── LICENSE                         # MIT License
└── references/
    ├── templates.md                # AGENTS.md, README.md, ROADMAP.md, vendor, nested, skill, and ADR templates
    └── platform-matrix.md          # Tool quirks, monorepo rules, and evidence basis
```

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Emre Kent.
