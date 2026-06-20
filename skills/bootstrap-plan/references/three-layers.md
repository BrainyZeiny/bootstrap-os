# The Three Layers

Every app ever built — Instagram, Uber, Slack, your bank's website — runs on exactly three layers.

## Layer 1 — Frontend (shows)

What the user sees. Buttons, pages, forms, menus. The frontend has one job: show things to the user
and collect their input. It has no memory. It has no logic of its own. It sends questions to the
backend and displays answers it receives.

## Layer 2 — Backend (thinks)

Where all the decisions happen. The backend receives requests from the frontend, applies business
logic, checks permissions, queries the database, and sends a response back. Like a waiter taking
your order to the kitchen — you never see the kitchen, but without it nothing works.

## Layer 3 — Database (remembers)

Every piece of data that needs to survive after you close the app lives here. Your username,
messages, photos, order history. The backend is smart but stateless — it forgets everything the
moment a request ends. The database makes information permanent.

## The full flow

```
User taps button
      |
Frontend sends HTTP request
      |
Backend receives request
  → applies business logic
  → checks permissions
  → queries database
  → gets data
      |
Backend sends response
      |
Frontend updates the screen
```

## Why this matters when planning

When planning an app, identify each layer explicitly:

- **Frontend:** what does the user see? What can they interact with? What screens exist?
- **Backend:** what decisions does the app make? What validations? What calculations?
- **Database:** what data must be stored permanently? What data is only needed for one request?

Most vibe coders get stuck because they ask Claude to do something in the wrong layer. Claude will
try to make it work — and it will build something that kind of works for five minutes and then falls
apart completely.

Know which layer you are working in before you prompt. Put the logic where it belongs.

## Quick reference

| Layer | Job | Technology in our stack |
|---|---|---|
| Frontend | Shows | TypeScript + Next.js |
| Backend | Thinks | Hasura + GraphQL |
| Database | Remembers | Turso (SQLite) |
