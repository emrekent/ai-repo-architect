# Platform Matrix, Architecture Boundaries, and Evidence Basis

Reference guide for cross-tool instruction discovery, web/mobile monorepo boundaries, conditional tooling adoption, and the evidence behind the skill's decision rules.

## 1. Cross-Tool Instruction Discovery

| Tool | Root & Nested Context | Skills Discovery | Key Limits & Quirks |
|---|---|---|---|
| **Codex** | `AGENTS.md` (global + repo root down to CWD; deeper overrides shallower) | `.agents/skills/` (loads `name` + `description` at startup; body on trigger) | Default combined project-document limit is 32 KiB. Excess skills may be omitted or truncated. |
| **Claude Code** | `./CLAUDE.md` or `./.claude/CLAUDE.md`; path-specific `.claude/rules/` | `.claude/skills/` and `.agents/skills/` | Root memory survives compaction and is re-read—bloated `CLAUDE.md` incurs persistent token cost. Supports `@AGENTS.md` import. |
| **Cursor** | `AGENTS.md` (root and nested) and `.cursor/rules/*.mdc` | `.agents/skills/` | `.cursor/rules/` requires `.mdc` with `description`, `globs`, or `alwaysApply` frontmatter; plain `.md` files are not equivalent rules. |
| **Gemini CLI** | `GEMINI.md` (hierarchical; deeper supplements/overrides broader) | `.agents/skills/` | Inspect effective context with `/memory show`. Do not assume Claude `@` import syntax works without verifying the installed version. |

### Native Discovery vs. On-Demand Reading

- **Native instruction discovery:** the tool loads the file automatically (per the table above: `AGENTS.md` for Codex and Cursor, `CLAUDE.md` for Claude Code, `GEMINI.md` for Gemini CLI). Claude Code and Gemini CLI reach `AGENTS.md` only via the thin `@AGENTS.md` import / pointer in their own file; confirm in the installed version (Gemini: `/memory show`).
- **On-demand reading:** `README.md`, `ROADMAP.md`, and specialized docs are not assumed to be auto-loaded by any tool; the agent reads relevant sections when `AGENTS.md` context rules direct it to.
- **Conductor:** native instruction discovery is not documented in this matrix; treat it as unverified and have the agent read `AGENTS.md` explicitly (for example via the task prompt or repository setup) until confirmed for the installed version. No auto-loading, config keys, or compatibility beyond this are claimed.
- Skills discovery (`.agents/skills/`) is separate from instruction discovery; see the table above.

### Portability Model

