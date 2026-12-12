# Sources

Every GrokBot mechanic in this repo comes from the official docs. They were checked on **Dec 13, 2026**. Every Astra fact comes from OpenAI's own pages, checked on **Dec 12, 2026**. Both products ship often. If a page changed, open an issue.

## GrokBot (docs.grok.com)

| Claim in this repo | Source |
|---|---|
| Bots work from a persistent cloud computer; files, sign-ins and browser sessions persist between tasks; work continues while your laptop is closed | [Use the computer and apps](https://docs.grok.com/grok-bot/computer-and-apps) |
| One computer for all your Bots; files are visible to every Bot; one Bot can continue from work another saved; Bots are not a security boundary | Use the computer and apps → One computer, shared by all your Bots · [FAQ → Do my Bots share one computer?](https://docs.grok.com/grok-bot/faq) |
| Shared workspace at `/workspace`; files survive normal updates and recovery; `node_modules` / virtualenvs are not saved; Recover / Reset can lose very recent changes | Use the computer and apps → Work with files · Update, recover, or reset the computer |
| Routines run in the cloud while your laptop is closed; schedules in plain words; a new routine waits for its next scheduled time; **Test** does real work | [Skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations) |
| Each run spends usage; *"an hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day"* | Skills and routines → Routines and usage |
| GrokBot may ask whether to keep routines running after a long period away and pause them | Skills and routines → Routines and usage |
| Best practices: include a no-data policy, make retries idempotent, say where to report partial completion | Skills and routines → Best practices |
| Triggers: schedule, Slack, GitHub (incl. CI passes or fails, one PR or one branch), Teams, Linear, Sentry, PagerDuty, Bot email, Gmail, webhook, watch an app | [Routine triggers](https://docs.grok.com/grok-bot/routine-triggers) |
| Limits: at least 5 minutes between scheduled runs; 300 runs an hour across all routines; 200 an hour per routine; 50 routines per Bot | Routine triggers → Limits |
| Watched web pages: no more often than every 15 minutes; up to 5 pages; set up in your own chat with a personal Bot | Routine triggers → Watch an app or web page |
| Several Bots work in parallel, each on its own screen | FAQ → Can several Bots work at the same time? |
| A Bot can send an asynchronous message to another Bot, which wakes and handles it; every Bot reply counts toward usage, including Bot-to-Bot messages | [Message and collaborate](https://docs.grok.com/grok-bot/chat-and-collaboration) |
| A direct "Stop now" message ends work immediately and doesn't undo completed actions; Bots draft outgoing messages for review by default | Message and collaborate |
| Approvals from routines or other Bots expire after about 30 minutes | FAQ → What actions require my approval? |
| No model picker; GrokBot picks the model per task | FAQ → Can I pick the model? |
| Included with Premium, Super and Ultra on The X Subscription (and legacy plans); weekly usage pool; prepaid credit or on-demand past the pool | FAQ → How much does Grok Bot cost? |
| With on-demand off, GrokBot stops when weekly usage runs out and resumes at reset; a cap doesn't stop a Bot mid-run | FAQ → How do I stop charges after my weekly usage runs out? |
| Bots can search and read public X without connecting an account (read-only) | Use the computer and apps → Search and read X |

## GPT-6.3 Astra (OpenAI)

| Claim in this repo | Source |
|---|---|
| Released Dec 11, 2026; Persistent mode gives Astra more time on one request, *"for hours, sometimes for more than a day"* | [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) |
| In some evals it *"was also more likely to continue past warnings or take actions beyond what the user had asked it to do"* | Introducing GPT-6.3 Astra |
| In Codex: the ∞ button next to the reasoning slider; *"Persistent mode can use substantially more tokens"* | [Codex: What's new, GPT-6.3 Astra](https://developers.openai.com/codex/whats-new/gpt-63-astra) |
| API: `reasoning.experimental.persistent.deadline: "24h"` is the only value; beta; can increase token usage and cost; record operations in durable storage before side effects; best for tasks where the model can evaluate its own progress | [Persistent reasoning guide](https://developers.openai.com/api/docs/guides/persistent-reasoning) |
| Price $8 / $0.40 cached / $40 output per 1M tokens; context window 1,050,000 | [Model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| For unsupervised tasks: define how to verify the result and give the model room to try different approaches; check with the user before substituting a different result | [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model) |
| Codex subagents *"consume more tokens"* | [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |

## Not from the docs

- **"GrokBot just killed Astra 6.3"** is the author's opinion, a hot take on X. This repo makes no benchmark claim. Nobody has run a fair test.
- **Runs per week** (2,016 · 168 · 56 · 21 · 7) are arithmetic.
- **"About 30 minutes of work per chunk"** and **"every 3 hours"** are this repo's defaults, not official recommendations.
- **Examples** marked *(example, illustrative)* are made up to show the format. They're not measurements.
- **Prompts** are by @vartekxx, built from the Kaizen, Clearhead and Token Fix GrokBots and the Astra 6.3 prompt.
