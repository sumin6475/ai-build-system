# System Map

The architecture document for the Build System. Read this before changing any component. Every component below carries its source and the reason it was chosen, so future edits (including `/system-review` proposals) can be judged against the original rationale.

> **Note on this repo.** The map describes the complete pack. Only some of it ships here — the components adapted from unlicensed sources are listed but not included. See [ASSEMBLY.md](ASSEMBLY.md) for where to get each one.

## The loop

```mermaid
flowchart LR
    subgraph SETUP["Setup (once per project)"]
        A["/create-prd or /create-rules"] --> B["CLAUDE.md + on-demand docs"]
    end
    subgraph PIV["PIV loop (once per feature)"]
        C["/prime"] --> D["/plan-feature → .agents/plans/*.md"]
        D -->|"🧑 approve plan"| E["/execute (fresh context)"]
        E --> F["/validate + /code-review"]
        F -->|"🧑 approve review"| G["/commit → /deploy"]
        G -->|"🧑 confirm ship"| H["shipped"]
    end
    subgraph EVO["Evolution loop (periodic)"]
        I["/execution-report"] --> J["/system-review"]
        J -->|"🧑 curate → PROJECT edits in place; PACK edits upstream, re-copy"| B
    end
    B --> C
    E -.-> I
```

🧑 marks the four human gates. At Level 4 these become candidates for automated gates, one at a time — the parts don't change, the gate positions do.

Two layers underneath the loop, always on:

- **Hooks (deterministic)**: SessionStart orientation → PreToolUse security guard → PostToolUse auto-format + advisory lint → Stop validation gate (blocks turn-end until lint+unit green) → Stop auto-reflector trigger (background CLAUDE.md draft + notification; /system-review adjudicates).
- **Rules (ambient)**: project CLAUDE.md generated from `CLAUDE-template.md`, kept lean; heavy knowledge lives in on-demand docs and skill references.

## Component → source mapping