1. Keep `AGENTS.md` as the single canonical source of truth.
2. Add `CLAUDE.md` (`@AGENTS.md`) only if Claude Code is used.
3. Add `GEMINI.md` (short pointer to `AGENTS.md`) only if Gemini CLI is used.
4. Use `.agents/skills/` for portable on-demand workflows shared across tools.
5. Keep product description in `README.md` and task/progress state in `ROADMAP.md`; never copy them into vendor files.
6. Never duplicate full policy text across `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and `.cursor/rules/`.

## 2. Web, Mobile, and Shared Monorepo Boundaries

### Single-App vs. Monorepo Decision

- **Single deployable app:** Keep a flat structure (`src/`, `tests/`, `AGENTS.md`, `README.md`). Do not create `apps/` and `packages/` prematurely.
- **Two or more deployable targets sharing code (e.g., web + mobile):** Adopt `apps/` and `packages/` with explicit workspace boundaries.

### Recommended Web + Mobile Layout

```text
project/
├── AGENTS.md                 # Shared commands, completion contract, repo-wide constraints
├── README.md                 # Product, architecture, setup, and workspace map
├── ROADMAP.md                # Phases, tasks, acceptance criteria, progress (Standard profile)
├── apps/
│   ├── web/
│   │   ├── AGENTS.md         # Web commands, browser/DOM verification
│   │   └── package.json
│   └── mobile/
│       ├── AGENTS.md         # Native commands, simulator/device verification
│       ├── app.json
│       ├── eas.json          # Keep eas.json in app dir; run EAS commands from here
│       └── package.json
├── packages/
│   ├── contracts/            # API schemas, transport types, analytics event contracts
│   ├── domain/               # Pure business rules, state machines, formatting, calculations
│   └── config/               # Shared TS/lint/test config (only if needed)
├── docs/decisions/           # Consequential ADRs only
├── .agents/skills/           # Portable on-demand workflows
├── package.json
└── pnpm-workspace.yaml
```

### Sharing Rules

- **Share:** API contracts and generated clients, validation schemas (e.g., Zod), domain types, pure business rules, formatting/calculations, state machines, analytics event contracts.
- **Keep platform-specific:** Routing and navigation, visual UI components and interaction patterns, local storage, permissions, notifications, deep links, native modules, build/release config, and verification commands.
- **Enforce boundaries:** Export through explicit `package.json` `exports`. Forbid relative cross-package imports like `../packages/domain/src/internal`.
- **Expo / React Native specifics:** Expo SDK 52+ handles common Metro monorepo resolution automatically. Prevent duplicate React, React Native, or native module versions across workspace lockfiles to avoid runtime crashes.

## 3. Conditional Adoption Triggers

Adopt advanced agent infrastructure in order, only after observing repeated friction:

1. **Instructions (`AGENTS.md`)** -> Baseline for every repo.
2. **Deterministic Checks (formatters, linters, typecheck, tests, CI)** -> Baseline; stronger than prose rules.
3. **Reusable Skills (`.agents/skills/`)** -> Add when a multi-step workflow repeats across sessions.
4. **Hooks** -> Add for deterministic local enforcement (auto-formatting changed files, blocking edits to `.env`/secrets/migrations, validating generated files). Keep hooks fast; leave full test suites to CI.
5. **Subagents** -> Add for broad read-only exploration, independent diff review (fresh context unanchored to implementation), or truly parallel tasks with non-overlapping files. Limit to 2–3 focused roles; keep main agent as integrator.
6. **Worktrees** -> Add when running parallel implementation tasks to prevent agents from overwriting uncommitted work.
7. **MCP Servers** -> Connect last, only for live data/actions unavailable locally (current library docs, issue trackers, browser automation, Expo builds, crash logs, simulator screenshots). Treat third-party MCP servers and skills as executable supply-chain inputs with least-privilege permissions.

## 4. Candidate Ecosystem Skills (Optional Recommendations)

Recommend external skills **only** when the repository uses the matching stack and the user wants specialized workflows. Do not mandate them:

- **React / Next.js:** Vercel React Best Practices (`vercel-labs/agent-skills`) — trigger only for relevant frontend performance/rendering work.
- **React Native / Expo:** Expo official skills (`expo/skills`) for Expo builds, upgrades, and simulator verification; Callstack React Native Best Practices (`callstackincubator/agent-skills`) for profiling-backed performance optimization.
- **Cross-platform engineering discipline:** Superpowers (`obra/superpowers`) — adopt individual workflows (TDD, systematic debugging, verification-before-completion) selectively; measure token overhead.

## 5. Evidence & Source Basis

Key design rules derive from empirical research, official vendor documentation, and security standards:

- **Concise root instructions:** An empirical study of agent context files ([arXiv:2602.11988](https://arxiv.org/abs/2602.11988)) found LLM-generated context files increased cost by >20% on average without generally improving task success, with repository overviews being particularly unhelpful. Concise, task-specific operational requirements remain effective.
- **Executable verification & small diffs:** Aligned with [OpenAI Codex best practices](https://developers.openai.com/codex/learn/best-practices) and [Anthropic Claude Code best practices](https://code.claude.com/docs/en/best-practices).
- **Progressive disclosure & tool discovery:** Aligned with [Codex AGENTS.md & Skills](https://developers.openai.com/codex/agent-configuration/agents-md), [Claude Code Memory](https://docs.anthropic.com/en/docs/claude-code/memory), [Cursor Rules & Skills](https://cursor.com/docs/rules), [Gemini CLI Configuration](https://geminicli.com/docs/reference/configuration/), and the [Agent Skills specification](https://agentskills.io/).
- **Security & test integrity:** Aligned with [OWASP Secure Coding with AI](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html) (treat repo/external content as untrusted, verify AI-suggested packages, prevent test weakening, restrict credentials).
- **Web-to-mobile monorepos:** Aligned with [Expo Monorepos](https://docs.expo.dev/guides/monorepos/) and [Turborepo Repository Structure](https://turborepo.com/docs/crafting-your-repository/structuring-a-repository).
