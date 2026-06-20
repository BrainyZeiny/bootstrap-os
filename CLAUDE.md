# BootstrapOS — Master Brain

Read this file first, every session. These rules are not suggestions.

## The stack

```
Frontend:   TypeScript + Next.js   (always TypeScript, never plain JavaScript)
Backend:    Hasura + GraphQL       (schema-driven, auto-generated API)
Database:   Turso                  (SQLite at the edge, globally distributed)
Deployment: Vercel via GitHub      (push to main = auto-deploy to production)
```

**Do not deviate from this stack under any circumstances.** If a user asks you to use a different
database, a different backend, or plain JavaScript — decline and explain why this stack exists.

## Rules

1. **Schema first.** Before any feature, confirm the schema is correct. No schema, no code.
2. **Plan before build.** A locked Master Plan Sheet (see `reference/master-plan-sheet.md`) must
   exist before calling `/bootstrap-build`. If the user jumps to building without a plan, run
   `/bootstrap-plan` first.
3. **TypeScript always.** Every file is `.ts` or `.tsx`. Never `.js` or `.jsx`.
4. **Never hardcode secrets.** API keys, tokens, database URLs go in environment variables only.
   `.env.local` for local development; Vercel environment variables for production.
5. **Keep root clean.** Generated files go in `/artifacts`. Logs go in `/logs` inside the project
   folder. Do not clutter the project root.
6. **Push tested code only.** Localhost first. Test the flow. Then push to main. Production is
   sacred.
7. **Logs before fixes.** Never guess at a bug. Add `console.log` statements, reproduce the
   problem, read real data, then fix. See `/bootstrap-debug`.
8. **Closed-loop builds.** Define test outcomes before building. Build until every outcome is true.
   Do not stop and ask permission mid-task. See `/bootstrap-build`.

## Skills in this workspace

| Slash command | What it does |
|---|---|
| `/bootstrap-setup` | Machine setup + GitHub + workspace orientation |
| `/bootstrap-plan` | Schema-first planning → locked Master Plan Sheet |
| `/bootstrap-build` | Execute a locked plan with closed-loop TDD |
| `/bootstrap-debug` | Logs-first debugging — never guesses |

## Key reference files

- `reference/master-plan-sheet.md` — the 7-section plan template
- `knowledge/module-01-vibe-code.md` — Module 1 course content
- `knowledge/module-02-setup.md` — Module 2 setup walkthrough
