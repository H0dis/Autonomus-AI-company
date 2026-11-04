# Autonomus

**A local-first AI operating system for a small business: an AI COO you talk to, a team of AI workers that does the work, and you approve everything that matters.**

Started September 2026 · Python (FastAPI) + TypeScript (Next.js) + SQLite · **source is private, see [Contact](#contact)**

> **Status (November 2026):** v3.0.0 is complete; v4 is in progress.

<p align="center">
  <img src="images/coo-chat.png" alt="The COO chat with a finished website and a proposed weekly check-in" width="100%">
</p>

You tell the COO what you need ("a website for my barbershop"). It plans the work, hands it to specialized AI workers, checks every result, shows you what was made and what it cost, and then waits for your click. Nothing is final until you approve it.

## What it does today

- **Plans and builds**: one-page and multi-page websites, changes to a finished site, documents, small tested Python scripts, and web research with cited sources.
- **Remembers your business**: facts you tell it (prices, hours, address) are kept in a page you can read, correct and delete. Every project works from them.
- **Keeps you in control**: the COO *proposes*, you click. Every outward action goes through an approval gate; spending has hard limits per task, per project and per company.
- **Shows its work**: an activity log of every action (human or AI), the model that did it, and what it cost.
- **Pauses when it needs a person**: if a page asks for a human check, it stops and asks you instead of trying to get around it.

## A short tour

| | |
|---|---|
| <img src="images/memory.png" alt="What the COO knows"> | **Memory you can correct.** The owner's facts are the ground truth for every project. |
| <img src="images/team.png" alt="Team and models"> | **The team and its cost.** Who does what, which model, how much, and how often it succeeded. |
| <img src="images/activity.png" alt="Activity and safety"> | **An honest audit trail.** Every recorded action, in the order it happened. |
| <img src="images/budget.png" alt="Budget"> | **Spend you can see.** Per project, per AI worker, with a hard company cap. |
| <img src="images/generated-site.png" alt="A website the team built"> | **A result it made.** A three-page site built from the owner's facts, checked and approved. |

## How it works

```text
You ──► COO (chat) ──► Planner ──► Researcher │ Writer │ Web Developer │ Software Developer
                                        │
                                        ▼
            deterministic checks  ──►  Reviewer  ──►  QA  ──►  your approval
        (values, sources, structure)   (needs quotes)  (independent tests)
```

- Roles are picked by capability, and a stronger model is used only when a cheaper one fails.
- Generated code and sites run in an isolated container with no network.
- Prices, hours and names in a result must come from you or from a source it actually read.

## How I measured it

<p align="center">
  <img src="images/benchmark.png" alt="Benchmark results over time" width="100%">
</p>

Ten real small-business jobs, each run three times on an isolated instance with real models and a fresh database. The first run passed **1 of 10**. Digging into the failures showed most were **over-literal automatic checks and information not reaching the reviewer**, not weak models, so the fixes were in the design. The run at v3.0.0 (November 2026) passed **27 of 30 (90%) at about $0.009 per job**. Single runs vary by about ±10 points, so every run is shown as it came out. At v3.0.0 the project had about 1,900 automated tests.

A separate set of research questions, kept hidden from development so the app isn't tuned to them, is used to check that improvements aren't just for one example.

## Search that doesn't burn money

Web search goes to a **local meta-search engine first**, then Wikipedia, and only then to a paid API, with a monthly cap and a warning at 80%. It searches at a person's pace (a few queries, never bursts). It does **not** solve CAPTCHAs or disguise itself: when a page asks for a human check, the task waits and the owner pastes the page text in.

## What it does not do (yet)

It does not publish websites, send email or messages, or act outside the app. Tools it can use are read-only. It is single-user.

## Where it's going

**v4 is about feeling like an assistant instead of a production line:** a conversation about the whole company at any time with short answers to short messages, requests that are understood without ceremony, tools it asks you to connect with one click, a team room where you see the agents working, delegation through department heads, and later a spoken conversation.

## Contact

The source code is private. If you'd like a walkthrough, a live demo, or a code review, please get in touch: **hodisflorin01@gmail.com**.

&copy; 2026 Hodis Florin-Marian. All rights reserved.
