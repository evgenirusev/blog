---
author: Evgeni Rusev
pubDatetime: 2026-11-28T07:30:00Z
title: "Microsoft Ignite 2026: My Takeaways"
slug: microsoft-ignite-2026-company-brain
featured: false
draft: false
tags:
  - company-brain
  - microsoft-ignite
  - ai-strategy
  - ontology
  - ai-transformation
ogImage: "../../assets/images/posts/microsoft-ignite-2026-company-brain.png"
description: "My takeaways from the Microsoft Ignite 2026 keynote and Microsoft IQ, one place for everything a company knows: what consolidates into it, what still needs a custom build, and what stays hard."
---

![Microsoft Ignite 2026: My Takeaways — magenta, violet and coral light ribbons merging into one point over a dark navy grid](../../assets/images/posts/microsoft-ignite-2026-company-brain.png)

The announcement that caught my attention at the [Microsoft Ignite 2026 opening keynote](https://www.youtube.com/watch?v=ZR4v1c4CClc) was Microsoft IQ: one place for everything a company knows, with people and agents working from it. It's a big play from Microsoft.

Some people, me included, call this a company brain. Microsoft doesn't use the term, but the idea is the same: one shared layer that knows the business, instead of knowledge scattered across systems and people.

These are my takeaways, from my work putting AI into production with clients: what consolidates into this layer, what still needs a custom build, and the two things a new platform doesn't solve on its own.

## Table of contents

## What Microsoft Announced

Microsoft IQ brings a company's context together in one platform. In Judson Althoff's words, [it's "your enterprise context management system that enables you to create these durable business plug-ins that you can use with Copilot and your agentic estate"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=4668s). Underneath it sit Work IQ (Teams chats, email, documents and the rest of the collaboration data), Fabric IQ (the business metrics you've already defined), Foundry IQ (knowledge bases for agents) and Web IQ, plus 350-plus connectors. On top, Agent 365 is ["the control plane that extends your existing governance, identity, security, and management systems to the agents across your enterprise"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=1358s).

![Microsoft IQ as presented at Ignite 2026: Work IQ, Fabric IQ, Foundry IQ, Web IQ and 350+ connectors feed Microsoft IQ, which grounds Copilot and agents, with Agent 365 as the control plane that governs them](../../assets/images/posts/microsoft-ignite-2026-company-brain/microsoft-iq-layers.png)

## What This Layer Solves

Before the software question, it's worth being clear about what this shared layer is for. The problems it solves are ones I hear from clients, often in words like these:

| The pain, in people's words | What it does |
|---|---|
| **"Ask three people, you get three answers."** "Which report is right?" | Each business term is agreed once and connected to the systems that hold the facts, so everyone reads the same numbers the same way. Every answer shows where it came from. |
| **"I answer the same five questions every week."** | People ask it first. Experts answer only what's new, because an answer they've approved isn't asked of them again. |
| **"Is this the latest version? Who has it?"** | One place to find the evidence, the latest version and the person who knows. |
| **"We had this exact problem last year."** | Fix a mistake once, and the whole company stops making it. |
| **Knowledge walks out the door.** | When an expert leaves, their documents, instructions and skills stay. A new hire starts from what the company has already learned. |
| **"Some won't open ChatGPT. Others build their own agents."** | The best people's workflows become visible, and others copy them. |

Put together, there are fewer hand-offs between a question and a decision, so decisions get made close to the work. It also goes after a cost that's easy to miss: nearly 40% of the time AI saves is lost to rework, according to a Workday survey of 3,200 employees who use AI (January 2026).

## Software Converges Into the Brain

The company brain is one of the main AI use cases I see with clients, and the reason is what happens to the software around it.

Much of the traditional software layer converges into a few things: agentic workflows (deterministic and non-deterministic), reading and visualising data, and making decisions. Once a company's knowledge and data sit in one governed place, a lot of what used to be a separate application becomes a workflow on top of the brain.

Satya Nadella said it more bluntly: ["business process applications, apps are just plug-ins to Copilot"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=428s).

The Unilever claims demo showed what that looks like. A person's judgment on one claim didn't stay in a chat thread: ["the next time it comes up the agent knows how to handle it"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=4602s).

## What Still Needs a Custom Build

Not everything consolidates. Custom workflows still need a custom build.

The keynote showed an agent helping one person settle a claim. An application where many roles and users work the same claims is a different thing. We recently built one for a client: a multi-role, multi-user claims processing application with complicated workflows, data segregation between users and roles, and similar requirements. An application like that typically also needs role-based approvals and sign-off limits, a full audit trail, integration with the core policy and claims system, and SLA and escalation rules.

But a lot of basic company organisation operations will consolidate into the brain: the questions and lookups from the table above, and the trackers and reports that every company runs. The line I draw is between the operations every company has and the workflows that are specific to how your business works.

![Basic operations such as trackers, reports, dashboards and internal questions converge into the company brain; a multi-role claims app with data segregation, approvals, audit trail and SLA rules stays a custom build](../../assets/images/posts/microsoft-ignite-2026-company-brain/converges-into-brain.png)

Our clients are really excited about the Microsoft ecosystem offering this. They'd rather reuse their Microsoft licences than commission a custom build, and that way they benefit from the broader ecosystem.

For clients already on Microsoft, reusing what Microsoft is building makes sense most of the time. At Tecknoworks, that means we have to be mindful not to build things Microsoft will build. We do have our own internal version of what Microsoft is providing, for clients who prefer not to be on Microsoft.

## Change Management Is Still Most of the Work

The clearest remark on change management came from a customer. Publicis CEO Arthur Sadoun said: ["it's not enough to have the capabilities, the level of change management you need to bring into the organization is pretty amazing"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=6331s).

We hear this a lot when we interview clients, and the research says the same: **only about 1 in 8 companies get significant value from AI so far**: 13% of 2,002 CIOs say their enterprise has realised significant or transformational value from AI ([Gartner, 2026](https://www.gartner.com/en/newsroom/press-releases/2026-10-19-gartner-survey-finds-only-13-percent-of-cios-say-their-enterprise-has-realized-significant-or-transformational-value-from-ai)), and 12% of CEOs say AI delivered both cost and revenue benefits ([PwC, 2026](https://www.pwc.com/gx/en/news-room/press-releases/2026/pwc-2026-global-ceo-survey.html)).

The reasons fall into three groups: people, process, and data and tech.

- **People.** Change isn't managed: only 29% have fully implemented AI change management (Kyndryl Readiness Report, 2026). Skills lag the tools: insufficient worker skills are named the biggest barrier ([Deloitte, 2026](https://www.deloitte.com/us/en/what-we-do/capabilities/applied-artificial-intelligence/content/state-of-ai-in-the-enterprise.html)). And there's often no owner: only 13% run a defined human-AI operating model ([HFS Research with EY, 2026](https://www.hfsresearch.com/research/operating-model-tipping-point)).
- **Process.** AI gets bolted onto old workflows: only 17% redesign or remove work before adding AI ([HFS Research with EY, 2026](https://www.hfsresearch.com/research/operating-model-tipping-point)).
- **Data and tech.** Only 8% say their data is fully AI-ready at scale ([Dun & Bradstreet, 2026](https://www.dnb.com/en-us/newsroom/press-releases/dnb-survey-finds-ai-returns-stable-for-most.html)). And checking AI's work is the most-mentioned bottleneck: 101 of 437 mentions ([Anthropic, 2026](https://www.anthropic.com/research/working-with-ai)).

None of these goes away because the platform got better. In the keynote's Foundry segment, the explanation of where agents stall was the plumbing: ["identity, authentication, sandboxing, access to data, monitoring … that's where most agents stall"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=5074s). A platform helps with that. It can't redesign your workflows, decide who owns the system, or bring your people along. That's still most of the work.

![The platform helps with the plumbing (identity, sandboxing, data access, monitoring, governing agents); the change, meaning people, process, and data and tech, is still on you](../../assets/images/posts/microsoft-ignite-2026-company-brain/platform-vs-on-you.png)

## The Ontology Problem

The second thing that doesn't go away is the meaning of your data.

Microsoft's pitch for Fabric IQ is that it makes ["all of your metrics that you have already defined"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=4741s) available to agents, ["without having to rebuild your semantics in yet another platform"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=4784s). Chevron's presenter said their demo worked ["without changing any of our data architecture"](https://www.youtube.com/watch?v=ZR4v1c4CClc&t=3077s).

That works when your semantics are already defined and agreed. Often they aren't: the same customer, order or margin means slightly different things in different systems.

Here's where I expect the market to go. Microsoft with Fabric IQ, Databricks and Snowflake will each bring their own ontology or semantic layer, so clients will have to figure out how to map their business onto it. The hard part that remains is **ontology extraction**: working out from your actual data what your business terms are and how they connect. That's unique to every company, because every company's data is messy in its own way. You need data expertise to fix the data before you can convert it into an ontology, and only then do you get one trusted answer instead of several.

![Ontology extraction: messy data, then fix the data, agree business terms, connect them into an ontology, then map it onto a platform semantic layer such as Fabric IQ today, with Databricks and Snowflake expected](../../assets/images/posts/microsoft-ignite-2026-company-brain/ontology-extraction.png)

<p class="callout">The platforms will bring the ontology layer. Extracting your company's ontology from its messy data is still the hard part.</p>

That extraction, and the mapping onto whichever layer a client uses, is where our team helps. We specialise in the main platform-provided ontologies (Microsoft, Databricks and Snowflake), and we also have a vendor-independent ontology.

## To Close

This kind of shared layer is becoming a platform feature, and a lot of the basic operations every company runs will consolidate into it.

What it doesn't change is where the effort goes. Decide which operations are basic enough to live in the brain and which workflows are specific enough to need a custom build. Plan for the change management, because that's still most of the work. And start fixing the data and extracting your ontology early, because whichever layer you map it onto, it has to exist first.

I'm curious: what's the first thing you'd move into your company brain?
