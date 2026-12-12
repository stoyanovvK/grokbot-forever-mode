# 04 · Checker bot

> **Symptom:** the Bot says the check passes. You look, and it doesn't.

## Why it happens

An agent grading its own work is biased toward "done". That's why good teams have a reviewer. GrokBot can run **several Bots in parallel**, each with its own screen, and a Bot can *"send an asynchronous message to another Bot"* that wakes it to handle the request.

## The fix

A second Bot, `Checker`, with one job: when the worker says a check now passes, it re-runs that check against the real files and pages and writes the verdict to `CHECKS.md`, with evidence. **It reports and never fixes.** If it disagrees, the check goes back to `fail` in `STATE.md` with the reason.

```
CHECKS · run #12 · 2026-12-15 03:20
C2  pass   competitors.csv: 41 rows, all with source links
C5  FAIL   pricing for "Acme" cites a 2024 page; GOAL says current prices
```
*(example, illustrative)*

The checker only runs when a check flips to pass, not on every run. Per the docs, *"every Bot reply counts toward your usage, including … messages between Bots."*

## Honest limits

- "Read-only" is an instruction, not a lock. All your Bots share one computer, and the docs say *"do not use separate Bots as a security boundary."*
- The checker can be wrong too. Checks marked `needs you` stay yours.

## How to use it

Create a new Bot called `Checker` and send it [`prompt.txt`](prompt.txt) with the project path filled in.

## Undo

Hide the Checker Bot, or tell the worker `no checker for <project>`.
