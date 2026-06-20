# Schema Design

Schema is the blueprint of your data. Design it before you write a single prompt. Before you build
a single feature. Before you touch Claude to write code.

Get the schema right and Claude never loses the thread.
Get it wrong and every feature breaks the ones before it.

## The building blocks

**Tables** — distinct entities in your app. Examples: Users, Posts, Orders, Products, Comments.

**Fields (columns)** — properties of each entity. Every field has a type:
- `string` — text of any length
- `integer` — whole numbers (counts, IDs, quantities)
- `boolean` — true or false only
- `timestamp` — date and time

**Rows** — individual records. One row = one user, one post, one order.

**Primary key** — every table needs one. Usually `id integer` (auto-incremented). Uniquely
identifies each row.

**Foreign key** — a field that references the primary key of another table. This is how
relationships work.

## Designing a schema

Ask for each entity:
1. What data do we need to store about this thing?
2. What type is each piece of data?
3. Is this field required or optional?
4. Does this entity relate to any other entity?

## The four types of relationships

**1:1 (one-to-one)**
One record in table A matches exactly one record in table B.
Example: User has one Profile. Profile belongs to one User.
Implementation: add `user_id` foreign key to the Profile table.

**1:N (one-to-many)**
One record in table A matches many records in table B.
Example: User has many Posts. Post belongs to one User.
Implementation: add `author_id` foreign key to the Posts table pointing to Users.id.

**N:M (many-to-many)**
Many records in A match many records in B.
Example: Student can enroll in many Activities. Activity can have many Students.
Implementation: create a join table (Enrollments) with `student_id` and `activity_id`.

## Example — blog schema

```
Users
  id           integer     primary key, auto-increment
  name         string      required
  email        string      required, unique
  password     string      required (store hashed, never plain text)
  created_at   timestamp   auto-generated

Posts
  id           integer     primary key, auto-increment
  title        string      required
  body         string      required
  published    boolean     default false
  created_at   timestamp   auto-generated
  author_id    integer     foreign key → Users.id, required

Relationships:
  User has many Posts (1:N)
  Post belongs to User (N:1)
```

## Schema in the Master Plan Sheet

Write the schema exactly like the example above. Every table. Every field. Every type. Every
foreign key. Every relationship stated explicitly.

Give this schema to Claude at the start of every build session. Claude cannot build the right thing
if it does not know what the data looks like.

## The one rule

**Schema first. Always.**

If a feature requires data that is not in the schema, stop and update the schema before building
the feature. Never build a feature and add schema fields afterward — the data will not exist for
the feature to use.
