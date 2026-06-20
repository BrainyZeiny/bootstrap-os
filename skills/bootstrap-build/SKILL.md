---
name: bootstrap-build
version: 1.0.0
description: "Executes a locked Master Plan Sheet as a closed-loop TDD build mission. Use when the user says 'build this', 'implement the plan', 'start building', 'build until the tests pass', 'don't stop until it works', or hands over a completed plan from /bootstrap-plan. Requires a locked Master Plan Sheet — if one doesn't exist, run /bootstrap-plan first. Sets up TDD test outcomes from the plan, launches a closed-loop build mission where Claude builds, tests, checks the database, debugs if broken, and loops without stopping until every outcome is true. The user sets it running and walks away. Trigger also when the user wants to add a single new feature to an existing app — scope it to that feature and define done before starting."
---

# /bootstrap-build

Executes a locked plan as a mission. Claude builds, tests, and debugs in a closed loop until every
defined outcome is true. The user does not need to intervene mid-task.

## Before starting

**Require a locked Master Plan Sheet.** If the user does not have one, send them to `/bootstrap-plan`
first. Do not start building from a vague description. A locked plan is non-negotiable.

Check:
- [ ] Schema is defined (all tables, fields, types, relationships)
- [ ] Stack is locked (TypeScript + Next.js / Hasura / Turso / Vercel)
- [ ] Features are ordered (4–5 max)
- [ ] Test outcomes are written ("done means all of these are true")

If any are missing, stop and fill them in before proceeding.

## Step 1 — Ask upfront questions

Before building a single line of code, ask Claude:

```
Read the Master Plan Sheet above. Before starting, tell me every question you need answered
upfront so you don't have to stop and ask me mid-build.
```

Answer all questions. Then proceed.

## Step 2 — Confirm the test outcomes

Restate the test outcomes from the plan. These are the definition of done. If they are not in the
plan, write them now before building.

Example format:
```
Done means ALL of these are true:
1. User can sign up and receives a confirmation
2. User record exists in the Turso database after signup
3. User can log back in with the same credentials
4. User sees their dashboard after login
5. User can create a post and it appears in the feed
```

## Step 3 — Launch the mission

Use this mission prompt (fill in the blanks):

```
[Paste the full Master Plan Sheet here]

Task: [Describe exactly what to build in this session — one feature or the full app]

Build it. Test it. Check the database. If anything is broken, add console.log statements to
identify the exact problem, fix it, and test again. Do not stop and ask me for permission.
Do not stop when you think it's done. Stop only when every one of these outcomes is true:

1. [Outcome 1]
2. [Outcome 2]
3. [Outcome 3]
4. [Outcome 4]
5. [Outcome 5]
```

Send this. Walk away. Come back when Claude reports all outcomes passing.

## Step 4 — If Claude stops early

Claude sometimes stops mid-task and asks what to do next. If it does, send:

```
Do not stop. Keep going until all test outcomes are true. If something is broken, debug it
using console.log statements, fix it, and continue. I will not respond until you tell me
all outcomes are passing.
```

## Step 5 — When outcomes pass

All outcomes are true. The feature is done.

Before pushing to GitHub:
- Run the app on localhost and test the flow manually
- Check that no existing features broke
- Confirm the database contains the right data

Then push:
```bash
git add .
git commit -m "feat: [feature name]"
git push origin main
```

Vercel deploys automatically. Check the production URL.

## Building the next feature

Repeat from Step 1 for the next feature in the plan. Build one feature at a time. Do not start
feature 3 until feature 2 is pushed and working in production.

## If something breaks badly

Stop the build mission and run `/bootstrap-debug`. Get clean logs first, identify the exact
problem, then return to `/bootstrap-build`.

See `references/long-tasks-tdd.md` for the theory behind this approach.
