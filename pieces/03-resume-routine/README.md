# 03 · Resume routine

> **Symptom:** the job only moves when you type. You go to sleep, and so does the work.

## Why it happens

A chat turn ends. Astra's answer to that is one very long run. GrokBot's answer is a **routine**: it wakes a Bot on a schedule or on an event, and per the docs it runs *"in the cloud while your laptop is closed."* Add the checkpoint from [02](../02-checkpoint/) and every wake-up picks up exactly where the last one stopped.

## The fix

One routine per project, `Forever · <project>`. Each run:

1. reads `GOAL.md`, `STATE.md` and the tail of `LOG.md`
2. **exits quietly** if the project is done, stopped, or only waiting on you
3. works one chunk: the next 1–3 steps, about 30 minutes of work at most
4. re-runs the checks that chunk could have changed
5. saves `STATE.md` and sleeps

No message unless something matters. The rest goes in the [morning report](../07-morning-report/).

## Pick a schedule (plain arithmetic, not a measurement)

| Schedule | Runs per week | Good for |
|---|---|---|
| Every 5 min (the minimum) | 2,016 | almost never: don't |
| Every hour | 168 | short jobs with a hard deadline |
| **Every 3 hours** | **56** | the default |
| Nights only (01:00 · 03:00 · 05:00) | 21 | jobs that can wait for morning |
| On an event (new email, CI failed, a page changed) | only when it happens | jobs that react to the world |

Per the docs, *"an hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day."* A run that exits early does less work, but it still wakes the Bot and spends some usage.

Docs limits worth knowing: at least 5 minutes between scheduled runs, max 300 runs an hour across all your routines, and a new routine waits for its next scheduled time.

## How to use it

Send [`prompt.txt`](prompt.txt) to the Bot that owns the project, after [01](../01-done-test/) and [02](../02-checkpoint/).

## How to check it worked

Open the Bot's details → **Details** tab → the routine. **When to run** should show your schedule in your time zone. On the phone, **Run history** shows each run as Running, Succeeded or Failed, with the reason.

## Undo

`pause <project>` pauses the routine. Nothing is deleted.
