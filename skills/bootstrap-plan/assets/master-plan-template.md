# Master Plan Sheet

Fill every section. Use Opus to review and lock. Do not start building until Opus signs off.

---

## 1. Function of the app

[One paragraph. What does this app do? Who is it for? What problem does it solve?]

---

## 2. Schema

[Every table. Every field. Every type. Every relationship. No exceptions.]

```
TableName
  id            integer     primary key, auto-increment
  field_name    string      required/optional
  other_field   boolean     default false
  related_id    integer     foreign key → OtherTable.id
  created_at    timestamp   auto-generated
```

Relationships:
- [Table A] has many [Table B] (1:N)
- [Table B] belongs to [Table A] (N:1)
- [Table A] has many [Table C] through [JoinTable] (N:M)

---

## 3. Technical stack

```
Frontend:    TypeScript + Next.js
Backend:     Hasura (GraphQL, auto-generated from schema)
Database:    Turso (SQLite, edge, free)
Deployment:  Vercel via GitHub
```

Do not deviate from this stack under any circumstances.

---

## 4. User flows

[3 sentences max per user type. Start to finish.]

**[User type 1]:**
[Flow]

**[User type 2]:**
[Flow]

---

## 5. Views and components

[For each screen: name it, list components, list the schema data each component needs.]

**View: [Screen name]**
- Component: [Name] — data: [schema fields]
- Component: [Name] — data: [schema fields]

**View: [Screen name]**
- Component: [Name] — data: [schema fields]

---

## 6. Features in order (4–5 max)

[Build in this order. Do not add features. Do not skip ahead. Start with auth if users exist.]

1. [Feature 1 — authentication / user signup and login]
2. [Feature 2]
3. [Feature 3]
4. [Feature 4]
5. [Feature 5]

---

## 7. Not building yet

[Everything out of scope for this version. Be specific. Vague scope = scope creep.]

- [Out of scope item]
- [Out of scope item]

---

## Tests — done means ALL of these are true

[Define success before building. Claude builds until every outcome passes.]

1. [Outcome 1]
2. [Outcome 2]
3. [Outcome 3]
4. [Outcome 4]
5. [Outcome 5]
