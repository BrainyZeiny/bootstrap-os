# Module 1 — Vibe Code: Zero to Hero

The fundamentals you need to build production-ready software with Claude Code. These are not optional.
Skipping any one of them is what puts vibe coders into the wall.

---

## Lesson 1 — The Three Layers

Every app ever built runs on exactly three layers. Not four. Not two. Three.

**Layer 1 — Frontend (shows)**
What you see. Buttons, pages, forms, menus. Collects user input, displays results. Has no memory.
Has no logic of its own. It asks questions and displays answers.

**Layer 2 — Backend (thinks)**
Where all decisions happen. Receives requests from the frontend. Applies business logic. Checks
permissions. Queries the database. Sends a response back. Like a waiter taking your order to the
kitchen and bringing back the food. You never see the kitchen. But without it, nothing works.

**Layer 3 — Database (remembers)**
Every piece of data that needs to survive after you close the app lives here. The backend is smart
but stateless — it forgets everything the moment a request is done. The database is what makes
information permanent.

**The flow:**
User taps button → frontend sends request → backend receives it → backend queries database → backend
sends response → frontend updates the screen.

That is every app. Instagram, Uber, Slack, your bank's website. Same three layers.

**Why this matters for vibe coding:**
Most vibe coders who get stuck are stuck because they are asking Claude to do something in the wrong
layer. Claude will try to make it work — and will build something that kind of works for five minutes
and then falls apart. Know which layer you are working in before you prompt.

**The one rule:** Frontend shows. Backend thinks. Database remembers.

---

## Lesson 2 — Schema

If there is one concept that separates vibe coders who ship from those who get stuck, it is this.

**What a schema is:**
The blueprint of your data. Before you write a single prompt, before you build a single feature, you
need to know what data your app is going to store and how it is structured. That is your schema.

Build without a schema and you are building walls without a foundation. Everything that comes after
will fight you.

**The building blocks:**

- **Tables** — distinct entities (Users, Posts, Orders, Products)
- **Fields (columns)** — properties of each entity
- **Types** — every field is one of four things:
  - `string` — text
  - `integer` — whole numbers
  - `boolean` — true or false
  - `timestamp` — date and time
- **Rows** — individual records

**Example — a blog:**

```
Users
  id          integer     (auto-generated primary key)
  name        string
  email       string
  password    string
  created_at  timestamp

Posts
  id          integer
  title       string
  body        string
  published   boolean
  created_at  timestamp
  author_id   integer     (references Users.id)
```

**Relationships:**
Data does not exist in isolation. Tables connect to each other.

- **1:1** — one record in table A matches exactly one record in table B
- **1:N** — one record in table A matches many records in table B (User has many Posts)
- **N:M** — many records in A match many records in B; requires a join table
  (Student has many Activities through Enrollments)

Get the schema right before touching Claude. Give Claude the schema in every plan. Claude never
loses the thread when it has the schema. Claude always loses the thread when it does not.

---

## Lesson 3 — Plans (How the Creators of Claude Write Theirs)

Claude has no memory between sessions. The plan is your external memory. Without it, every new
session starts from zero and Claude reinvents everything inconsistently.

**The six-section plan:**

1. Function of the app
2. Schema (tables, fields, types, relationships)
3. Technical stack
4. User flows
5. Views and components + 4–5 prioritized features
6. Explicit out of scope
7. Test outcomes (done means ALL of these are true)

Use the template at `reference/master-plan-sheet.md`.

**The Opus/Sonnet split:**
Write the plan with Opus. Let Opus stress-test it, poke holes, find gaps. Lock it. Then give it to
Sonnet (Claude Code) to build. Sonnet executes. Opus thinks. Do not mix the roles.

**The rule:** Once locked, the plan does not change mid-build. If the scope changes, stop, update
the plan with Opus, re-lock, then continue.

---

## Lesson 4 — Skills

Prompts are temporary. Skills are permanent.

Every time you prompt Claude from scratch, you are rebuilding context that already existed. Skills
capture that context — the code, the patterns, the workflows — so Claude can reuse them without
re-deriving them.

**Three layers of a skill:**
1. **Description** — what Claude reads to decide whether to fire the skill
2. **Instructions** — a thin playbook (the minimal what-to-do)
3. **Tools** — scripts, API calls, reference files — where the actual leverage is

Most people overbuild instructions and underbuild tools. Flip it. Minimal instructions, deterministic
tools. The tools do the work; the instructions just route Claude to them.

**The principle:**
Every repeated task should become a skill. Skills improve with each refinement. After ten builds,
your `/bootstrap-plan` skill knows your stack, your patterns, your defaults — and Claude never
re-derives them.

---

## Lesson 5 — Components

Components are schema for the frontend.

