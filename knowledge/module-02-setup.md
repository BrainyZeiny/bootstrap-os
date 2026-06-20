# Module 2 — How to Set Up BootstrapOS

Everything in Module 1 was concepts. Now you build. But before you write a single line of code you
need your environment set up correctly. Most founders skip this and spend days debugging problems
that were never about their code. They were about their setup.

By the end of this module you will have Claude Code open, the BootstrapOS workspace cloned, GitHub
connected, and your entire stack ready to build anything.

---

## Step 1 — Install Claude

Go to claude.ai. Download for Mac or Windows. Install and open it.

**The three Claude modes:**
- **Chat** — question and answer. Not for building.
- **Claude Code** — full access to your file system. Reads files, creates files, runs commands,
  pushes to GitHub, builds autonomously. This is the mode you use for everything in this course.
- **Cowork** — desktop task automation. Not needed for this course.

All course work happens in **Claude Code**.

---

## Step 2 — Set Up Your Machine

Open Claude Code. Point it at a folder on your machine. Then follow the relevant setup guide below.

### Mac Setup

Prompt Claude Code:
```
I need to set up my Mac for full-stack TypeScript development with Next.js, Hasura, and Turso.
Follow skills/bootstrap-setup/references/mac-setup.md exactly. Install and verify each dependency
before moving to the next. Do not stop until everything is installed and verified.
```

Or run `/bootstrap-setup` and let the skill detect your OS and run the right steps.

Dependencies in order:
1. **Homebrew** (Mac package manager) — verify: `brew --version`
2. **Node.js + npm** — verify: `node --version` and `npm --version`
3. **TypeScript** (global) — verify: `tsc --version`
4. **Git** — verify: `git --version`
5. **Cursor** (code editor, AI-first) — download from cursor.sh
6. **GitHub SSH key** — generate key, add to GitHub account
7. **Claude Code CLI** — verify: `claude --version`

Do not move on until every version command succeeds.

### Windows Setup

Windows requires WSL2 (Windows Subsystem for Linux) before anything else. This lets you run a real
Linux environment on Windows. **Expect one Windows restart.**

Prompt Claude Code:
```
I need to set up my Windows machine for full-stack TypeScript development with Next.js, Hasura,
and Turso. Follow skills/bootstrap-setup/references/windows-setup.md exactly. Start with WSL2.
Do not stop until everything is installed and verified.
```

Dependencies in order (all inside WSL2 after step 1):
1. **WSL2 + Ubuntu** — verify: `wsl --version` (requires Windows restart mid-setup)
2. **Node.js + npm** (inside WSL) — verify: `node --version` and `npm --version`
3. **TypeScript** (inside WSL, global) — verify: `tsc --version`
4. **Git** (inside WSL) — verify: `git --version`
5. **Cursor** (Windows native app, auto-connects to WSL) — download from cursor.sh
6. **GitHub SSH key** (inside WSL) — generate key, add to GitHub account
7. **Claude Code CLI** (inside WSL) — verify: `claude --version`

Cursor runs as a Windows application but uses your WSL environment automatically.

---

## Step 3 — Clone BootstrapOS

You need a GitHub account. Create one at github.com if you do not have one.

```bash
git clone git@github.com:BrainyZeiny/bootstrap-os.git
cd bootstrap-os
```

Open Claude Code and point it at the `bootstrap-os` folder. The CLAUDE.md file loads automatically
and Claude reads the stack rules and skill list for every session.

---

## Step 4 — The Workspace Structure

```
bootstrap-os/
├── CLAUDE.md                  # master brain — Claude reads this every session
├── knowledge/                 # course content — new modules added here as course grows
│   ├── module-01-vibe-code.md
│   └── module-02-setup.md
├── reference/
│   └── master-plan-sheet.md   # the plan template
└── skills/                    # the four Claude Code skills
    ├── bootstrap-setup/       # /bootstrap-setup
    ├── bootstrap-plan/        # /bootstrap-plan
    ├── bootstrap-build/       # /bootstrap-build
    └── bootstrap-debug/       # /bootstrap-debug
```

**CLAUDE.md** is the master brain. It locks the stack rules (always TypeScript, always Hasura,
always Turso, always Vercel). Claude reads it at the start of every session. Do not delete it.
Do not change the stack rules without understanding why they exist.

**knowledge/** contains the course modules as readable reference files. Pull the repo to get new
modules as they are added.

**skills/** contains the four executable skills. `/bootstrap-setup` is how you got here. The others
fire when you start building.

---

## Step 5 — Connect GitHub

Every project you build connects to GitHub. GitHub is the source of truth for your code and the
trigger for Vercel deployments.

```bash
# Inside your new project folder (not inside bootstrap-os)
git init
git add .
git commit -m "initial commit"
```

Create a new repository on github.com, then:
```bash
git remote add origin git@github.com:YOUR_USERNAME/YOUR_PROJECT.git
git push -u origin main
```

Connect the repo to Vercel at vercel.com. Sign in with GitHub, select the repo, deploy. From this
point forward, every push to `main` triggers an automatic production deployment.

**Rule:** Only push to `main` when you have tested the code on localhost. Production is sacred.

---

## Step 6 — Localhost vs Production

**Localhost (`localhost:3000`):**
- Your machine only. No one else can see it.
- Run with `npm run dev`
- Safe to break things. Changes appear instantly in the browser when you save a file.
- This is where you build and test.

**Production (your Vercel URL or custom domain):**
- Live on the internet. Real users. Real data.
- Every push to `main` auto-deploys here via Vercel.
- Never push something you have not tested on localhost.

**The workflow:**
Build locally → test locally → push to GitHub → Vercel deploys to production automatically.

That pipeline is the whole game.

---

## Step 7 — Start Building

Once your machine is set up and GitHub is connected:

1. Open Claude Code inside this workspace or inside a new project folder
2. Type `/bootstrap-plan` to plan your first app
3. Review and lock the plan
4. Type `/bootstrap-build` to start building

If anything breaks at any point, type `/bootstrap-debug`.

You are ready.
