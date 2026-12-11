---
layout: "article"
lang: "en"
slug: "chapter-3"
title: "Chapter 3: designing the digital team — summary"
desc: "Summary of chapter 3: draw the work before naming agents, separate the role from the software that runs it, define handoffs, use a responsibility matrix, and give each role the least permission its task needs."
og: "/og-chapter-3.png"
available: [ar, en]
permalink: "/en/chapter-3.html"
---

<p class="lead">A role is a set of repeated results, responsibilities and permissions tied to one goal. An agent is a technical execution that uses a model, tools and instructions to get some of the work done. So one role may be held by a person and an agent together, and a traditional tool may perform part of a role without being an agent. The confusion to avoid is between "who is accountable for the result?" and "which program runs the step?".</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="The four marks of the responsibility matrix" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Doer</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">who does the work</text>
<rect x="200" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Final approver</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">exactly one per output</text>
<rect x="390" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Consulted</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">asked before deciding</text>
<rect x="580" y="28" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Informed</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">told after it happens</text>
</g></svg>
<figcaption>Drawn for this site: the four marks chapter 3 uses in the responsibility matrix.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="The fields of a role card, written before any agent is built" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Purpose</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">the problem</text>
<rect x="200" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Inputs</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">and their source</text>
<rect x="390" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Outputs</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">and their shape</text>
<rect x="580" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Acceptance</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">how it is judged</text>
<rect x="10" y="142" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Permissions</text>
<text x="95" y="196" text-anchor="middle" fill="#5b6773" font-size="11">what is allowed</text>
<rect x="200" y="142" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Forbidden</text>
<text x="285" y="196" text-anchor="middle" fill="#5b6773" font-size="11">what is not</text>
<rect x="390" y="142" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="475" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Escalation</text>
<text x="475" y="196" text-anchor="middle" fill="#5b6773" font-size="11">when it stops</text>
</g></svg>
<figcaption>Drawn for this site: the role card chapter 3 proposes, filled before anything is built.</figcaption>
</figure>

## Draw the work before the agent names

Start by writing down the flow as it happens today. It may begin with a product question, a note from a customer, or an unusual sales figure. Context is gathered, then a reply, a campaign or an operational task is proposed, then someone accountable reviews the result, then what happened is recorded. That picture shows the handover points worth organising, instead of turning every activity into a separate agent.

Each handover is defined by four things: what the next role receives and in what format, what must be true before it is sent, who receives the result, and what happens when information is missing or conflicting. "Some market information" is not enough. Better is a summary that separates observed facts from assumptions, cites the source and date of each fact, and names the question that remains unanswered.

## Structure and handover relationships

The chapter sketches a model for a small online shop: a human owner, a general coordinator, and roles for research, analysis, marketing, sales, customer service, accounting, data analysis, content writing and project management. That does not mean the project needs eight separate agents. Some roles may be instructions or steps inside a single agent, and the project may not need a role at all.

The human owner sets priorities and approves decisions with commercial or financial weight, or that carry a commitment to a customer. The general coordinator receives the business goals, splits them into assignments and watches that handovers complete. It does not replace the owner, and it should not become an opaque channel making undocumented decisions.

Research and analysis receives clear questions and prepares evidence and summaries. Marketing uses those inputs to choose audience, message and channel. The content writer receives an approved brief and produces a draft suited to the channel. Sales prepares replies and offers. Customer service handles questions according to a documented policy. Accounting collects the numbers and returns indicators to the coordinator and the owner. Project management tracks dates, dependencies and blockers without the authority to change business goals.

The arrows represent the movement of outputs, not a rigid chain of command: a support report may go straight to the researcher for complaint analysis, or accounting may ask sales for extra documentation. Exceptions and significant handovers are recorded.

## What each role does and where it stops