**What a component is:**
The smallest reusable piece of UI that has a single job. A button, a card, a form, a navigation bar.
Each component has a name, a job, and inputs (data it receives from the schema).

**Views vs components:**
- **View** = a full screen, made of stacked components
- **Component** = a single reusable piece inside a view

Instagram feed = a View made of Post components stacked vertically.
Airbnb listing = a View made of PhotoGallery + ListingInfo + BookingForm + Reviews + Map components.

**The rule:**
Schema first, components second. If a piece of data is not in the schema, it cannot be displayed in
a component. Design the schema, then design the views from the schema.

**The tip:**
Show Claude a screenshot of the UI you want. Claude reads images well. A screenshot produces more
accurate components than any text description.

---

## Lesson 6 — The Only Stack You Will Ever Need

This stack takes you from zero to $10M without touching the foundation.

**TypeScript + Next.js (frontend)**
TypeScript makes your code self-documenting. Every variable has a labeled type. Claude reads types
and never guesses what data looks like. Always TypeScript. Never plain JavaScript.

**Hasura (backend)**
Reads your schema. Auto-generates your entire GraphQL API. One endpoint instead of fifteen. Configure
permissions, don't code them. Every time you add a table, Hasura adds the API for it automatically.
Saves hiring a backend engineer.

**Turso (database)**
SQLite at the edge. Globally distributed. Free tier: 9 billion row reads per month, no credit card
required. Production-ready for effectively zero cost.

**Vercel (deployment)**
Built by the Next.js team. Connect your GitHub repo once. Every push to main auto-deploys. Free tier
includes custom domain, HTTPS, global CDN, and preview deployments.

**Stack instruction for every plan:**
```
We are using TypeScript and Next.js for the frontend. We are using Hasura for the GraphQL backend.
We are using Turso for the database. We are deploying on Vercel via GitHub. Do not deviate from
this stack under any circumstances.
```

---

## Lesson 7 — Cloud Bill Under $10/Month

**Turso:** turso.tech → create free account (no credit card) → create database → copy URL and auth
token. Production database live in five minutes. Cost: $0.

**Hasura:** hasura.io → create Cloud account → new project → add Turso connector → paste URL and
token → Hasura reads your schema → entire GraphQL API live. Every table you create instantly gets
an API. Cost: $0.

**Vercel:** vercel.com → sign up with GitHub → connect your Next.js repo → click deploy → add
Hasura endpoint and auth token as environment variables → frontend live. Cost: $0.

**Domain:** ~$1/month.

**Total before revenue: $1/month.** There is no excuse to spend money on infrastructure before you
have customers.

---

## Lesson 8 — Debugging (Logs Before Fixes)

The wrong way: re-prompt Claude when something breaks. Claude guesses, makes three new problems,
you re-prompt again. The hole gets deeper.

The right way: logs first, always.

**What a log is:**
A snapshot of data at a moment in time. `console.log("label", variable)` prints to the browser
console. It tells you exactly what data Claude was looking at when the bug happened.

**The four-step system:**
1. Add `console.log` statements throughout the relevant flow — before anything else
2. Run the app and reproduce the bug
3. Copy all console output and paste it to Claude
4. Claude fixes based on real data, not guesses

**The better system (autonomous):**
Ask Claude to write logs to a file. Claude Code can read log files directly. This creates a
closed loop: Claude adds logs → runs the app → reads the log file → identifies the exact problem →
fixes it → tests again → repeats until working. You never touch it.

**The canonical debug prompt:**
```
Something is broken in this flow. Before trying to fix anything, add console.log statements
throughout the relevant code to show me what the data looks like at every step. Then tell me
what to do to reproduce the bug so the logs print. Once I give you the logs, use them to
identify the exact problem and fix it. Do not stop until it works.
```

---

## Lesson 9 — Long Tasks (Closed-Loop TDD Missions)

Claude stops too soon. It thinks it is done when it thinks it is done, not when the outcomes are
actually true. The fix is test-driven development: define success before building.

**How it works:**
1. Write the test outcomes in the plan ("done means all of these are true")
2. Give Claude the plan, the task, and the outcomes
3. Claude builds → tests → if broken, adds logs → debugs → fixes → loops until all outcomes are true
4. Claude does not stop until every outcome passes

**Example outcomes for a signup feature:**
1. The form fills in and submits without errors
2. A student record exists in the database after submission
3. The student can log back in with the same credentials
4. The student sees the available activities after logging in
5. The student can sign up for an activity and the record links them to it

**The mission prompt template:**
```
[paste the full Master Plan Sheet]

Task: [describe exactly what to build in this session]

Before starting, tell me any questions you need answered upfront.

Then build, test, check the database, fix anything broken, and loop. Do not stop until these
outcomes are all true:
1. [Outcome 1]
2. [Outcome 2]
3. [Outcome 3]
```

Set it running. Walk away. Come back to a working feature.
