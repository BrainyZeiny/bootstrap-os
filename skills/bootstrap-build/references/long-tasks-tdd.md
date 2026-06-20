# Long Tasks and Closed-Loop TDD

## Why Claude stops too soon

Claude's default mode is to do what you asked and report back. When you say "build the auth
feature," Claude builds something and says "done." But "done" means Claude thinks it is done.
Not that the feature actually works.

The fix is test-driven development: define success before building. Claude builds until the
outcomes are true, not until it thinks it is done.

## What a test outcome is

A test outcome describes a real, verifiable thing that must be true for the feature to be complete.

Not: "Authentication is implemented"  
Yes: "User can sign up with an email and password and receives a confirmation message"

Not: "Database is connected"  
Yes: "After signing up, a user record with the correct email exists in the Turso database"

The difference: the second version tells Claude exactly what to check. Claude can test it, see if
it passes, and know whether to continue.

## Writing good test outcomes

- Describe what the end user experiences, not what the code does
- Make them specific enough to check programmatically
- Cover the happy path AND what happens in the database after
- 4–5 outcomes per feature is usually enough

**Example — signup feature:**
1. The signup form accepts an email and password and submits without errors
2. A user record appears in the database with the correct email after submission
3. The user is redirected to the dashboard after signing up
4. The user can log back out and log back in with the same credentials
5. An invalid email or missing password shows a clear error message

## The closed loop

```
Claude builds feature
         |
Claude tests the feature (runs it, fills the form, clicks buttons)
         |
Does it work?
  No → Claude adds console.log statements throughout the relevant code
      → Claude reads the logs
      → Claude identifies exact problem
      → Claude fixes it
      → Loop back to test
  Yes → Check the next outcome
         |
All outcomes true?
  No → Continue loop
  Yes → Done. Report back.
```

Claude runs this loop autonomously. You do not intervene. You do not give permission for each step.
You define the outcomes, launch the mission, and come back when it is finished.

## The mission prompt

```
[Full Master Plan Sheet]

Task: [specific feature or set of features]

Build it. Test it. Check the database. If anything breaks, add console.log statements to identify
the exact problem, fix it, and test again. Do not stop and ask me for permission. Do not stop
when you think it is done. Stop only when all of these outcomes are true:

1. [Outcome 1]
2. [Outcome 2]
3. [Outcome 3]
```

## Why the plan matters

The closed loop only works when Claude has the full context. Without the plan, Claude makes
decisions about schema and architecture mid-build — and those decisions conflict with each other
over time.

The plan gives Claude the schema, the stack, the features, and the outcomes all at once. Claude
holds all of it in context for the entire build. No drift. No reinvention. No conflicts.

Plan first. Build second. Test in a closed loop. This is the whole system.
