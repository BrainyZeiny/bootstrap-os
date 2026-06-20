---
name: bootstrap-debug
version: 1.0.0
description: "Fixes bugs using logs-first debugging — never guesses. Use when the user says 'it's broken', 'something isn't working', 'debug this', 'why isn't this working', 'Claude keeps guessing and making it worse', pastes an error message, or describes unexpected behavior. Also trigger when /bootstrap-build hits a wall and Claude has been guessing wrong for more than one attempt. Adds console.log statements throughout the broken flow before touching any code, reproduces the bug to capture real log output, uses that output to identify the exact cause, fixes it precisely, and loops until the behavior is correct. The canonical 'logs before fixes' skill."
---

# /bootstrap-debug

The rule: logs before fixes. Never guess at a bug. Get real data, then fix.

## Why guessing makes it worse

When Claude guesses at the cause of a bug, it makes a change based on what it thinks is happening.
If that change is wrong, it creates a new problem on top of the original one. After two or three
guesses, you are debugging a different bug than the one you started with.

Logs tell Claude exactly what data it was looking at when the problem occurred. With that
information, Claude does not guess. It sees.

## Step 1 — Describe the bug

Before touching any code, get a clear description:
- What did you do?
- What did you expect to happen?
- What actually happened?
- Is there an error message? Paste it in full.

## Step 2 — Add logs before anything else

Tell Claude:

```
Before trying to fix anything, add console.log statements throughout the relevant code to show
what the data looks like at every step of this flow. Do not change any logic yet. Just add logs.
```

Claude adds `console.log("label", variable)` at every key point in the relevant code:
- When a request arrives at the backend
- When data is read from or written to the database
- When the frontend receives a response
- At each step of the user flow that involves the bug

## Step 3 — Reproduce the bug

Claude tells you exactly what to do to trigger the bug and capture the logs. Do it.

Copy all console output from the browser developer tools (or terminal logs if server-side) and
paste it back to Claude.

## Step 4 — Claude identifies the exact problem

With real log data, Claude can see:
- What data arrived at each step
- Where the data changed unexpectedly
- Where the null, undefined, wrong type, or missing field appeared
- Which step in the chain is actually broken

Claude identifies the exact line and cause before touching any code.

## Step 5 — Fix precisely, test immediately

Claude makes the minimal fix to the exact problem it identified. Nothing else changes.

After the fix, reproduce the bug again:
- Do the logs now show the correct data?
- Does the behavior match what was expected?

If yes: done. If no: return to Step 2 with the new logs.

## The autonomous version (preferred)

For Claude Code environments, use this prompt instead:

```
Something is broken in this flow. Before trying to fix anything, add console.log statements
throughout the relevant code to show me what the data looks like at every step. Write the logs
to a file called logs/debug.log instead of the console. Then reproduce the bug by running the
relevant test or flow. Read the log file. Identify the exact problem from the real data. Fix it.
Run the test again. Repeat until the behavior is correct. Do not stop until it works.
```

This creates a fully autonomous debug loop. Claude adds logs, runs the code, reads the log file,
identifies the problem, fixes it, and loops — without you copying and pasting anything.

## The canonical manual debug prompt

When you need to paste logs yourself:

```
Something is broken in this flow. Before trying to fix anything, add console.log statements
throughout the relevant code to show me what the data looks like at every step. Then tell me
what to do to reproduce the bug so the logs print. Once I give you the logs, use them to
identify the exact problem and fix it. Do not stop until it works.
```

## Common patterns

| What the logs show | What it usually means |
|---|---|
| `undefined` where data should be | Schema field missing or wrong field name used |
| Empty array `[]` instead of records | Database query returning nothing — check the where clause |
| 401 or 403 error in logs | Hasura permissions not set for this role |
| `null` on a required field | Frontend not sending the field, or backend not reading it |
| Correct data in logs but wrong on screen | Frontend rendering the wrong field name |

See `references/debugging.md` for the full theory behind this approach.
