---
name: bootstrap-plan
version: 1.0.0
description: "Turns any app idea into a locked Master Plan Sheet using schema-first design. Use before building anything — whenever the user says 'plan my app', 'how should I build X', 'spec this out', 'design a plan', 'I want to make an app that...', 'what do I build first', or any variant of wanting to go from idea to structure. Also trigger when the user tries to start building without a plan — do not let them skip this. Covers the three layers (frontend/backend/database), schema design (tables, fields, types, relationships), views and components, locks the TypeScript + Next.js + Hasura + Turso + Vercel stack, fills the 7-section plan template, and recommends an Opus review pass before building. Output is a completed Master Plan Sheet ready for /bootstrap-build."
---

# /bootstrap-plan

Takes an app idea and produces a locked Master Plan Sheet. This document is what `/bootstrap-build`
consumes. Do not build before the plan is locked.

## Step 1 — Understand the app

Ask the user to describe their app in one paragraph if they have not already. What does it do?
Who is it for? What is the core problem it solves?

## Step 2 — Teach and apply the three layers

Before planning the schema, make sure the user understands the three layers. See
`references/three-layers.md`. Apply them to their specific app:

- What is the frontend doing? What does the user see and interact with?
- What is the backend doing? What decisions and logic need to happen?
- What does the database need to remember permanently?

## Step 3 — Design the schema first

Schema before code. Schema before components. Schema before everything.

See `references/schema.md` for the full schema design process.

Work through with the user:
1. What are the entities (tables) in this app?
2. For each table: what fields does it need? What type is each field (string/integer/boolean/timestamp)?
3. What are the relationships? (1:1, 1:N, N:M) Where do foreign keys go?

Write the schema explicitly. Do not move on until it is complete and the user has reviewed it.

## Step 4 — Define views and components

Schema is done. Now design the frontend from the schema.

See `references/components.md`.

For each screen (view):
- What is this screen called?
- What components does it contain?
- What data (from which schema fields) does each component display?

Ask the user for screenshots or sketches of any UI they have in mind. Claude reads images well.

## Step 5 — Lock the stack

The stack is non-negotiable. See `references/the-stack.md` for why.

Add this block to the plan:
```
Technical stack:
  Frontend:    TypeScript + Next.js
  Backend:     Hasura (GraphQL, auto-generated from schema)
  Database:    Turso (SQLite, edge, free)
  Deployment:  Vercel via GitHub
```

If the user asks to use a different stack, explain why this one exists and decline to deviate.

## Step 6 — Fill the Master Plan Sheet

Open `assets/master-plan-template.md` (or `reference/master-plan-sheet.md` from the repo root).
Fill every section:

1. **Function** — one paragraph
2. **Schema** — all tables, fields, types, relationships
3. **Technical stack** — always the locked stack above
4. **User flows** — 3 sentences max per user type
5. **Views and components** — per screen: components + data inputs
6. **Features in order** — 4 to 5 max, prioritized, starting with auth if the app has users
7. **Not building yet** — explicit out of scope, be specific
8. **Tests (done means ALL true)** — define success outcomes before building

## Step 7 — Recommend an Opus review

The plan should be reviewed with Opus (the most powerful model) before building.

Tell the user:
```
Before we hand this to /bootstrap-build, switch to Opus and paste the plan with this prompt:

"Review this Master Plan Sheet. Poke holes. Find gaps. Identify anything that will break
when we try to build it. Be ruthless. Once you are satisfied, lock it and tell me it's ready."
```

Once Opus signs off, the plan is locked. It does not change mid-build.

## Step 8 — Hand off

Tell the user: "Your plan is locked. Run `/bootstrap-build` when you are ready to start building."

Output the completed Master Plan Sheet clearly so the user can copy it.
