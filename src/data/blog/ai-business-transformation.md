---
author: Evgeni Rusev
pubDatetime: 2026-12-02T07:30:00Z
title: "AI Business Transformation: Real Project Examples of AI in Production"
slug: ai-business-transformation
featured: false
draft: false
tags:
  - ai-strategy
  - ai-in-production
  - ai-transformation
  - human-in-the-loop
  - ai-use-cases
ogImage: "../../assets/images/posts/ai-business-transformation.png"
description: "Only about 1 in 8 companies get significant value from AI so far. Why the rest stall, what 'in production' really means, how we take AI from idea to production, and five projects running today."
---

![AI Business Transformation: five real projects of AI in production](../../assets/images/posts/ai-business-transformation.png)

Most companies have tried AI by now. Far fewer have AI their business actually depends on: running on real data, inside real systems, used by real people every day.

This post is about that gap: why AI is worth the effort, why so few companies get significant value from it so far, how we get AI into production at [Tecknoworks](https://tecknoworks.com), and five projects that are running in production today, with what changed for the people who use them.

## Table of contents

## Why AI Transformation

AI pays off in three ways, and most companies only aim it at one of them.

In the latest Wharton-GBK study of 1,416 enterprise leaders, 52% say AI's main job is productivity and cost; only 22% name growth ([Wharton-GBK, 2026](https://ai.wharton.upenn.edu/wp-content/uploads/2026/10/Wharton-GBK-AI-Adoption-Report_Exec-Summary_FINAL.pdf)). Efficiency is real, but it's only one of three kinds of value:

- **Efficiency: the same work with less time, cost and errors.** Capital One built an assistant for its auditors that, by the bank's own account, cut quality errors by 85% and saved an estimated 5,000 hours across 30 auditors in a few months. One task went from five hours to three minutes ([MIT Sloan Management Review, 2026](https://sloanreview.mit.edu/article/ai-is-thriving-at-capital-one)).
- **Growth: more output, new products, better service.** Anthropic interviewed people at 58 enterprise customers about roughly 300 uses of AI. 55% of those uses added value through more output; only 19% through cutting costs ([Anthropic, 2026](https://www.anthropic.com/research/working-with-ai)).
- **Better decisions: sharper, faster calls on pricing, risk and planning.** In Gartner's 2026 survey of 204 finance leaders, 31% report major value from AI aimed at decision quality, against 17% from AI aimed at productivity ([CFO Dive, 2026](https://www.cfodive.com/news/finance-ai-spending-stuck-efficiency-gains-gartner-warns/825736/)).

The growth side shows up in returns, too. In the Wharton-GBK data, departments that track a growth measure report strongly positive returns 35% of the time, against 13% for departments that track efficiency only.

## The Challenge

**Only about 1 in 8 companies get significant value from AI so far.** In October, Gartner reported that 13% of 2,002 CIOs say their enterprise has realised significant or transformational value from AI ([Gartner, 2026](https://www.gartner.com/en/newsroom/press-releases/2026-10-19-gartner-survey-finds-only-13-percent-of-cios-say-their-enterprise-has-realized-significant-or-transformational-value-from-ai)). In January, PwC's survey of 4,454 CEOs landed on almost the same number: 12% say AI delivered both cost and revenue benefits ([PwC, 2026](https://www.pwc.com/gx/en/news-room/press-releases/2026/pwc-2026-global-ceo-survey.html)). Two studies, two definitions, the same answer.

That doesn't mean the rest get nothing. [BCG](https://www.bcg.com/press/30september2026-ai-starting-to-pay-off-companies-generate-value) puts the share of companies generating some value at about half. But "some value" and "value the business is built around" are very different things.

So what holds companies back? Across eight 2026 studies, the reasons fall into three groups: people, process, and data and tech.

| | What holds it back | The evidence |
|---|---|---|
| **People** | Change isn't managed | Only 29% have fully implemented AI change management (Kyndryl Readiness Report, 2026) |
| | Skills lag the tools | Insufficient worker skills are named the biggest barrier ([Deloitte, 2026](https://www.deloitte.com/us/en/what-we-do/capabilities/applied-artificial-intelligence/content/state-of-ai-in-the-enterprise.html)) |
| | No owner, no operating model | Only 13% run a defined human-AI operating model ([HFS Research with EY, 2026](https://www.hfsresearch.com/research/operating-model-tipping-point)) |
| **Process** | Bolted onto old workflows | Only 17% redesign or remove work before adding AI ([HFS Research with EY, 2026](https://www.hfsresearch.com/research/operating-model-tipping-point)) |
| | Aimed at the wrong problems | The most-pursued use cases aren't the ones paying back ([Gartner, 2026](https://www.gartner.com/en/newsroom/press-releases/gartner-survey-finds-only-22-percent-of-organizations-have-successfully-scaled-ai-across-multiple-business-units)) |
| | Value not tied to the P&L | Only 14% of CEOs have defined the P&L impact of all their AI initiatives (BCG CEO survey, July 2026) |
| **Data & tech** | Data isn't AI-ready | Only 8% say their data is fully AI-ready at scale ([Dun & Bradstreet, 2026](https://www.dnb.com/en-us/newsroom/press-releases/dnb-survey-finds-ai-returns-stable-for-most.html)) |
| | Old systems don't connect | 28% name legacy-system integration a top barrier ([RSM, 2026](https://rsmus.com/newsroom/2026/rsm-survey-middle-market-embraced-ai-now-comes-hard-part.html)) |
| | Output can't be trusted at scale | Checking AI's work is the most-mentioned bottleneck: 101 of 437 mentions ([Anthropic, 2026](https://www.anthropic.com/research/working-with-ai)) |

Two things stand out. First, people aren't refusing AI: only 7% of employees describe themselves as resistant (Wharton-GBK). They're not being brought along. Second, almost none of the nine reasons is about the model. The model is the part that works. Everything around it is where companies stall.

## What "In Production" Means

![Demo or pilot vs production: on its own, AI runs on sample data, in a test environment, with a few users. In production the same AI is connected to the business: your real data, your real systems, your real people](../../assets/images/posts/ai-business-transformation/pilot-vs-production.png)

A lot of AI work today is demos and pilots. They're useful, but on their own they don't change how a business runs.

A pilot is self-contained: sample data, a test environment, a few enthusiastic users. In production, the same AI is connected to the business. It runs on your real data, with all its gaps and exceptions. It works inside your real systems, not on a copy or an export. And your real people use it as part of their normal day.

<p class="callout">AI in production is AI your business depends on.</p>

That's the bar for every project later in this post.

## How We Get AI into Production

Companies come to AI from one of two places, so there are two ways to start.

![Two ways to start: Value Discovery (about 4 weeks) when you don't know where to start, ending in a roadmap; Live in Six Weeks when you know the use case: a 2-week Build Blueprint, then a 4-week production rollout. Every use case on the roadmap runs through Live in Six Weeks](../../assets/images/posts/ai-business-transformation/two-ways-to-start.png)

### When you don't know where to start: Value Discovery

Some companies know they need AI but don't know where it would pay off. That's exactly where the "aimed at the wrong problems" and "value not tied to the P&L" reasons come from. For them we run Value Discovery, which takes about four weeks.

It starts with the people who do the work, not with the technology:

- **Capture.** Problems and ideas from across the business, gathered in our Innovation Portal.
- **Measure.** AI process mining connects to the system logs to show how work actually runs, and we gather the data points behind each problem.
- **Map.** Each process as it runs today and as it should run, which roles change, and what could go wrong, in a risk register.
- **Prioritise.** Use cases ranked and sorted into the three kinds of value: efficiency, growth and better decisions.
- **Roadmap.** What to do, in what order, with the investment and the expected return.

For [a mid-market manufacturer](/case-studies/pain-points-to-funded-roadmap/), that meant 31 problems found and ranked, 16 use cases prioritised, 13 proposals each with a build-or-buy call and the redesigned process, and a two-year roadmap backed by a multi-million, four-year value case against a mid-six-figure first-year investment. The first build from that roadmap is now in production; it's the first project below.

### When you know the use case: Live in Six Weeks

Others already know what they want to build. For them, and for every use case that comes off a Value Discovery roadmap, we run Live in Six Weeks: about two weeks of Build Blueprint, then about four weeks of production rollout.

We don't want to spend months before anyone sees a result, so the Build Blueprint front-loads everything that usually derails a rollout: a working prototype on your real data, co-designed with the people who'll use it; the change and adoption plan; the architecture, a risk register, the specifications and the infrastructure; and a production-readiness scorecard with an estimate. Once those are de-risked, the rollout is the straightforward part: the use case goes live on your systems and is measured against the result agreed at the start.

## Example Projects in Production

Here are five projects from our own work at Tecknoworks: systems we built with our clients (and one for ourselves) that are running in production today. The screenshots and demo videos come from a showcase app we built to walk through them, with synthetic data in place of the clients' real data.

### Finance AP/AR: from keying invoices to approving them

**Efficiency · a mid-market manufacturer**

This is the first build from the manufacturer's roadmap, [automating its finance AP/AR](/case-studies/automating-finance-ap-ar-with-ai/). The finance team hand-keyed 300 to 400 purchase invoices a month, chased approvals over email, split remittances of up to 30 pages line by line, and edited retailer EDI files by hand. Every invoice passed through someone's hands at six points. An invoice-scanning tool bought years earlier had been abandoned, because supplier item names never matched the names in the ERP.

![Before: every invoice and order passed through someone's hands. An invoice arrives by email; the finance team opens, sorts and routes it, prints, signs and scans it, keys it into the ERP field by field, and chases approval by email before posting. Six steps done by people, with pain points flagged](../../assets/images/posts/ai-business-transformation/ap-ar-before.png)

We redesigned the process first, then automated what was left. AI now reads each invoice with a confidence score per field, blocks duplicates, matches the supplier and the purchase order, and routes anything without a PO to the right manager for a one-click approval. A person in finance reviews every draft before it's posted. Nothing is posted automatically.

![After: AI does the routine; people make the calls. AI reads the invoice, matches the supplier and runs a three-way match; a manager approves invoices without a PO in one click; the finance team reviews the draft and posts. Two steps done by people](../../assets/images/posts/ai-business-transformation/ap-ar-after.png)

<video src="/images/posts/ai-business-transformation/ap-ar.mp4" poster="/images/posts/ai-business-transformation/ap-ar-poster.jpg" controls muted playsinline preload="none" aria-label="AP/AR demo: an invoice and an order walked through reading, matching, approval and review" style="width:100%;height:auto;aspect-ratio:16/9;border-radius:0.5rem;background:#f5f3f8;"></video>

**Result:** about 80% of the manual AP/AR work is gone, with about 90% fewer errors, and every invoice is still reviewed by a person.

### Data extraction: from hunting through PDFs to reviewing answers

**Efficiency · a global consultancy serving mining companies**

The client provides operational intelligence on hundreds of mines ([full case study](/case-studies/mining-intelligence-data-extraction/)). Its analysts searched thousands of PDFs by hand for each data point: a figure buried in a table on page 47, then the next document, and the next.

![Before: analysts searched a PDF library, opened document after document, hunted for each figure and typed it into the mine record by hand. Four steps done by people, with pain points flagged: thousands of PDFs, falling behind, source hard to trace](../../assets/images/posts/ai-business-transformation/mining-extraction-before.png)

AI now reads the documents and pre-fills each field with a confidence score and a link to the exact source, so analysts review and accept instead of searching and typing. More than 500 unit-conversion rules keep the numbers consistent.

![After: AI reads the documents, extracts the data points with a confidence score and source page, and validates and standardises units; analysts review and accept, a senior reviewer approves, and the mine record is updated, traced to its source. Two steps done by people](../../assets/images/posts/ai-business-transformation/mining-extraction-after.png)

<video src="/images/posts/ai-business-transformation/mining-extraction.mp4" poster="/images/posts/ai-business-transformation/mining-extraction-poster.jpg" controls muted playsinline preload="none" aria-label="Data extraction demo: documents in, AI pre-fills each field with a confidence score and its source, an analyst reviews and accepts" style="width:100%;height:auto;aspect-ratio:16/9;border-radius:0.5rem;background:#f5f3f8;"></video>

**Result:** over 80% less manual data gathering, every value traceable to its source, and two weeks from kickoff to production.

### Data classification: from row by row to minutes

**Efficiency · the same consultancy, a second workflow**

In the second workflow ([full case study](/case-studies/mining-ai-data-classification/)), before any analysis could start, consultants classified every row of a mine's spreadsheets into a standard taxonomy by hand. The same truck breakdown might be "Mech Engine" in one file and "Avería mecánica del motor" in another. It took days on every engagement.

![Before: consultants opened each site spreadsheet, decoded terms across five languages and classified every row by hand before the analysis could start. Three steps done by people, with pain points flagged: no common format, many languages, days per engagement](../../assets/images/posts/ai-business-transformation/mining-classification-before.png)

Now a consultant uploads a file, maps the columns, and AI classifies everything across languages. Consultants see every suggestion and accept or override it; nothing is final without a human decision.

![After: a consultant uploads the file and maps the columns; AI translates and classifies every row against the taxonomy; the consultant accepts or overrides each suggestion before the data is ready for analysis. Two steps done by people](../../assets/images/posts/ai-business-transformation/mining-classification-after.png)

<video src="/images/posts/ai-business-transformation/mining-classification.mp4" poster="/images/posts/ai-business-transformation/mining-classification-poster.jpg" controls muted playsinline preload="none" aria-label="Data classification demo: upload a file, map the columns, AI classifies every row across languages, a consultant accepts or overrides" style="width:100%;height:auto;aspect-ratio:16/9;border-radius:0.5rem;background:#f5f3f8;"></video>

**Result:** about 80% less manual work, classification in minutes instead of days, and 94% accuracy at category level, up from a 56% starting point.

### Chat to your data: from waiting for a report to asking

**Better decisions · a project in production, kept abstract**

Data sat across many systems, and every business question meant a request to a developer or analyst, then a wait.

![Before: business teams asked by email or ticket, waited in the data team's backlog while analysts exported from each system, merged a spreadsheet and sent back a chart, often too late. Four steps done by people, with pain points flagged: days in the queue, numbers disagree, definitions drift](../../assets/images/posts/ai-business-transformation/chat-to-data-before.png)

We brought the data into one model, and people now ask questions in plain English. Every answer shows the query it ran and the sources it used, and only returns data the person is allowed to see. Recurring questions run as a scheduled report.

![After: business teams ask in plain English; an AI agent over one data model maps the question to business terms, writes and runs a read-only query, and answers with a chart, showing the query and source; people decide with the source in front of them. One step done by people](../../assets/images/posts/ai-business-transformation/chat-to-data-after.png)

<video src="/images/posts/ai-business-transformation/chat-to-data.mp4" poster="/images/posts/ai-business-transformation/chat-to-data-poster.jpg" controls muted playsinline preload="none" aria-label="Chat to your data demo: a plain-English question answered with a chart, the query and its sources, then a scheduled report" style="width:100%;height:auto;aspect-ratio:16/9;border-radius:0.5rem;background:#f5f3f8;"></video>

**Result:** answers 90% quicker, and decisions made on the spot instead of after the wait.

### Marketing Factory: from one newsletter to one version per prospect

**Growth · live inside Tecknoworks, for our own marketing**

The last one we run ourselves. Market news used to turn into one generic piece for everyone, days or weeks after the news broke.

![Before: news broke, an expert noticed it maybe, wrote one piece for everyone and posted it hoping prospects would read it. Four steps done by people, with pain points flagged: big events only, days to weeks, not about them, no one in mind](../../assets/images/posts/ai-business-transformation/marketing-factory-before.png)

Now AI picks up signals from the news, matches each one to our expertise and to each prospect's profile, and drafts a piece; any numbers in it are computed by code, not written by the model. One of our experts checks the story, and then every matched prospect gets their own version.

![After: news flows into a signal store; AI matches each signal to our expertise and to each prospect, drafts a version per prospect with numbers computed by code; an expert checks and approves once, and each prospect reads their own version. One step done by people](../../assets/images/posts/ai-business-transformation/marketing-factory-after.png)

<video src="/images/posts/ai-business-transformation/marketing-factory.mp4" poster="/images/posts/ai-business-transformation/marketing-factory-poster.jpg" controls muted playsinline preload="none" aria-label="Marketing Factory demo: a market signal matched to prospects, a drafted story checked by an expert, one version per prospect" style="width:100%;height:auto;aspect-ratio:16/9;border-radius:0.5rem;background:#f5f3f8;"></video>

**Result:** from signal to send in under 48 hours, with one tailored version per prospect instead of one piece for all.

## What We Learned

Across these projects, the model was never the hard part. What made them work was everything around it, and each lesson answers one of the groups of reasons from [the challenge](#the-challenge).

**People: design for review and adoption.** In every project above, a person makes the call: the finance team posts, analysts accept, experts check. That's what lets people trust the system enough to use it every day. And adoption is part of the build: the change and adoption plan sits in every Build Blueprint, and teams are trained to run the system themselves.

**Process: redesign before you automate.** Start from the problems worth solving, which is what Value Discovery is for. Then remove the steps that don't need to exist before automating the rest. In the AP/AR project, the steps done by people went from six to two.

**Data and tech: build the trust layer.** Confidence scores, source citations and validation on every answer, so people can check an answer quickly instead of redoing it. When checking AI's work is the most-mentioned bottleneck, the check is what you design for.

<p class="callout">The AI was the easy part. The trust layer is what made it work.</p>

## Where to Start

Your next step depends on one question: do you already know the use case?

If you don't, start small anyway. Pick one process that eats a lot of time, talk to the people who run it, and map how it actually runs, not how it's supposed to. That alone usually shows where AI would pay off and which steps shouldn't exist at all. If you want help doing that across the business, that's what Value Discovery is for.

If you already know the use case, the question is how to get it live without a long pilot that never ends. That's what Live in Six Weeks is for.

Either way, I'm happy to talk it through: reach out on [LinkedIn](https://www.linkedin.com/in/evgeni-rusev-24636017b/) or through [tecknoworks.com](https://tecknoworks.com/contact).
