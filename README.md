<p align="center">
  <img src="assets/banner.png" alt="GrokBot Forever Mode: Astra works for a day. GrokBot works every day." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/pieces-7-ef4f86?style=flat-square" alt="7 pieces">
  <img src="https://img.shields.io/badge/night%20shift-6%20routines-8b5cf6?style=flat-square" alt="6 night routines">
  <img src="https://img.shields.io/badge/code-0%20lines-4f7cff?style=flat-square" alt="0 code">
  <img src="https://img.shields.io/badge/API%20keys-none-38bdf8?style=flat-square" alt="No API keys">
  <img src="https://img.shields.io/badge/license-MIT-ff9a5a?style=flat-square" alt="MIT">
  <a href="https://x.com/vartekxx"><img src="https://img.shields.io/badge/follow-%40vartekxx-1d9bf0?style=flat-square&logo=x&logoColor=white&labelColor=444444" alt="Follow @vartekxx on X"></a>
</p>

# GrokBot Forever Mode

**Astra works on one task for up to a day. This makes GrokBot work every day.**

On Dec 11, OpenAI shipped GPT-6.3 Astra with **Persistent mode**: one request, and the model keeps working on it for hours. It's a real step up. It's also one run, capped at 24 hours in the API and billed per token, and OpenAI warns that it *"can use substantially more tokens"*.

GrokBot already has the parts for long-running work. They just aren't wired together:

- 🖥️ a **cloud computer whose files persist** between tasks, so work can pick up where it stopped
- ⏰ **routines** that wake a Bot on a schedule (as often as every 5 minutes) or when something happens, *"while your laptop is closed"*
- 🤝 **several Bots working in parallel** that hand work to each other
- 🧾 **a weekly usage pool** on your plan. With on-demand usage off, GrokBot stops when the pool runs out and picks up again when it resets.

This repo wires them into one loop: **goal → work a chunk → save a checkpoint → sleep → resume → check → repeat**, until the done test passes or a stop rule fires. That can take a day, a week or a month.

- ♾️ **7 pieces**, one folder each: a ready prompt and a short explainer
- 🌙 **Night shift**: 6 routines that work while you sleep, plus one morning report
- 🤖 **1 installer file** ([`GROKBOT.md`](GROKBOT.md)) that your GrokBot follows on its own
- ✋ **Nothing gets sent, bought, posted or deleted without your OK**
- 📚 **Every mechanic is checked** against the official docs ([SOURCES.md](SOURCES.md))

No code, no API keys, nothing to install. Free.

---

## 🧭 Pick your path

| You want | What breaks today | Start with |
|---|---|---|
| A big job done over several days (research, a site, a cleanup) | The Bot does one pass and calls it done | 👉 [`GROKBOT.md`](GROKBOT.md) sets up all 7 |
| "Done" to mean done | "Looks good" with no proof | [01 · Done test](pieces/01-done-test/) |
| Work to survive a closed chat, a new day, a reset | Every session starts from zero | [02 · Checkpoint](pieces/02-checkpoint/) |
| The job to keep moving without you | Nothing happens until you type | [03 · Resume routine](pieces/03-resume-routine/) |
| A second pair of eyes | The Bot grades its own homework | [04 · Checker bot](pieces/04-checker-bot/) |
| No more loops | Same error, same retry, forever | [05 · Pivot rule](pieces/05-pivot-rule/) |
| A run that knows when to stop | Your week of usage is gone in a day | [06 · Stop rules](pieces/06-stop-rules/) |
| One short update, not 40 pings | Noise, or silence | [07 · Morning report](pieces/07-morning-report/) |
| To wake up to finished work | Your Bots sleep when you do | [🌙 Night shift](night-shift/) |

---

## 🚀 Install in one step

**Option A · send the repo** (your GrokBot needs to be able to open links):

```text
Read GROKBOT.md in github.com/stoyanovvK/grokbot-forever-mode and set up Forever mode for this goal: [your goal]
```

**Option B · paste the file:** open [`GROKBOT.md`](GROKBOT.md), copy all of it, paste it into your main GrokBot chat, and add your goal at the end.

Either way, your GrokBot will:

1. **Ask up to 5 questions**, then write `GOAL.md` with a done test it can check on its own.
2. **Show you the loop**: how often it wakes, the stop rules, the checker, the report time, and the runs per week. Plain arithmetic, no guesses.
3. **Wait** for `go`.
4. **Set it up**: a project folder on the cloud computer, a resume routine, a morning report, and a checker Bot if you said yes.
5. **Work the first chunk** right away, so you see it running.

**Option C · by hand:** open any folder in [`pieces/`](pieces/), copy its `prompt.txt`, send it to your Bot.

---

## ♾️ How the loop works

