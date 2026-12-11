---
layout: "article"
lang: "en"
slug: "intro"
title: "Introduction: from using AI to managing agents — summary"
desc: "Summary of the introduction: the difference between a chat assistant, a fixed workflow and an agent, what changes in the work, why the human keeps the goal and the responsibility, and a short exercise to pick one task."
og: "/og-intro.png"
available: [ar, en]
permalink: "/en/intro.html"
---

<p class="lead">The book does not open with "how do I use AI?". It opens with a harder question: what result do I want, how much of the work can I hand to a system, and how will I check what it did?</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Three questions before handing over any work" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">What result do I want</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">and who uses it</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">How much do I hand over</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">and what stays mine</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">How will I check</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">what it actually did</text>
</g></svg>
<figcaption>Drawn for this site: the three questions the introduction opens with before any work is delegated.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 300" role="img" aria-label="Three levels: chat, workflow, agent" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="15">
<rect x="30" y="40" width="200" height="90" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="70" text-anchor="middle" fill="#0d3b66" font-weight="700">Chat</text>
<text x="130" y="95" text-anchor="middle" fill="#33414f">you drive every step</text>
<text x="130" y="115" text-anchor="middle" fill="#5b6773" font-size="13">write, summarise, ask</text>
<rect x="280" y="40" width="200" height="90" rx="10" fill="#eef5f9" stroke="#1d7874"/>
<text x="380" y="70" text-anchor="middle" fill="#0d3b66" font-weight="700">Workflow</text>
<text x="380" y="95" text-anchor="middle" fill="#33414f">steps fixed in advance</text>
<text x="380" y="115" text-anchor="middle" fill="#5b6773" font-size="13">rules that run in order</text>
<rect x="530" y="40" width="200" height="90" rx="10" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/>
<text x="630" y="70" text-anchor="middle" fill="#0d3b66" font-weight="700">Agent</text>
<text x="630" y="95" text-anchor="middle" fill="#33414f">chooses tools and steps</text>
<text x="630" y="115" text-anchor="middle" fill="#5b6773" font-size="13">within limits it was given</text>
<path d="M240 85H270" stroke="#8aa4b8" stroke-width="2" marker-end="url(#en)"/>
<path d="M490 85H520" stroke="#8aa4b8" stroke-width="2" marker-end="url(#en)"/>
<defs><marker id="en" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<text x="380" y="180" text-anchor="middle" fill="#0d3b66" font-weight="700">Independence grows to the right</text>
<text x="380" y="205" text-anchor="middle" fill="#5b6773" font-size="14">and the further it grows, the more you need limits, review and a record</text>
<line x1="40" y1="230" x2="720" y2="230" stroke="#e2e8ee" stroke-width="2"/>
<text x="40" y="255" fill="#5b6773" font-size="13">Rule of thumb: start with the simplest thing that reaches an acceptable result</text>
</g></svg>
<figcaption>Drawn for this site: the progression the introduction sets out, from chat to workflow to agent.</figcaption>
</figure>

## From a single tool to a way of working

One tool improves one step: drafting a reply, ordering ideas, pulling points out of a file. A system connects that step to a larger goal. It starts with a customer message, gathers order information, sorts the question, drafts a reply, and then puts it in front of a person to review. The value does not come from how many tools you own. It comes from the work moving between them clearly, with nobody losing track of who is responsible along the way.

The book warns about the reverse. Adding AI to a process nobody understands tends to speed up the confusion rather than settle it. If you cannot describe how requests are handled today, adding an agent will not make the process sound.

## Chat, agent and workflow

The first part separates three things that get mixed up constantly. A language model is the technology that produces output suited to its context. A chat assistant is an interface for talking to it in messages: it explains, writes and summarises, but it does not become an agent just because an answer sounds clever or confident.

An agent is a system given a task to complete, able to use tools or services outside the conversation: search a data source, create a record, send a request to another system. It picks its tools according to the state of the task, inside limits and instructions it was given.

A traditional workflow is a set of steps fixed in advance. It can include a language model in one step, for summarising or sorting, without the whole system becoming an agent. The real difference is not whether AI is involved. It is who chooses the next step: fixed rules, or a system deciding inside the authority it was granted.

