# Assembling the full pack

This repo ships the architecture and the parts I wrote. It does **not** ship the components adapted from other people's repos, because most of those repos have no license, which means all rights reserved by default. I can point you at them, but I can't redistribute them.

So this doc is the build sheet. For each missing component: which repo it comes from, which file, and what I changed.

## Before you start

Check each source repo's license yourself before copying anything. As of this writing:

| Source repo | License |
|---|---|
| [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro) | MIT |
| [coleam00/piv-system-evolution](https://github.com/coleam00/piv-system-evolution) | MIT |
| [Wirasm/prp](https://github.com/Wirasm/prp) | MIT |
| [coleam00/remote-agentic-coding-system](https://github.com/coleam00/remote-agentic-coding-system) | CC BY-NC-SA 4.0 |
| [coleam00/habit-tracker](https://github.com/coleam00/habit-tracker) | none stated |
| [coleam00/ai-transformation-workshop](https://github.com/coleam00/ai-transformation-workshop) | none stated |
| [coleam00/ai-coding-summit-workshop-2](https://github.com/coleam00/ai-coding-summit-workshop-2) | none stated |
| [coleam00/harness-engineering-demo](https://github.com/coleam00/harness-engineering-demo) | none stated |
| [coleam00/helpline](https://github.com/coleam00/helpline) | none stated |
| [coleam00/dark-factory-experiment](https://github.com/coleam00/dark-factory-experiment) | none stated |
| [coleam00/frontend-mix](https://github.com/coleam00/frontend-mix) | none stated |

"None stated" means you can read and fork it on GitHub, and that's it. Copying it into your own project is between you and the author.

## What's already here

| Component | Where | Why it's here |
|---|---|---|
| The architecture | `docs/system-map.md` | Mine. The loop, the component→source table, the design principles, the deferred backlog. |
| Design decisions | `DECISIONS.md` | Mine. |
| `.agents/` convention | `ai-layer/.agents/README.md` | Mine. Which stage writes where, and the naming rule. |
| Deploy skill | `ai-layer/.claude/skills/deploy/SKILL.md` | Written from scratch. Nothing in the sources covered deploying. |
| Hook config layer | `ai-layer/.claude/hooks/hooks_config.json` | Mine. The `"auto"` detection scheme, so the pack works in any project on day one. |
| Event wiring | `ai-layer/.claude/settings.json` | Trivial: maps events to script paths. |
| MCP example | `ai-layer/.mcp.json.example` | Trivial. |

## What you need to fetch

### Skills → `ai-layer/.claude/skills/<name>/SKILL.md`

| Skill | Source file | What I changed |
|---|---|---|
| `create-rules` | ai-transformation-workshop `.claude/commands/create-rules.md` | Added helpline's layered-CLAUDE.md, CODEBASE_MAP.md and .claudeignore patterns |
| `create-prd` | ai-transformation-workshop `prd-interactive.md` + habit-tracker `create-prd.md` | Lean core from the first, deep sections from the second attached only as extensions. Filenames drop the `.prd` suffix |
| `prime` | habit-tracker `core_piv_loop/prime.md` | Added remote-agentic-coding-system's read-only guard. Slimmed where the SessionStart hook already orients |
| `plan-feature` | habit-tracker `plan-feature.md` (the 423-line version) | Input-parse table, SOURCE-snippet table and risk table from ai-transformation-workshop `plan.md` |
| `execute` | habit-tracker `core_piv_loop/execute.md` | Clean-tree pre-flight and the incremental/full validation split from context-engineering-intro's WISC use case |
| `validate` | habit-tracker `validation/validate.md` | Generalized from its FastAPI/React commands to read the Validation contract out of CLAUDE.md |
| `code-review` | habit-tracker `validation/code-review.md` | Severity taxonomy and report shape from ai-transformation-workshop `review.md`; holdout rule from dark-factory-experiment |
| `code-review-fix` | habit-tracker `validation/code-review-fix.md` | Kept its deliberately minimal two-argument shape |
| `e2e-test` | ai-coding-summit-workshop-2 `.claude/skills/e2e-test/SKILL.md` | Near-verbatim. Subagent tool naming modernized |
| `agent-browser` | ai-coding-summit-workshop-2 `.claude/skills/agent-browser/SKILL.md` | Near-verbatim CLI reference. Needs `npm i -g agent-browser` |
| `commit` | context-engineering-intro WISC `commit.md` | Atomic-commit minimalism from habit-tracker. The PRD-status flip is mine |
| `execution-report` | habit-tracker `validation/execution-report.md` | Merged with piv-system-evolution's Friction Log and honesty framing |
| `system-review` | habit-tracker `validation/system-review.md` | Merged with piv-system-evolution's numbered ready-to-apply proposals. The `[PROJECT]`/`[PACK]` tagging and the Upstream-first rule are mine |

### Subagents → `ai-layer/.claude/agents/<name>.md`

| Subagent | Source file | What I changed |
|---|---|---|
| `codebase-analyst` | context-engineering-intro `ai-coding-workflows-foundation/agents/codebase-analyst.md` (MIT) | Read-only enforced by tool whitelist, per helpline's explorer |
| `validation-gates` | context-engineering-intro `claude-code-full-guide/.claude/agents/validation-gates.md` (MIT) | Trimmed the per-language command tables; defers to CLAUDE.md's Validation contract |
| `code-reviewer` | harness-engineering-demo `.claude/agents/code-reviewer.md` | Its app-specific rule list generalized to read from CLAUDE.md; its codebase-search MCP swapped for Grep/Glob. Holdout constraints from dark-factory-experiment |

### Hooks → `ai-layer/.claude/hooks/*.py`

| Hook | Source file | What I changed |
|---|---|---|
| `stop_validate.py` | harness-engineering-demo `.claude/hooks/stop_validate.py` | Ported Windows→macOS. Reads commands from `hooks_config.json` instead of hardcoding one app's paths |
| `post_tool_use_check.py` | harness-engineering-demo `.claude/hooks/post_tool_use_lint.py` | Same port. Also auto-formats, and feeds results back via `additionalContext` |
| `security_guard.py` | harness-engineering-demo `.claude/hooks/security_guard.py` | Same port. Template env files stay readable so scaffolding still works |
| `session_start_context.py` | helpline `.claude/hooks/session_start_context.py` | Same port |
| `propose_claude_md.py` + `reflect_claude_md.py` | helpline's auto-reflector pair | Drafts and notifies only. Never applies an edit. `/system-review` adjudicates the drafts |
| `_common.py` | mine, except the `run()` helper (from harness-engineering-demo `stop_validate.py`) | Config loading, project auto-detection, macOS notify |

`hooks_config.json` in this repo is the contract those hooks read. Its `"auto"` mode detects lint and test commands from root-level `pyproject.toml` or `package.json`, so the pack works with zero config on day one, and `/create-rules` pins explicit commands during setup.

### Rules template → `ai-layer/CLAUDE-template.md`

From ai-transformation-workshop `CLAUDE-template.md`, plus helpline's "lean root, per-area files as the repo grows" discipline.

## If you'd rather not assemble it

Read `docs/system-map.md` and build your own. The value of this project was never the files. It was working out which parts a build loop actually needs, where each human gate belongs, and why. That reasoning is all here, and it applies whatever you fill the slots with.