```
  you ──► GOAL.md (done test, stop rules, budget)
              │
              ▼
   ┌──► run #n: read STATE.md ─► do the next 1–3 steps ─► run the checks ─► write STATE.md
   │                                                                │
   │                                    checker Bot verifies ◄──────┤
   │                                                                ▼
   └──── routine sleeps 3 h ◄── not done, no stop rule ◄── done test passing? ──yes──► stop + report
                                                            stop rule fired? ──yes──► stop + ask you
```

Every run is short. The **memory lives in files**, not in a giant chat, so run #40 is as cheap and sharp as run #1. Everything lives in `/workspace/forever/<project>/` on the cloud computer, which every Bot on your account can read.

### The 7 pieces

| # | Piece | What it does |
|---|---|---|
| [01](pieces/01-done-test/) | **Done test** | Turns "make it good" into 3–10 yes/no checks the Bot can verify alone, plus out-of-scope, ask-first and budget lines. |
| [02](pieces/02-checkpoint/) | **Checkpoint** | `STATE.md` (where we are, what's next) and `LOG.md` (append-only). The Bot logs what it's about to do *before* it acts, so a resumed run never does it twice. |
| [03](pieces/03-resume-routine/) | **Resume routine** | Wakes the Bot every few hours, does one chunk, saves, sleeps. If there's nothing to do, it stays quiet. |
| [04](pieces/04-checker-bot/) | **Checker bot** | A second Bot re-runs the done test against the real files and writes `CHECKS.md` with evidence. It reports and never fixes. |
| [05](pieces/05-pivot-rule/) | **Pivot rule** | Same check fails twice on one approach → switch approach. Three approaches fail → park it and ask. It may change the method, never the goal. |
| [06](pieces/06-stop-rules/) | **Stop rules** | A run cap, a last day and a usage ceiling. Any warning is a stop sign. Approvals go on a list for you instead of expiring at 3 AM. |
| [07](pieces/07-morning-report/) | **Morning report** | One message a day: done test score, what changed, what needs you. |

📋 All of it on one page → [CHEATSHEET.md](CHEATSHEET.md)

---

## ⚖️ GrokBot vs Astra 6.3, honestly

GrokBot didn't beat Astra on a benchmark. Nobody ran one, and this repo doesn't make one up. They're built for different shapes of work. Here's the side-by-side, with sources in [SOURCES.md](SOURCES.md).

| | **GPT-6.3 Astra · Persistent mode** | **GrokBot · Forever mode (this repo)** |
|---|---|---|
| **Shape** | One request, one long run. The model keeps going *"for hours, sometimes for more than a day"* | Many short runs, chained by files on a persistent computer |
| **Longest run** | API: `deadline: "24h"` is the only value (beta) | No end date: routines repeat until your stop rules fire (min. 5 min between runs) |
| **Where it runs** | Codex (∞ button next to the reasoning slider) or the Responses API | GrokBot's cloud computer, *"while your laptop is closed"* |
| **Cost model** | API: $8 / 1M input · $0.40 cached · $40 / 1M output. In Codex it draws on your ChatGPT plan, and Persistent mode *"can use substantially more tokens"* | Your plan's weekly usage pool (X Subscription Premium, Super, Ultra, or a legacy plan). With on-demand off, it stops at the pool and resumes at reset |
| **Memory between runs** | Inside the run. OpenAI's own guide says to record operations in durable storage before side effects | Files in `/workspace` persist between tasks and survive normal computer updates |
| **Parallel work** | Codex subagents (OpenAI notes they *"consume more tokens"*) | Several Bots at once, each with its own screen, plus Bot-to-Bot handoffs |
| **What starts a run** | Your request, in Codex or through the API | Your request, a schedule, or an event: email, Slack, GitHub, Linear, a webhook, a watched page |
| **Your apps** | The tools you wire into Codex or the API | Connectors (Gmail, Slack, Notion, Sheets…) plus a browser that stays signed in |
| **Known pitfall** | OpenAI: *"more likely to continue past warnings or take actions beyond what the user had asked"* | Docs: *"an hourly schedule, a short interval… can use a week of usage in a day"* |

### 🏆 Where Astra wins (go use it)

- **One very hard problem in one sitting**: a big refactor, a proof, a gnarly bug that needs hours of unbroken reasoning.
- **Huge context**: a 1,050,000-token context window.
- **You need to pick the model.** GrokBot has no model picker. It chooses the model for each task.

### 🏆 Where GrokBot wins (this repo)

- **Work that spans days or weeks**, or never ends: monitoring, weekly reports, a pipeline that grows.
- **Work that should start without you**: at 3 AM, when an email lands, when CI fails.
- **Work across your apps**, with logins that persist and approvals that wait for you.
- **A team, not one model**: a worker, a checker and a reporter, each with one job.
- **A ceiling you set**: a weekly pool, and on-demand off if you want a hard stop.

---

## 🌙 Night shift

[`night-shift/`](night-shift/) has 6 routines that run while you sleep. All 6 feed the [morning report](pieces/07-morning-report/).

| Routine | When | Runs / week |
|---|---|---|
| [Overnight chunks](night-shift/routines/01-overnight-chunks.txt) for your Forever project | 01:00 · 03:00 · 05:00 | 21 |
| [Inbox drafts](night-shift/routines/02-inbox-drafts.txt): sort the night's mail, draft replies, send nothing | 06:30 | 7 |
| [X radar](night-shift/routines/03-x-radar.txt): what moved in your niche overnight | 05:30 | 7 |
| [Page watch](night-shift/routines/04-page-watch.txt): a price, a stock level, a status page | when it changes (checks ≥ 15 min apart) | only on change |
| [CI repro](night-shift/routines/05-ci-repro.txt): CI fails → a reproduction and a suggested fix, posted nowhere | on CI failure | only on failure |
| [Weekly Kaizen](night-shift/routines/06-weekly-kaizen.txt): lessons → tested rules | Sun 02:00 | 1 |

Runs per week are arithmetic. What each run costs depends on the work, so check **Usage & billing** after a week.

---

## ❓ FAQ

**Did GrokBot really "kill" Astra?**
That's my hot take on X. Here's the honest version. For one hard problem you can finish in a single sitting, Astra's Persistent mode is the stronger tool. For work that spans days, runs on a schedule, starts on events and touches your apps, GrokBot is the better fit, and this repo makes it behave like a persistent agent.

**Can GrokBot use Astra?**
No. The official FAQ says *"there is no model picker"*, and GrokBot chooses the model for each task. Nothing in this repo pretends otherwise. If one step really needs Astra, ask your Bot to write a one-page brief for it, run that in ChatGPT or Codex, and paste the answer back for the checker.

**Is it smarter or faster than Astra?**
I don't know, and neither does anyone who gives you a number today. Nobody has run a fair test. This repo is about the *shape* of the work, not about which model is smarter.

**How much usage will it use?**
It depends on the work, so I won't make up a number. What I can tell you is the arithmetic: every 3 hours = 56 runs a week, every hour = 168, every 5 minutes (the minimum) = 2,016. The installer suggests every 3 hours, or nights only (21 runs a week). Check **Settings → Usage & billing → Grok Bot usage** after a week to see the real cost.

**What stops it from burning my whole week?**
[06 · Stop rules](pieces/06-stop-rules/): a run cap, a last day, a usage ceiling, and a quiet exit when there's nothing to do. For a hard ceiling, turn on-demand usage off. Then GrokBot stops when your weekly pool runs out and resumes at reset. A spending cap doesn't stop a Bot mid-run, so a running task can go a little past it.

**Does it keep running if I close my laptop?**
Yes. Routines and background turns run on the cloud computer. If you're away for a long time, GrokBot may ask whether to keep routines running and pause them if you don't answer. Check for paused routines when you're back.

**What if the cloud computer resets?**
Per the docs, files survive normal computer updates and recovery, and Recover or Reset restores the files that were saved (very recent changes can be lost). Installed packages such as `node_modules` don't come back, so the resume routine reinstalls them if a run needs them. Your checkpoint is a few small text files, so it's the easy part to keep.

**What can it do without me?**
Work inside its project folder, read, research, draft and check. Anything that sends, posts, buys, deletes, shares or changes something outside the folder goes on the **WAITING FOR YOU** list. Approvals requested by a routine expire after about 30 minutes, so the Bot never waits on one at 3 AM. It parks the item and moves on.

**Is this official?**
No. It's a free community repo by [@vartekxx](https://x.com/vartekxx). It isn't affiliated with SpaceXSI, xAI or OpenAI. GrokBot mechanics were checked against the official docs on Dec 13, 2026, and Astra facts against OpenAI's pages on Dec 12, 2026. If something is out of date, open an issue.

---

## 📁 What's inside

```
grokbot-forever-mode/
├── GROKBOT.md                 ← the installer your GrokBot follows
├── CHEATSHEET.md              ← the whole loop on one page
├── SOURCES.md                 ← the official docs behind every claim
├── pieces/
│   ├── 01-done-test/          README.md + prompt.txt + GOAL.template.md
│   ├── 02-checkpoint/         README.md + prompt.txt + STATE.template.md
│   ├── 03-resume-routine/
│   ├── 04-checker-bot/
│   ├── 05-pivot-rule/
│   ├── 06-stop-rules/
│   └── 07-morning-report/
└── night-shift/
    ├── README.md
    └── routines/              6 routine prompts
```

---

<p align="center">
  MIT licensed · made by <a href="https://x.com/vartekxx">@vartekxx</a> · ⭐ star it so you find it before your next long job
</p>
