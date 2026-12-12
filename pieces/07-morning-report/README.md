# 07 · Morning report

> **Symptom:** either 40 pings a day, or total silence and you don't know if anything happened.

## The fix

One routine, once a day (08:00 by default), in your main chat. It reads every `STATE.md` in `/workspace/forever/` and the [night shift](../../night-shift/) outputs, and sends **max 8 lines**:

```
☀️ Forever · Dec 15
competitor-map   5/7 (+2)  C5 fixed after Checker caught an old price
                 needs you: ok send-intro-email (draft in Gmail)
site-rebuild     done ✓    all 6 checks pass · ready for your review
crm-cleanup      blocked   C3: 3 approaches failed · options: A) skip legacy list B) export by hand
night            12 mail drafts · 1 page change (price -15%) · CI green
runs yesterday   9
Reply "ok send-intro-email", "A" or "B".
```
*(example, illustrative)*

If nothing changed anywhere: one line, `No change overnight.`

## Runs per week

Daily = 7 runs. Weekdays only = 5.

## How to use it

Send [`prompt.txt`](prompt.txt) to your main Bot.
