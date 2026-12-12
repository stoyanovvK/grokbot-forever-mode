# 02 · Checkpoint

> **Symptom:** every new chat, new day or reset starts from zero, and the Bot redoes work it already did.

## Why it happens

A long chat is a bad place to keep memory. It gets reread on every reply, it gets slow, and it ends. GrokBot has something better: a **persistent cloud computer**. Per the docs, *"files, sign-ins, and browser sessions persist between tasks"*, every Bot on your account can see the files, and *"one Bot can continue from work another Bot saved."*

## The fix

Three small files in `/workspace/forever/<project>/`:

| File | What's in it | Who writes it |
|---|---|---|
| `GOAL.md` | the goal, the done test, the budget ([01](../01-done-test/)) | written once, changed only with your OK |
| `STATE.md` | where things stand right now ([template](STATE.template.md)) | rewritten at the end of every run |
| `LOG.md` | one line per action, append-only | added to during every run |

Each run reads `STATE.md` and the tail of `LOG.md`, nothing else. That's why run #40 is as cheap as run #1.

### Intent before action

Before anything with an effect outside the folder (a file upload, a form, a draft), the Bot writes an `INTENT` line to the LOG. Afterwards, it writes `DONE` or `FAILED`. If a run gets cut off, the next one sees an `INTENT` with no `DONE` and **checks before retrying**, so nothing gets done twice. OpenAI gives the same advice for Astra's long runs: record the operation in durable storage before side effects. The GrokBot docs say *"make retries idempotent where possible."*

```
2026-12-14 03:02  run #7  INTENT  upload pricing.csv to Drive /research
2026-12-14 03:03  run #7  DONE    upload pricing.csv → drive link saved in STATE
2026-12-14 03:11  run #7  CHECK   C2 pass (41 rows)  C4 fail (6 rows missing source)
2026-12-14 03:12  run #7  SAVE    score 4/7 · next: sources for 6 rows
```
*(example, illustrative)*

## How to use it

Send [`prompt.txt`](prompt.txt) to the Bot that owns the job, after `GOAL.md` exists.

## How to check it worked

Open the computer view and read `STATE.md`. You should understand where the job stands in 20 seconds, without opening the chat.