| Component | File(s) in ai-layer | Primary source | Why this source |
| :--- | :--- | :--- | :--- |
| Rules template | `CLAUDE-template.md` | ai-transformation-workshop `CLAUDE-template.md` + helpline layered-CLAUDE.md pattern | Only fill-in-the-blank template in the ecosystem; helpline adds the "lean root, per-area files as the repo grows" discipline, CODEBASE_MAP.md and .claudeignore patterns |
| Rules generator | `.claude/skills/create-rules/` | ai-transformation-workshop `create-rules.md` | The brownfield entry point: detects stack and patterns from real code, fills the template |
| PRD generator | `.claude/skills/create-prd/` | workshop `prd-interactive.md` (lean core + question gates) + habit-tracker `create-prd.md` (comprehensive sections as extensions) | Greenfield entry point; hard stops implement "reduce assumptions"; habit-tracker's deep sections attach only where real information exists |
| Prime | `.claude/skills/prime/` | habit-tracker `core_piv_loop/prime.md` (+ remote-agentic-coding-system's read-only guard block) | Project-agnostic drop-in; the FORBIDDEN-from-implementing guard is the strongest read-only enforcement language found; slimmed where the SessionStart hook already orients |
| Plan | `.claude/skills/plan-feature/` | habit-tracker `plan-feature.md` (423-line version), cross-checked with ai-transformation-workshop `plan.md` | The centerpiece: 5-phase process, per-task ACTION/PATTERN/GOTCHA/VALIDATE fields, confidence score. The plan file in `.agents/plans/` IS the human gate |
| Execute | `.claude/skills/execute/` | habit-tracker `execute.md` + WISC `execute.md` (fresh-session, clean-git precondition) | Plan-path-as-argument keeps the human choosing what runs; context reset between plan and execute prevents research pollution |
| Validate | `.claude/skills/validate/` | habit-tracker `validate.md` (6-step shape) + ultimate_validate_command pattern (context-engineering-intro) | Keep the lint→test→coverage→build→smoke shape, swap commands per project; the meta-generator can bootstrap project-specific gauntlets later |
| Code review | `.claude/skills/code-review/` + `code-review-fix/` | habit-tracker pair + dark-factory holdout principle + workshop `review.md` severity taxonomy | Review writes a severity-tagged artifact a human triages; reviewer sees requirements + diff only (never the plan) for an independent verdict |
| Review subagents | `.claude/agents/{codebase-analyst, validation-gates, code-reviewer}.md` | context-engineering-intro (analyst, gates) + helpline explorer (read-only-by-tool-grant) + harness-engineering-demo code-reviewer (verdict shape) + dark-factory holdout constraints | validation-gates = "Fix, Don't Disable" gatekeeper for /execute-time loops; analyst is read-only by tool whitelist (permissions, not instructions); code-reviewer never sees plans and cannot edit |
| E2E test | `.claude/skills/e2e-test/` | ai-coding-summit-workshop-2 `e2e-test/SKILL.md` | Top of the validation pyramid: 3 parallel research subagents, browser journeys with screenshots, DB verification. Reports/screenshots stay at project root (deliberate verbatim-adoption exception to the .agents/ rule) |
| Browser CLI reference | `.claude/skills/agent-browser/` | ai-coding-summit-workshop-2 `agent-browser/SKILL.md` | Dense CLI reference the e2e-test skill drives; auto-loadable (no invocation gate) so any session can do browser verification. External dep: `npm i -g agent-browser` |
| Commit | `.claude/skills/commit/` | WISC `commit.md` (Context section) + habit-tracker `commit.md` (atomic minimalism); PRD-status flip is ours | Conventional commits + WHY body + Context section logging AI-layer changes = git log as memory; flips the source PRD's phase Status at landing |
| Deploy | `.claude/skills/deploy/` | Newly written; frontend-mix `deploy` (refuse-unless-validated, dry-run first, rollback notes) + frontend-mix `smoke` (post-deploy verification) + deploy-checklist shape | Only real gap in the ecosystem; Vercel/Railway defaults with per-project tweaks in CLAUDE.md's Deployment section; production command runs only after explicit human confirmation; record in `.agents/deploys/` |
| Hooks | `.claude/hooks/*.py` + `hooks_config.json` + `.claude/settings.json` | harness-engineering-demo (stop_validate, post_tool_use_check née post_tool_use_lint, security_guard) + helpline (session_start_context, propose_claude_md + reflect_claude_md auto-reflector); config/auto-detection layer + macOS notify are ours | Production-tested; ported Windows → macOS and generalized: commands live in hooks_config.json ("auto" = detect from pyproject/package.json; /create-rules pins them). Stop hook makes the loop self-validating regardless of model memory; the auto-reflector drafts+notifies only, never applies (automation policy); settings.json only wires events → scripts |
| Evolution | `.claude/skills/{execution-report, system-review}/` + the auto-reflector hook pair | habit-tracker pair + piv-system-evolution (Friction Log, numbered ready-to-apply proposals) + helpline reflector (draft generator) | The rarest payload: divergence classification (good/bad), root-cause tracing, "propose the actual text". Proposals tagged [PROJECT] (apply in place) vs [PACK] (apply upstream, re-copy — Upstream-first). Fix the system that allowed the bug |
| MCP example | `.mcp.json.example` | ai-transformation-workshop `.mcp.json` shape | Minimal working example (e.g. Playwright); real config is per-project |

## Design principles

1. **Every stage emits a reviewable markdown artifact** into `.agents/` — reading and approving that file is the gate. This is the essence of Level 3. *(habit-tracker artifact convention; ai-transformation-workshop artifact chain)*
2. **Plan and execute in separate contexts.** `/execute` starts fresh with only the plan file. *(summit-workshop-2 Context Reset; WISC execute)*
3. **Validation commands are embedded per-task in the plan**, so the executor self-checks continuously. *(plan-feature VALIDATE fields; PRP validation loops)*
4. **Review is holdout.** The reviewer never sees the plan — only requirements and diff. *(dark-factory holdout principle)*
5. **AI judgment gets deterministic backstops.** Hooks enforce the baseline gate mechanically; commands report on top. Never let the model both decide and execute the ship. *(dark-factory JSON-decision/bash-execution split; harness-demo Stop hook)*
6. **The evolution loop is a day-one part**, not a later add-on. Don't just fix the bug; fix the system that allowed it. *(habit-tracker system-review; course diagram 6)*

## Deferred backlog (Level-4 candidates)

Kept out of `ai-layer/` on purpose. Each needs a logged decision in MEMORY.md before building.

| Item | Source | Why deferred |
| :--- | :--- | :--- |
| Ralph loop (unattended re-feed until DONE) | harness-engineering-demo `ralph/` | Removes the human from the implement loop — that's the L3→L4 jump itself |
| AST codebase-search MCP server | harness-demo / helpline `tooling/mcp/` | Course places LSP/code-intel in phase 4; Python-only; native tooling improving |
| Plugin packaging | helpline `tooling/helpline-ai-layer/` | Right distribution upgrade once assets stabilize; copy-paste is fine while iterating |
| Harness self-test | helpline `tooling/validate/validate_all.py` | "Does my system itself still work" regression suite; valuable once components stop changing weekly |
