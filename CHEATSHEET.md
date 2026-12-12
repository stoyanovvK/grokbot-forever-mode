# Forever mode · cheat sheet

**The loop:** goal → one chunk → checkpoint → sleep → resume → check → repeat, until the done test passes or a stop rule fires.

## Files · `/workspace/forever/<project>/`

| File | Rule |
|---|---|
| `GOAL.md` | goal · DONE WHEN (3–10 yes/no checks) · out of scope · ask first · budget. Changes only with your OK |
| `STATE.md` | status · score · last run · NEXT (3) · approach + tried · WAITING FOR YOU · runs. Rewritten every run, max 25 lines |
| `LOG.md` | append-only · `INTENT` before any outside action, `DONE` / `FAILED` after |
| `CHECKS.md` | the checker's verdicts, with evidence |

## Every run

1. Read GOAL, STATE, last 20 LOG lines
2. Done / stopped / only waiting → exit quietly
3. INTENT without DONE → check before retrying
4. One chunk: 1–3 steps, ~30 min max
5. Re-run the checks it could change
6. Same check fails twice on one approach → new approach · 3 approaches → blocked, ask
7. Save STATE, one LOG line
8. Check flipped to pass → ping Checker
9. Message only if done, stopped or urgent

## Stop rules

Done · max runs · last day · usage ceiling · **any warning** (don't retry, rate limit, CAPTCHA, login wall, odd price, permission error). Routine approvals expire in ~30 min → park them in WAITING FOR YOU. Never send, post, buy, delete, share or touch billing without OK. Change the method, never the goal.

## Runs per week (arithmetic)

| every 5 min | hourly | every 3 h | nights 3× | daily | weekly |
|---|---|---|---|---|---|
| 2,016 | 168 | **56** | **21** | 7 | 1 |

## Commands

`status <project>` · `pause <project>` · `resume <project>` · `stop <project>` · `ok <item>` · `change goal <project>` · `night shift`

## Hard ceiling

On-demand usage **off** → GrokBot stops when the weekly pool runs out and resumes at reset.
