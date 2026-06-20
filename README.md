# BootstrapOS

The workspace that ships with the **BootstrapOS** course — a complete environment for building
production-ready software with Claude Code, even if you have never written a line of code before.

RocketDevs hit $9.3M ARR. Hivemind hit $3.4M ARR in under six months. Both were built on the same
fundamental system you are about to clone. Two companies, two paths, one shared engineering
foundation. This workspace is that foundation, packaged so you can pull it into any project and
start building the right way from day one.

## What's inside

```
bootstrap-os/
├── CLAUDE.md                         # master brain — Claude reads this every session
├── knowledge/                        # course content (Module 1 & 2)
│   ├── module-01-vibe-code.md        # three layers, schema, plans, components, stack, debug, TDD
│   └── module-02-setup.md            # machine setup, workspace structure, GitHub, localhost vs prod
├── reference/
│   └── master-plan-sheet.md          # the 7-section plan template
└── skills/                           # Claude Code skills — fire with /slash-commands
    ├── bootstrap-setup/              # /bootstrap-setup  — set up your machine and workspace
    ├── bootstrap-plan/               # /bootstrap-plan   — plan any app the right way
    ├── bootstrap-build/              # /bootstrap-build  — closed-loop TDD build missions
    └── bootstrap-debug/              # /bootstrap-debug  — logs-first debugging
```

## Quick start

```bash
git clone git@github.com:BrainyZeiny/bootstrap-os.git
cd bootstrap-os
```

Open **Claude Code** (the command-line mode inside the Claude desktop app), point it at this folder,
and type `/bootstrap-setup`. Claude will walk you through getting everything installed and connected.

## The four skills

| Skill | When to use |
|---|---|
| `/bootstrap-setup` | First time opening this workspace, setting up your machine, connecting GitHub |
| `/bootstrap-plan` | Before building anything — turns your idea into a locked Master Plan Sheet |
| `/bootstrap-build` | Executing a locked plan — closed-loop TDD build that doesn't stop until tests pass |
| `/bootstrap-debug` | Something is broken — adds logs first, never guesses |

## The stack (non-negotiable)

**TypeScript + Next.js** — frontend  
**Hasura** — GraphQL backend auto-generated from your schema  
**Turso** — edge SQLite database, free tier, no credit card  
**Vercel** — GitHub-connected deployment, free tier  

Total infrastructure cost before revenue: **~$1/month** (the domain).

## Modules covered

**Module 1 — Vibe Code: Zero to Hero** covers the concepts: the three layers every app is built on,
schema-first design, planning with Opus before building with Sonnet, components, the stack, logs-first
debugging, and closed-loop TDD missions.

**Module 2 — How to Set Up BootstrapOS** covers the setup: getting Claude Code running on Mac or
Windows, installing every dependency, connecting GitHub, understanding localhost vs production, and
cloning this workspace.

## Staying current

```bash
git pull
```

New modules and skills are added here as the course grows. Pull to get them.

## License

MIT — clone it, use it, build on it.
