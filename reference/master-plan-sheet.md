# Master Plan Sheet

Fill every section before running `/bootstrap-build`. Use Opus to review and stress-test the plan
before locking it. Once locked, do not change it mid-build.

---

## 1. Function of the app

[One paragraph. What does this app do? Who is it for? What problem does it solve?]

---

## 2. Schema

[Every table. Every field. Every type. Every relationship.]

**Tables:**

```
TableName
  field_name    type (string | integer | boolean | timestamp)   [required/optional]
  ...
  foreign_key   references OtherTable.id
```

**Relationships:**
- [e.g. User has many Posts (1:N)]
- [e.g. Post belongs to User (N:1)]
- [e.g. Student has many Activities through Enrollments (N:M)]

---

## 3. Technical stack

```
Frontend:    TypeScript + Next.js
Backend:     Hasura (GraphQL, auto-generated from schema)
Database:    Turso (SQLite, edge, free)
Deployment:  Vercel via GitHub
```

Do not deviate.

---

## 4. User flows

[3 sentences max per user type. What does each type of user do, from start to finish?]

**User type 1 — [name]:**
[Flow]

**User type 2 — [name]:**
[Flow]

---

## 5. Views and components

[For each screen: what is it called, what components does it contain, what data does each
component need from the schema?]

**View: [Screen name]**
- Component: [Name] — data: [fields from schema]
- Component: [Name] — data: [fields from schema]

---

## 6. Features in order (4–5 max)

Build these in this order. Do not add features. Do not skip ahead.

1. [Feature 1 — always start with auth if the app has users]
2. [Feature 2]
3. [Feature 3]
4. [Feature 4]
5. [Feature 5]

---

## 7. Not building yet

[Everything explicitly out of scope for this version. Be specific.]

- [Out of scope item]
- [Out of scope item]

---

## Tests — done means ALL of these are true

[Define success before building. Claude builds until every outcome is true.]

1. [Outcome 1 — e.g. User can sign up and log in]
2. [Outcome 2 — e.g. User record exists in the database after signup]
3. [Outcome 3 — e.g. User can create a post and it appears in the feed]
4. [Outcome 4]
5. [Outcome 5]
