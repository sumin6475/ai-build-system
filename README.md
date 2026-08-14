# AI Build System

A workflow for building software with AI where you stay in control of the decisions and the AI does the work.

I read through eleven different AI coding setups, took the part each one got right, and assembled them into a single loop. This repo is that loop: the architecture, the reasoning behind every choice, and the pieces I wrote myself.

## The idea

Most AI coding either gives you too little control (you approve nothing, you get slop) or too much (you approve everything, you're just typing slower).

The middle is: **the AI writes a document, you read the document, then it acts.** A plan before it builds. A review before it ships. Every stage leaves a file behind. That file is the thing you approve, and it's still there next month when you're wondering why the code looks like that.

## The loop

```
Setup (once)         /create-prd or /create-rules  →  CLAUDE.md

Per feature          /prime                                  understand the codebase
                     /plan-feature      → plans/*.md         🧑 you read and approve
                     /execute                                fresh context, plan only
                     /validate + /code-review → reviews/*.md 🧑 you triage findings
                     /commit  →  /deploy                     🧑 you confirm the ship

Periodically         /execution-report  →  /system-review    🧑 you approve the edits
                                                              the system fixes itself
```

🧑 marks the four places a human decides. Everything else is automatic.

Underneath, always on: hooks that orient you at session start, block writes to `.env`, auto-format edits, and refuse to end a turn while lint or tests are red.

## Four ideas worth stealing even if you build your own

**The document is the gate.** Approving in chat leaves no record. Approving a file leaves one you can re-read, diff, and hand to someone else.

**The reviewer never sees the plan.** Show it the requirements and the diff, nothing else. A reviewer that read the plan grades against the plan. You want one that grades against reality.

**Plan and build in separate contexts.** A model that just spent forty turns exploring your codebase carries every dead end into the build. Hand execution a clean slate and one good plan.

**Automation can draft, but never decide.** Human gates should be decision points, not chores. If a step needs no judgment, automate it. If it needs judgment, don't.

The full reasoning for each is in [DECISIONS.md](DECISIONS.md).

## Read this first

**[docs/system-map.md](docs/system-map.md)** is the real content: the loop diagram, a table mapping every component to where it came from and why that source, the design principles, and the list of things I deliberately chose not to build.

## What's actually in this repo

This repo has the architecture and the parts I wrote. It does **not** include the components I adapted from other people's repos.

Most of those repos are public but have no license file, which under default copyright means all rights reserved. I can tell you exactly where each piece lives and what I changed. I can't hand you copies.

So instead there's **[docs/ASSEMBLY.md](docs/ASSEMBLY.md)**: a build sheet listing every missing component, its source repo and file, that repo's license, and what I changed. If you want the working pack, that's how you assemble it.

Included here:

```
docs/
  system-map.md    The architecture. Start here.
  ASSEMBLY.md      Where the rest comes from
DECISIONS.md       Why it's built this way
ai-layer/
  .agents/         The artifact folders + the convention for what goes where
  .claude/
    skills/deploy/ The deploy skill (written from scratch)
    hooks/hooks_config.json
    settings.json
  .mcp.json.example
```

## Credit

The components I adapted come from [Cole Medin](https://github.com/coleam00)'s repos and [Wirasm/prp](https://github.com/Wirasm/prp). `docs/ASSEMBLY.md` credits each one by file. The synthesis, the decisions, and the pieces listed above are mine.

## License

MIT, for the contents of this repo. See [LICENSE](LICENSE).

Anything you assemble from `ASSEMBLY.md` is covered by its own source's terms, which are not MIT. Check before you copy.
