# 06 · Stop rules

> **Symptom:** you wake up and your week of usage is gone, or the Bot "fixed" something by going around a warning.

## Why it matters

A loop that can run forever needs to know when to stop. OpenAI is upfront about the risk with Astra: in some evals it *"was also more likely to continue past warnings or take actions beyond what the user had asked it to do."* Any long-running agent has the same risk, GrokBot included. So the rules come before the first run.

## The rules

| Stop when | What happens |
|---|---|
| Every check passes (and the checker agrees) | STATUS `done`, routine paused, final report |
| Max runs reached | STATUS `stopped`, routine paused, report |
| Last day passed | same |
| Weekly usage above your ceiling | same. If the Bot can't read usage, it counts runs |
| **Any warning** | that path stops, a LOG line, an item in WAITING FOR YOU |

**A warning is a stop sign, not an obstacle:** an error that says not to retry, a rate limit, a CAPTCHA, a login wall, an unexpected price, a permissions error, anything that asks "are you sure?". The Bot never works around one.

**Approvals don't wait at night.** Per the docs, approvals requested by a routine *"expire after about 30 minutes."* So the Bot never asks at 3 AM. It parks the item in WAITING FOR YOU and works on something else. You approve with `ok <item>` in the morning.

**Never without your OK in chat:** send, post, publish, buy, delete, share, or change billing, the plan, on-demand usage or spending limits.

## The hard ceiling (your setting, not the Bot's)

The FAQ: if on-demand usage is off, *"Grok Bot stops when weekly usage runs out and resumes when weekly usage resets."* That's the strongest stop rule there is, and only you can set it. A spending cap doesn't stop a Bot mid-run, so a running task can go a little past it.

## Kill switch

Send `stop <project>`. You can also send any Bot a direct "Stop now" message. Per the docs, it ends work immediately but doesn't undo actions already completed.

## How to use it

Send [`prompt.txt`](prompt.txt) to the Bot that owns the project.
