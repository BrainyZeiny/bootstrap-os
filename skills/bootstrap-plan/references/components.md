# Components

Components are schema for the frontend. Just as schema defines what data exists, components define
how that data is displayed.

## What a component is

The smallest reusable piece of UI that has exactly one job. A button. A card. A form. A navigation
bar. A user avatar. Each component has:

- **A name** — what you call it (PostCard, UserAvatar, BookingForm)
- **A job** — what it does (displays a post, shows a user photo, collects booking details)
- **Inputs** — the data it receives from the schema (title, body, author_name, created_at)

Components do not own data. They do not store data. They display data that comes from the schema
through the backend.

## Views vs components

**View** = a full screen. Made of components stacked together.  
**Component** = a single reusable piece inside a view.

Examples:
- Instagram feed = a View containing many PostCard components stacked vertically
- Airbnb listing = a View containing PhotoGallery + ListingInfo + BookingForm + Reviews + Map

## Designing components from schema

Schema first. Components second. If a field is not in the schema, you cannot display it in a
component.

**Process:**
1. Take a screen from the user flows
2. What data does this screen need to display?
3. Where does that data come from in the schema?
4. What are the distinct visual units on this screen?
5. Name each unit. List the schema fields it needs.

**Example — blog post page:**

```
View: PostDetail
  Component: PostHeader
    data: Posts.title, Posts.created_at, Users.name (via author_id)
  Component: PostBody
    data: Posts.body
  Component: AuthorCard
    data: Users.name, Users.email, Users.created_at
  Component: BackButton
    data: none (navigation only)
```

## The screenshot shortcut

Show Claude a screenshot of the UI you want. Claude reads images extremely well. A screenshot of
a reference app or a rough sketch produces more accurate components than any text description.

In your plan, write: "See attached screenshot for reference layout" and attach the image when
building.

## Components in the Master Plan Sheet

For each view in section 5 (Views and components), list:
- The view name
- Each component inside it
- The schema fields each component needs

This tells Claude exactly what to build and prevents it from inventing data that does not exist
in the schema.
