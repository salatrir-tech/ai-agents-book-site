---
layout: "article"
lang: "en"
slug: "chapter-5"
title: "Chapter 5: choosing tools to build agents — summary"
desc: "Summary of chapter 5: what you are building before you pick a product, three families of tools (ready assistants and model APIs, visual automation platforms, code frameworks), and how to compare cost without mixing units."
og: "/og-chapter-5.png"
available: [ar, en]
permalink: "/en/chapter-5.html"
---

<p class="lead">Before choosing a name from a list, decide what you are building. A language model is the part that understands input and produces text or structured output. A chat interface lets a person talk to it directly. An agent is given a goal and tools it may ask to use, may decide which tool it needs and repeat steps until it reaches a result or a stop condition, and the actual running of the tool stays the responsibility of the system that connects the model to it.</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Three families of tools" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Assistants and APIs</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">fastest to test</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Visual platforms</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">connect existing services</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Code frameworks</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">more control, more upkeep</text>
</g></svg>
<figcaption>Drawn for this site: the three families chapter 5 compares.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Three units that must not be mixed in a cost comparison" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">What the platform counts</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">runs or credits</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">What the provider counts</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">model calls</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Review time</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">often the largest line</text>
</g></svg>
<figcaption>Drawn for this site: the three units chapter 5 separates before comparing cost.</figcaption>
</figure>

## Model, chat, agent, workflow

A workflow is a sequence of steps the system runs in an order or by rules fixed in advance. It may contain an AI step, and that step does not turn the whole flow into an agent. In a hypothetical shop order, the arrival of an order may trigger recording it, sending a confirmation and creating a packing task; the path is known and needs no model to decide the next step. A customer service agent, by contrast, may need to read an ambiguous message, search for the order number and then choose the right lookup tool, and that part contains a decision during execution.

The two can be combined: fixed rules for transport, recording and approvals, and an agent in a narrow place that needs language interpretation or a choice between alternatives. You do not start with a team of several agents just because the task name sounds large, because more agents add coordination, time, cost and extra failure patterns. Try one model step first, then one agent with limited tools, and move to coordinating several agents only when testing shows the task needs separate specialisms, different permission boundaries or parallel processing.

## Three families of tools

### Ready assistants and model APIs

The usual entry point is a chat application used without programming, and a platform may also offer connections to services or an API that lets your own program send requests to the model and receive its results. With a ready application, the product is chosen by task and environment; with an API, you become responsible for building the part that sends requests and handles tools and results.

Do not confuse what a chat interface can do with what an API or a specific agent feature can do, because what one of them can do does not carry over automatically to the other. The chapter gives examples of the distinction: workspace agents in ChatGPT are available on certain business plans and differ from ordinary chat; in Claude the ready interface differs from the programmatic integration and some connectors may be experimental; in Gemini the personal app's tasks (with limits and restrictions on work accounts) differ from the API where the host application runs the functions. The practical question: do I want an assistant for personal use, an integration I build, or a feature available to my organisation's account?

This family suits testing an idea quickly, writing instructions and limited tasks that do not need a complex flow between many systems. Its limits appear when you need controlled repetition over many records, precise conditions, a single operating log, or full control over what happens after a tool call. A conversation with the model does not mean the outside action happened; check its effect in the target system.

### Visual automation platforms

Platforms such as n8n, Make and Zapier let you build flows that connect applications as visible steps: a starting point (a form or message arriving), then actions and conditions (read a record, send an alert). They suit connecting existing services quickly and seeing the order of steps instead of writing a whole program.

A visible path is not necessarily an agent: if every event leads to a known series of steps, it is traditional automation even when one step summarises with a model. An agent is added when there is a task that fixed rules cannot handle, such as interpreting a free description and then choosing an action from a fixed list, while the rest of the flow stays fixed and the agent is not given wider permissions than that spot needs.

Each platform counts differently: executions in n8n, credits in Make, tasks in Zapier. Do not compare two numbers before knowing what each one counts, and count the number of flow runs, the number of steps and any separate consumption from the model provider, because the platform price alone does not reveal the cost of running an agent.

### Code frameworks

A framework is a library or development environment in which a programmer defines how the task moves between steps, what data stays stored, and when the model or a tool is called. It does not necessarily grant the model any authority and does not supply every outside service automatically: you choose the model provider, set up the connection and the tools, test the code and monitor it.

The chapter gives two examples. <strong>LangGraph</strong> is a low-level framework for building stateful applications, where the process is represented as a graph: nodes run steps, edges define transitions, and a shared state carries the data, with the option of mixing deterministic code steps with model-driven ones and keeping state and pausing for human review. It helps when you need branches, retries or resuming from an earlier point, but it needs programming skill, model provider setup, tests and maintenance. <strong>CrewAI</strong> is a Python framework focused on coordinating agents with specialised roles or tasks, with the ability to define the work flow, its state and its branches. Choosing between them is not a contest with one winner; it depends on the team's skills and the shape of the task.

The chapter also warns about practical details: a library may be free while the hosting and monitoring services around it are separate, a self-hosted version of a visual platform adds security and operating responsibility, and having a flow does not mean every step inside it is a separate agent. Licences and plans change, so read them on their official pages.

## Comparing cost without mixing units

The chapter's approach is to write the units first: what the platform counts, what the model provider counts, and what your own work costs. Then estimate a realistic month, not a perfect one: how many runs, how many steps each, how many model calls per run, and how much review time a person spends.

Three traps are named. Comparing a subscription price with a per-use price as if they were the same thing. Forgetting the review and correction time, which is often the largest line. And assuming the cheapest option at low volume stays cheapest as volume grows, or the reverse.

## Chapter summary

Decide what you are building before naming a product: a model step, a workflow, a single agent or a coordinated set. Ready assistants and APIs are the fastest way to test; visual platforms connect existing services and make the order visible; code frameworks give control over state, branches and pauses at the cost of programming and maintenance. Whatever the family, check what the platform counts, what the provider counts, and what the person reviewing the output costs, and verify plan and licence details on the official pages rather than from a summary.
