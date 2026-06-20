---
name: bootstrap-setup
version: 1.0.0
description: "Sets up a machine and the BootstrapOS workspace from scratch for full-stack TypeScript development. Use when the user says 'set me up', 'get my machine ready', 'I just cloned this and don't know what to do', 'follow setup', 'connect GitHub', 'install everything', 'first time using BootstrapOS', or any variant of getting started. Detects Mac vs Windows, installs and verifies every dependency (Homebrew/WSL2, Node+npm, TypeScript, Git, Cursor, Claude Code CLI, GitHub SSH), connects GitHub, explains localhost vs production, and ends with Claude Code open and the workspace ready to build. Trigger even if the user only says they are new or confused."
---

# /bootstrap-setup

Gets your machine and workspace fully configured from nothing. Every dependency installed, verified,
and connected. When this skill completes, you are ready to run `/bootstrap-plan`.

## Step 1 — Detect OS

Ask the user which OS they are on if not already known:
- Mac → follow `references/mac-setup.md`
- Windows → follow `references/windows-setup.md` (WSL2 first, expect one restart)

## Step 2 — Install dependencies

Work through every dependency in order. After each one, **verify with its version command before
moving on**. Do not skip. Do not assume it worked.

See the relevant reference file for the exact install commands and verification steps.

Mac order: Homebrew → Node + npm → TypeScript → Git → Cursor → GitHub SSH → Claude Code CLI  
Windows order: WSL2 + Ubuntu (restart) → Node + npm → TypeScript → Git → Cursor → GitHub SSH → Claude Code CLI

If any step fails, diagnose and fix it before continuing. Do not move on with a broken dependency.

## Step 3 — Clone BootstrapOS (if not already done)

```bash
git clone git@github.com:BrainyZeiny/bootstrap-os.git
cd bootstrap-os
```

Open Claude Code and point it at the `bootstrap-os` folder.

## Step 4 — Explain the workspace

Walk the user through what they are looking at:

- **CLAUDE.md** — master brain, Claude reads this every session, locks the stack rules
- **knowledge/** — course content, pull the repo to get new modules
- **reference/master-plan-sheet.md** — the plan template, used by `/bootstrap-plan`
- **skills/** — the four skills: `/bootstrap-setup` (here), `/bootstrap-plan`, `/bootstrap-build`, `/bootstrap-debug`

## Step 5 — Explain Claude modes

Three modes exist. Only one matters for this course:
- Chat: Q&A. Not for building.
- **Claude Code**: full file system, runs commands, builds autonomously. Use this for everything.
- Cowork: desktop automation. Not needed here.

## Step 6 — Connect GitHub

See `references/github-connect.md` for the full flow. Summary:
1. Create a GitHub account if the user does not have one
2. Generate SSH key (inside WSL on Windows)
3. Add SSH key to GitHub account settings
4. Verify connection: `ssh -T git@github.com`

## Step 7 — Explain localhost vs production

- **Localhost** (`localhost:3000`): private, your machine only, `npm run dev`, safe to break things
- **Production** (Vercel URL): live on the internet, real users, real data, auto-deploys on every push to `main`
- **Rule**: always build and test on localhost first; push to `main` only when tested

## Done

When the user has:
- Every version command passing
- GitHub SSH key connected
- The `bootstrap-os` workspace open in Claude Code

Tell them to type `/bootstrap-plan` to plan their first app. They are ready.