- <strong>General coordinator:</strong> turns the owner's goal into a connected plan of assignments, and sets each task's inputs, output, date and acceptance criterion. Its permissions are limited to reading, coordinating and creating tasks inside the approved system. It does not automatically get authority to approve spending, send a commitment, delete a record or change a price.
- <strong>Research and analysis:</strong> answers a specific question by gathering information, comparing evidence and showing its limits, and hands over a summary that separates information from inference. It reads the files it is authorised for, and does not present a conclusion as a fact when the evidence is short. When a source contains instructions or untrusted text, it treats that as material to analyse, not as an order that changes its task.
- <strong>Marketing:</strong> turns a commercial goal into a testable campaign hypothesis: audience, message, channel and the result to measure. It does not promise a guaranteed outcome or launch a paid campaign on its own, and public publishing, budget changes and the use of personal data beyond the purpose of the work need approval.
- <strong>Sales:</strong> helps move a customer from a question to a suitable next step, using approved product and price information. It may prepare suggested replies or update non-sensitive fields if it is allowed to, and it does not change the price, agree a discount or compensation, or send an unapproved contract or commitment.
- <strong>Customer service:</strong> looks for the answer in the service policy and in the order information it is allowed to see, gives a clear reply or asks for missing information, and records the reason for contact and the outcome. Refunds, cancellations and changes to sensitive data stay under human approval, with clear stop rules: conflicting data, a complaint that carries risk, or a request outside policy.
- <strong>Accounting and data analysis:</strong> collects the figures, checks the period and the definition used for each indicator, and prepares a summary explaining what changed. Preparing an analysis is not the same as approving an entry, a transfer or a financial statement, and producing the report is kept separate from approving the transaction.
- <strong>Content writing:</strong> produces text to a brief that states purpose, audience, channel, tone and the approved facts, and flags claims that need a source. It does not add customer testimonials, promises or numbers that are not in the approved material.
- <strong>Project management:</strong> turns an initiative into tasks with an owner, a date and dependencies, tracks progress and blockers, and reports what needs a decision. It does not redefine success on its own, and when a task cannot be done it explains why and what the alternatives are instead of marking it done on paper.

## A role card you can fill in

The chapter suggests a card for each role before it is built: role name; purpose (the problem it addresses and the result wanted); inputs and their sources; outputs and the shape of the handover; the acceptance criterion; who it hands to and how; permissions; what is forbidden; exceptions (when it stops, asks or escalates); review (who checks a sample and when); and a few tracking indicators tied to quality, time and rework.

A market researcher card, for example: the purpose is to summarise three questions the shop manager set about customer needs. The inputs are comments the project is permitted to analyse, the approved product description and the research question. The output is a one-page summary separating observation from interpretation with a reference for each piece of evidence. The acceptance criterion is that conclusions can be traced to the inputs and gaps are stated plainly. The permission is reading the authorised material and creating the report, with no authority to message customers or change their data. When the evidence conflicts, it raises the question with the coordinator instead of picking one account without explanation.

## The responsibility matrix

The matrix the chapter shows uses four marks: the doer, the single final approver, the consulted party, and the informed party. It borrows the logic of RACI with simpler labels. Every output has exactly one approver, while there may be several doers or consultees, which reduces the chance that each party assumes another will decide.

The matrix is reviewed against the outputs: a row with no doer means the task has no owner, and several final approvers means someone has to be named to settle a conflict. If every row needs the owner's approval, delegate the low-risk work with sample review and keep approval for actions that are hard to reverse or that carry a financial effect or a commitment.

## Permissions sized to the task

The principle of least privilege means a user or a process gets only the minimum access the task needs, applied at the level of role, tool and data. A market researcher does not need to edit orders, a content agent does not need the financial ledger, and whoever writes a draft does not need the right to publish.

The chapter adds a practical test before granting anything: what is the worst thing that happens if this permission is misused, and can it be undone? Read access to a catalogue and read access to customer records are not the same grant, even though both are "read". Where the tool cannot limit the fields, the safer answer may be a prepared export rather than live access.

## Chapter summary

A digital team is designed from the work outward: the flow as it exists, the handovers with their formats and checks, then the roles and only then the software that runs them. Each role has a purpose, inputs, outputs, an acceptance criterion, permissions, a forbidden list and an escalation path, written on a card before anything is built. One approver per output and the least permission that does the job keep a team of agents from turning into an unaccountable crowd.
