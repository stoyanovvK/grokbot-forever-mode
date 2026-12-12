# 05 · Pivot rule

> **Symptom:** the same error, the same retry, 14 times in a row.

## Why it happens

Without a rule, "keep going" turns into "keep doing the same thing". OpenAI's prompting guide for Astra says to define how to verify the result and *"give the model room to try different approaches"*, and to check with the user before swapping in a different result. That's the whole rule: **change the method, never the goal.**

## The fix

| Situation | What the Bot does |
|---|---|
| A check fails once | fix and retry, same approach |
| **The same check fails twice on the same approach** | write a new approach (A2) in `STATE.md`: what and why, then try it |
| **Three approaches failed on one check** | mark it `blocked`, add it to **WAITING FOR YOU** with 2 options, and work on the other checks |
| The goal itself looks wrong | stop and ask: never quietly redefine "done" |

```
APPROACH: A3 "use the site's public API"
tried: A1 "browser scrape" (blocked by login, C3 ×2) · A2 "CSV export" (export missing prices, C3 ×2)
```
*(example, illustrative)*

## How to use it

Send [`prompt.txt`](prompt.txt) to the Bot that owns the project. The [installer](../../GROKBOT.md) sets it up for you.