The book also points out that these boundaries are not named the same way on every platform, so a product name proves nothing. Ask instead: does the system choose its tools? Does it receive the result of what it ran? Can it change its plan or stop? Who approves actions that have consequences? One practical distinction the book keeps making is between an agent proposing an action and the action actually happening, because calling a tool does not by itself mean anything was done.

## What changes in the work

When a person hands a step to a system, the effort moves rather than disappearing. Time spent on repeated drafting and moving data between screens falls. Time spent defining what is wanted precisely, reviewing exceptions, correcting instructions and watching quality rises. Responsibility does not vanish either. It moves from performing every action by hand to designing the process and keeping an eye on it.

The book defines productivity as an improvement in the result the work actually cares about, counting time, cost, errors and rework. Dozens of drafts the team rewrites are not productivity. A routine step that got shorter but added risk or long reviews may not be a gain at all.

Tasks also differ in what a mistake costs. Suggesting a headline for a post is easy to review. Sending a message to a customer or changing account details has a direct effect. The bigger the consequence, or the harder the undo, the narrower the authority should be and the more the work needs approval or a check.

## The human sets the goal and carries the responsibility

An agent does not decide on its own what matters to your project. A person sets the result, explains the context that is not in the data, decides the acceptable limits, and stays responsible for outcomes that touch customers, money or reputation. This is not a temporary job until the system gets smarter. It is part of the design.

A manager has to turn general expectations into conditions that can be checked. "Fast customer service" specifies nothing. "Sort the message, extract the order number if there is one, draft a reply based on the returns policy, and do not send before a person reviews it" makes the stages and the limits explicit, and that description itself needs testing.

Part of the job is knowing when the system should stop. When the data conflicts, when a customer asks for an exception, or when an action is not easy to undo, there should be a clear way to hand the case to a person. A handover is not automatically a failure. It can be the correct result from a system that knows the edge of its authority.

## Realistic expectations before delegating

An agent is not an employee who understands the intent of the business automatically, and not a box that guarantees every output is right. It can misread a request, rely on too little information, or use a tool at the wrong moment, and a small error can multiply when it runs on through several steps unchecked. Delegation is therefore gradual: a narrow task, checkable output, then wider permissions once experience shows the quality holds.

Not every problem needs an agent either. Systems with more independence can cost more time and money, while a fixed workflow gives consistency and predictability on clear tasks. Agents suit open cases where the number of steps is hard to predict or the path cannot be fixed in advance. Measuring success by counting agents is a mistake: one agent doing a clear job can be more useful than a set of them passing each other conflicting output.

## Two hypothetical examples

A small shop wants to answer shipping questions. It starts with an assistant drafting replies from a written policy, with a person reviewing before anything is sent. If a question needs the status of a specific order, a tool that reads the shipment data is added. Sending compensation or changing a delivery address stays under human approval at first. Authority grows from writing to looking things up, and does not jump to money.

A content team receives far more topic suggestions than it can use. A fixed workflow that saves each suggestion to a table and notifies the editor is enough, with a model used in the sorting step. An agent that chooses its own tools only becomes necessary when the task requires searching several sources, working out what is missing, and proposing the next step.

## Map of the book

The book starts by building an understanding of what an agent is and how a manager should think about delegation and results. It moves on to shaping a flexible digital team, writing instructions that can be tested, and choosing tools and connecting them to data and systems. It then puts those ideas into commercial operation and into assessing service or income opportunities without assuming guaranteed profit, before turning to risk, measurement and a full worked project, and finally to the skills that will serve a manager as the tools change.

## A short exercise: pick one task

The book suggests a short exercise. Choose work you repeat, and write five answers.

1. What is the final result you want, and who will use it?
2. What are the current steps, and which of them need judgement or knowledge of context?
3. What is the smallest level of help that would test the idea: a conversation, one automated step, or an agent?
4. Which action must the system never take without approval?
5. What signal will you measure, and what kind of error would make you stop the experiment?

The point is not to design a whole team. It is to describe the task as it is and find one place to test safely.

## Summary of the introduction

Managing agents starts from understanding the work, not from collecting tools. Chat helps produce a response, a workflow runs known steps, and an agent has room to choose steps or tools within limits. The person sets the goal, the context and the permissions, reviews actions that carry weight, and carries responsibility for the decision. The value of automation is shown by measuring the result, not by how independent it looks or how fast it answers.
