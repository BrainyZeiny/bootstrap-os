# Debugging — The Theory

## The wrong loop

Most vibe coders debug like this:

1. Something is broken
2. Describe the symptoms to Claude
3. Claude guesses a fix
4. Apply the fix
5. Still broken — but differently now
6. Describe new symptoms to Claude
7. Claude guesses again
8. Repeat until you give up or accidentally fix it

This loop creates more problems than it solves. Every guess is a change. Every change adds
uncertainty. After three rounds, you are debugging something Claude introduced, not the original bug.

## The right loop

```
Something is broken
         |
Add console.log statements everywhere in the relevant flow
         |
Reproduce the bug
         |
Read the real data at every step
         |
Identify the exact broken step from evidence, not guesses
         |
Make the minimum fix to that exact thing
         |
Test again — did the logs change correctly?
  No → Back to logs
  Yes → Done
```

The key shift: **evidence first, fix second.** Never the other way around.

## What a log tells you

A log is a snapshot of data at a moment in time. When you log `console.log("user data:", user)`
right before an operation, you see exactly what Claude was working with. Not what you expected it
to be working with. What it actually was.

Most bugs are not logic errors. They are data errors. The wrong field name. A null where a value
should be. An array instead of an object. A string where a number was expected. Logs surface all
of these immediately.

## Writing useful logs

```typescript
// Bad — no context
console.log(user)

// Good — label tells you where this is and what you're looking at
console.log("[signup] user data before insert:", user)
console.log("[signup] database response:", result)
console.log("[signup] error:", error)
```

Always add a label in square brackets that tells you:
1. Where in the code this log is
2. What the value represents

This makes log output readable when you have ten logs printing at once.

## Writing logs to a file (Claude Code)

In Claude Code, Claude can write logs to a file and read them back:

```typescript
import fs from 'fs'
const log = (label: string, data: unknown) => {
  const line = `[${new Date().toISOString()}] ${label}: ${JSON.stringify(data, null, 2)}\n`
  fs.appendFileSync('logs/debug.log', line)
}
```

Tell Claude to use this pattern and point it at `logs/debug.log`. Claude reads the file directly,
finds the problem, fixes it, and loops without you copying anything.

## The four most common bugs

**1. Schema/field name mismatch**
Frontend sends `authorId` but schema field is `author_id`. GraphQL is case-sensitive. The query
returns nothing because the field name does not match.
Log the GraphQL query variables to find this.

**2. Hasura permission missing**
User makes a request and gets a 403. The Hasura permission for this role has not been configured
for this table/operation. Log the error response to see the exact permission that is missing.

**3. Environment variable not set**
The Turso URL or Hasura endpoint is undefined. Logs show `DATABASE_URL: undefined`. The variable
is in `.env.local` but not in Vercel environment variables — or the variable name has a typo.

**4. Async timing issue**
Data is undefined at the point it is used because the async call has not resolved yet. Logs show
undefined, then the correct value a step later. Add `await` and retest.

## The one rule

**Logs before fixes. Every time. No exceptions.**

The thirty seconds it takes to add logs saves hours of recursive guessing. It is always worth it.
