# Design decisions

Why the system is shaped this way. Each entry is the choice plus the reasoning, so a later change can be judged against the original intent instead of guessed at.

## Build for Level 3, aim at Level 5 (2026-07-10)

Five levels of AI-assisted building, roughly: you write everything → AI autocompletes → **AI builds, you approve at gates** → AI builds, automated gates approve → nobody's watching.

I built for Level 3 and treat the fully autonomous version as the north star, not the target.

The reason is that L3 and L4 are made of the same parts. What changes between them is *which human gates become automated gates*. So building L3 properly is building L4's foundation, and skipping to L4 means building both badly.

## The artifact is the gate

Every stage writes a markdown file into `.agents/` — a PRD, a plan, a review, a report. Reading and approving that file is the human gate.

This is the whole idea of Level 3. Approval that happens in conversation leaves no record and can't be reviewed later. Approval that happens against a file does both.

## Plan and execute in separate contexts

`/plan-feature` researches and writes a plan. `/execute` starts fresh with only the plan file as context.

Research pollutes execution. A model that just spent 40 turns exploring the codebase carries all of that into the build, including the dead ends. Handing execution a clean context and one good plan produces better code than handing it a messy context and the same plan.

## Review never sees the plan

`/code-review` gets the requirements and the diff. Not the plan, not the reasoning, not the execution report.

A reviewer that has read the plan grades against the plan. What you want is a reviewer that grades against reality. This is the holdout idea borrowed from evaluation: keep something back, or you're just measuring agreement with yourself.

## AI judgment gets a deterministic backstop

Two layers of validation, on purpose:

- The **Stop hook** blocks the end of a turn until lint and unit tests are green. Mechanical, no model judgment involved.
- **`/validate`** is the full pre-ship gauntlet (build, e2e, smoke) and produces a human-readable report.

The hook exists because a model that both decides the work is done and executes the ship has no check on it. The rule is never let the same judgment do both.

## Automation may draft and notify, never decide (2026-07-10)

Work that the system can do automatically stays automatic, as long as it only **drafts or notifies** and never **decides**.

Human gates should be decision points, not chores. Making someone click through a step that involves no judgment doesn't add oversight, it just adds friction and trains them to click without reading.

Concretely: the CLAUDE.md auto-reflector fires at turn end, writes a draft proposal, and notifies. It never applies an edit. `/system-review` adjudicates the drafts. The post-edit hook auto-formats (mechanical, safe) but only advises on lint.

## The evolution loop is a day-one part

`/execution-report` → `/system-review` → approve → apply upstream.

Most harnesses add self-improvement later, if ever. But the interesting failures are the ones where the *system* let a bug through, not where the model made a mistake. Without a loop that classifies divergences as good or bad and traces them to a root cause, you fix bugs forever and never fix the thing producing them.

It proved itself immediately: the first real run through the full loop produced seven proposals, all of which were applied. The system improved itself from its own first use.

## Upstream first

Fixes found while using a project's copy get applied to the pack first, then re-copied out. The pack is the single source of truth; project copies are downstream.

`/system-review` tags each proposal `[PROJECT]` (apply here) or `[PACK]` (apply upstream, re-copy) so the distinction survives the review.

## Hook commands live in config, not in code (2026-07-10)

The hooks I adapted had one demo app's paths hardcoded into them. A pack that only works in the project it was extracted from isn't a pack.

So `settings.json` only wires events to scripts, and the actual lint/test/format commands live in `hooks_config.json`. Its default is `"auto"`, which detects commands from root-level `pyproject.toml` or `package.json` and is guarded on tool presence, so a missing optional tool never fails the gate. `/create-rules` replaces `"auto"` with explicit commands during setup.

Result: zero config on day one, precise config once the project knows what it is.

## Skills, not commands (2026-07-10)

One format everywhere. The loop phases are authored as skills (`SKILL.md`), never as `.claude/commands/`.

Skills support progressive disclosure and path scoping, and mixing two formats in one pack means every future contributor has to ask which one to use.

## Code beats a stale PRD (2026-07-10)

When `/create-rules` runs on a project that already has substantial code, the **code** is the authority and the PRD only fills gaps in intent and scope.

Otherwise mature projects regenerate their rules from a document that stopped being true months ago.

## `/execution-report` stays separate from `/execute` (2026-07-10)

One of the source systems fuses them. I kept them apart, because the report is `/system-review`'s input. That separation is what makes the meta loop work at all — fuse them and the report becomes a footnote nobody reads instead of a document another stage consumes.

## What I deliberately did not build

Kept out on purpose. Each needs a logged decision before it goes in.

- **Unattended iteration loop** — removing the human from the implement loop *is* the L3→L4 jump. That's a decision, not a feature.
- **AST codebase-search MCP server** — Python-only in the source, and native tooling is improving fast.
- **Plugin packaging** — the right distribution upgrade once the assets stop changing weekly. Copy-paste is fine while iterating.
- **Harness self-test** — a "does my system still work" regression suite. Valuable once components stabilize.
