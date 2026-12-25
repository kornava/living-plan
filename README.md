# living-plan

**A living plan: the need, the decisions, the branches — in one Markdown file an AI agent can read, and a page you can click.**

Models and tools improve every few months, so the choices we made earlier deserve a second look. A living plan keeps the *need* (not just the solution), records the decisions taken and what they assumed, and lets you fork from any decision. A scheduled **Challenger** re-reads the plan and speaks only when something could change a decision.

## The model — four objects

| Object | What it holds | The question it answers |
|---|---|---|
| **Intent** | the need in your own words, the outcome, the constraints (chips) | *What am I really trying to get, and on what terms?* |
| **Decision** | what I chose, when, why, what I refused, the assumptions it rests on | *What did I pick — and what must stay true for it to hold?* |
| **Path** | a line of decisions, starting at the intent or at any earlier decision — active, paused or proposed | *Which line of thinking am I following?* |
| **Finding** | a Challenger observation with evidence and the decision it touches | *What changed that could change my mind?* |

Almost git: **Intent ≈ repo, Decision ≈ commit, Path ≈ branch, Challenger ≈ CI + reviewer.**

## The loop

    INTENT  (need · outcome · limits)
       │
       ▼
    ● decision ───► ● decision ───► ● decision   ← the path you are on
                        │                │
                        ├── ○ paused path│
                        └── ◌ proposed   ← the Challenger suggests forks
       ▼
    CHALLENGER · every 2 weeks → findings: only what could change a decision

- **You** state the need, take decisions, and press _branch_ from any decision to try another line — one intent can follow several paths at once.
- **The Challenger** checks each active plan: is the need still true? did an assumption break? is a decision beaten by a newer model or tool? did the work drift from the constraint? It reads the web, your own sessions and your stack notes, and returns at most two or three findings.

## File format — Markdown, one file per intent

A plan is a Markdown file with a YAML front matter: the front matter holds the fields a renderer needs, the body
holds the path (and stays readable in Obsidian, git and any agent). Full rules: [`docs/schema.md`](docs/schema.md).
Example: [`examples/ai-agency.md`](examples/ai-agency.md).

    ---
    id: ai-agency
    title: AI agency — earn quickly
    status: active              # active | paused | achieved | dropped
    created: 2026-11-03
    reviewed: 2026-12-12
    review_by: 2026-12-26
    goal: first paying client in 3 months
    limits: [solo, quick cash, low upfront cost, Hermes-first]
    ---

    # AI agency — earn quickly

    Make money quickly by selling AI work I can deliver on my own, with what I already run.

    ## Paths

    ### main · active

    - **d1** · 2026-11-03 · Sell AI chat-bots to local businesses · in force
        why: Easiest AI offer to explain in a first call.
        assumes: SMBs here will pay for a chat-bot (untested) · a bot can be delivered in under a week (tested)
        not chosen: automation audits first · n8n template shop

    ### audit-first · proposed · fork d2

    - **a1** · 2026-12-12 · Lead with a paid automation audit · proposed
        why: Two sources say SMBs buy a diagnosis before a bot.
        assumes: buyers will pay €150 for an audit (untested)

    ## Findings

    - **f1** · 2026-12-12 · high · targets d3 — Model choice is beaten: model Y is ~30% cheaper on your two demo prompts.
        evidence: benchmark · changelog

## Hermes integration

The intended first-class home is [Hermes Agent](https://hermes-agent.nousresearch.com/docs):

- **`PLANS/<id>.md` in the vault** — every profile reads it with normal file tools; Syncthing brings it to the phone; Obsidian renders it.
- **`living-plan` skill** — teaches any agent the format and the moves: _what is my path?_, _log this decision_, _branch from d2_, _re-challenge this plan_.
- **Challenger cron** — bi-weekly; reads active plans, researches (web + `session_search` + stack notes), appends Findings, sends a two-line report. Silent when nothing matters.
- **Preview UI** ([`mockup/index.html`](mockup/index.html)) — rendered from the Markdown, opened in the Hermes Desktop preview pane. Every button is a prompt back to the agent (`window.hermes.send`); the agent edits the Markdown and redraws.

## Mockup

Open [`mockup/index.html`](mockup/index.html) in a browser. It is a static mock of one plan — click a step to expand it,
use `+ branch` on any step, `✎ Edit` to edit inline, or `.md` to see the file behind the page.

## Status

v0 — design + clickable mockup. Next: Markdown parser + renderer, the `living-plan` skill, the Challenger cron.

## Licence

[MIT](LICENSE)
