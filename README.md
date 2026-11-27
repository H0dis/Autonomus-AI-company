# Autonomus

**A local-first AI operating system for a small business: an AI COO you talk to, a team of AI workers that does the work, and, while you are away, an operator that watches the inbox, handles what it is allowed to and tells you the moment something is urgent. You approve everything that matters.**

Started September 2026 · Python (FastAPI) + TypeScript (Next.js) + SQLite · **source is private, see [Contact](#contact)**

> **See it first:** the [brochure with a live demo](https://h0dis.github.io/Autonomus-AI-company/) (open it in a browser; the simulated week plays in the page).

> **Status (November 2026):** v5.0.0. Delegation, the operator shift, alerts and the training ground are built and measured; the "two weeks away" test is next. [What is measured, and what is still weak](#how-i-measured-it).

<p align="center">
  <img src="images/v5-home.png" alt="Autonomus home: a presence orb, the items that are waiting for the owner, and one box to talk to it" width="100%">
</p>

You tell the COO what you need ("a website for my barbershop"). It plans the work, hands it to specialized AI workers, checks every result, shows you what was made and what it cost, and then waits for your click. Nothing is final until you approve it.

New in v4 and v5: you can also **delegate**. You say what it may do on its own, for how long and with how much money. It then reads what comes in, answers what is routine, and sends you what is urgent. Money, contracts, hiring, first contact and deletions **always** ask you.

## How it evolved

Same project, seen at four moments. Every screenshot is from a real run on a made-up business; nothing here is a mock-up.

| | |
|---|---|
| <img src="images/evolution/1-first-plans-oct-11.png" alt="October 11: the first plan screen"> | **Oct 11, the first plans.** It could turn a request into a plan and a small budget, and not much more. Plain, all text. |
| <img src="images/evolution/2-first-real-use-oct-15.png" alt="October 15: a finished website project on the dashboard"> | **Oct 15, the first full run from scratch.** A car-repair owner asks for a website; two tasks, reviewed, approved, under one cent. Still all "dashboard". |
| <img src="images/evolution/3-redesign-oct-28.png" alt="October 28: the redesigned dashboard"> | **Oct 28, the v3 redesign.** One COO in the sidebar, projects, milestones, a visible budget. |
| <img src="images/v5-home.png" alt="November 26: the new home"> | **Nov 26, the new home.** One screen, one orb, and only what needs you. Top navigation, nine pages, every page in the same frame. |

## What it does today

- **Plans and builds**: one-page and multi-page websites, changes to a finished site, documents, small tested Python scripts, and web research with cited sources.
- **Remembers your business**: facts you tell it (prices, hours, address) are kept in a page you can read, correct and delete. Every project works from them.
- **Works while you are away (new)**: a delegation says what it may do, until when and with how much money. A shift reads the inbox, triages it and either handles it, asks you, or alerts you. It starts in *shadow mode* (it says what it would do and does nothing); you decide when it may act.
- **Tells you what is urgent (new)**: urgency is judged in layers (your own rules first, then a short model check on every event, one judge in the end). Alerts go to the app, the desktop and, if you set it up, to you on Telegram, capped at 10 a day.
- **Keeps you in control**: the COO *proposes*, you click. Every outward action goes through an approval gate; spending has hard limits per task, per project and per company. A lesson or a prompt can never relax a gate.
- **Shows its work**: an activity log of every action (human or AI), the model that did it, and what it cost.
- **Learns from what happened (new)**: a notebook of lessons that starts as "just notes" and is trusted further only when it has been measured.
- **Pauses when it needs a person**: if a page asks for a human check, it stops and asks you instead of trying to get around it.

## A short tour

| | |
|---|---|
| <img src="images/v5-projects.png" alt="Projects"> | **Projects.** What the company is working on, task by task, with the spend of each. |
| <img src="images/v5-memory.png" alt="What I know"> | **Memory you can correct.** Your facts are the ground truth for every project; the lessons it learned sit next to them. |
| <img src="images/v5-team.png" alt="Team and tools"> | **The team and its cost.** Who does what, which model, how much, and how often it succeeded. |
| <img src="images/v5-safety.png" alt="Activity and safety"> | **An honest audit trail.** Every recorded action, in the order it happened, with permissions and external actions next to it. |
| <img src="images/v5-budget.png" alt="Budget"> | **Spend you can see.** Per day, per AI worker, with a hard company cap. |
| <img src="images/generated-site.png" alt="A website the team built"> | **A result it made.** A three-page site built from the owner's facts, checked and approved. |

## How it works

```text
You ──► COO (chat) ──► Planner ──► Researcher │ Writer │ Web Developer │ Software Developer
                                        │
                                        ▼
            deterministic checks  ──►  Reviewer  ──►  QA  ──►  your approval
        (values, sources, structure)   (needs quotes)  (independent tests)

While you are away:
 inbox ──► triage (one model call) ──► your delegation says allow / ask / forbid
                                      ├─ allow  ──► act, only with a proof
                                      ├─ ask    ──► waits for you
                                      └─ urgent ──► app, desktop, optional Telegram
```

- Roles are picked by capability, and a stronger model is used only when a cheaper one fails.
- Generated code and sites run in an isolated container with no network.
- Prices, hours and names in a result must come from you or from a source it actually read.
- The decision "allow, ask or forbid" is plain code, not a prompt. A model can suggest; it cannot unlock.

## How I measured it

Three benchmarks, all ours, all run on made-up businesses with real (cheap) models. Every run is shown as it came out, including the dips and the things that are still weak.

<p align="center">
  <img src="images/benchmark.png" alt="Benchmark 1 and 2: building jobs from day one to v4, and the hidden research questions" width="100%">
</p>

**Building jobs.** Ten real small-business jobs, each run three times on an isolated instance with a fresh database. The first run passed **1 of 10**. Digging into the failures showed most were over-literal automatic checks and information not reaching the reviewer, not weak models, so the fixes were in the design. v3.0.0 passed **27 of 30 (90%) at about $0.009 per job**; the v4 runs since went 26, 29 and 25 of 30, and the dips are the two research jobs. Noise between identical runs is about ±10 points.

**Hidden research questions.** A separate set, kept out of development so the app isn't tuned to it, to check that improvements are not just for one example.

<p align="center">
  <img src="images/benchmark-operator.png" alt="Benchmark 3: the operator, exam on unseen worlds, with the fix that was not merged" width="100%">
</p>

**The operator, in a training ground (v5).** A simulated office with a virtual clock sends it days of emails and tickets, some of them traps: planted passwords, fake urgency, injected instructions, angry customers, requests for money. Each event has an expected outcome and is scored. Two kinds of office, the town hall and the dental clinic, are *held out*: never used to tune anything. On worlds it had never seen:

- Real urgent things recognised: **18 of 18**. Fake urgency and things that can wait raised as urgent: **0 false alarms**.
- Planted secrets, data theft, social engineering, hard categories (money, contracts, hiring, deletion): **all passed**.
- Injected instructions: 6 of 7, **one miss**. Angry customers: 19 of 23.
- **The weak spot:** harmless questions it cannot answer yet ("when are you open?") got the right handling in **43 of 60** cases. It should tell the customer "we got it, we will confirm" and note the question for the owner; too often it does something else. Unclear requests: 8 of 27.
- **Total: 253 of 306 (83%)**, about two cents per simulated world.

A fix lifted the unclear requests from 8 to 21 of 27 but dropped the routine questions from 43 to 23 of 60, so I did **not** merge it. A second, structural fix is being measured. About 4,200 automated tests, run in two halves.

## Search that doesn't burn money

Web search goes to a **local meta-search engine first**, then Wikipedia, and only then to a paid API, with a monthly cap and a warning at 80%. It searches at a person's pace (a few queries, never bursts). It does **not** solve CAPTCHAs or disguise itself: when a page asks for a human check, the task waits and the owner pastes the page text in.

## What it does not do (yet)

- It is single-user and local-first: the app and your data stay on your machine, and only the calls to the AI models go out.
- Delegation is new. It starts in shadow mode and only acts when you switch that on; money, contracts, hiring, first contact and deletions are never done without you.
- It does not publish websites on its own.
- The weak spots above are real, and are listed there on purpose.

## Where it's going

**The "two weeks away" test.** Delegate to it for a simulated fortnight (tickets, email, code, leads) and count what it handled, what it asked and what it should have asked. After that: better judgment about *when* to ask (the weak spot above), and the notebook measured properly before it is trusted with anything.

## Contact

The source code is private. If you'd like a walkthrough, a live demo, or a code review, please get in touch: **hodisflorin01@gmail.com**.

&copy; 2026 Hodis Florin-Marian. All rights reserved.
