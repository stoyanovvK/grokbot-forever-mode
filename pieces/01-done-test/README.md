# 01 · Done test

> **Symptom:** you ask for something big, the Bot does one pass and says "done!", and it isn't.

## Why it happens

"Make it good" has no finish line. The Bot either stops too early, or keeps polishing forever and burns usage. OpenAI's guide for Astra's Persistent mode makes the same point: long runs work best when the model *"can evaluate its own progress"*, and every example ends with a check of each constraint. That idea isn't tied to one model. It works for any agent that runs without you.

## The fix

Before any long job, the Bot writes `GOAL.md` with a **done test**: 3 to 10 yes/no checks it can verify alone.

| Not a check | A check |
|---|---|
| "a good competitor list" | `competitors.csv` has ≥ 40 rows, each with a name, URL, price and source link |
| "the site works" | every link on the 6 pages returns 200; the form sends to the test inbox |
| "clean up the CRM" | 0 contacts without an email; 0 duplicate emails; a change log for every merge |
| "nice design" | `needs you`: the user approves the screenshot |

A check only you can judge is fine. It's marked `needs you`, and the loop keeps working on the rest.

## How to use it

1. Send [`prompt.txt`](prompt.txt) to your Bot with your goal.
2. It asks up to 5 questions, then shows the draft `GOAL.md` ([template](GOAL.template.md)).
3. Reply `go` or tell it what to change. Nothing starts before that.

## How to check it worked

Read the DONE WHEN list. For each line, ask yourself: *could a stranger check this in 2 minutes without asking me?* If not, send it back.
