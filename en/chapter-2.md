---
layout: "article"
lang: "en"
slug: "chapter-2"
title: "Chapter 2: from a vague wish to a deliverable task — summary"
desc: "Summary of chapter 2: start from the result, turn a goal into output, scope, acceptance criteria and limits, split work into units you can hand over, set responsibility and permission, run several agents without chaos, and handle ambiguity with escalation."
og: "/og-chapter-2.png"
available: [ar, en]
permalink: "/en/chapter-2.html"
---

<p class="lead">"Improve customer service" describes a wish. It does not name work anyone can hand over or judge. One agent reads it as writing replies faster, another as analysing complaints, a third as changing the automatic reply, and there is no shared test for whether the task is finished.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Three classes of decision when information is unclear" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Continue</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">the information is enough</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ask</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">the gap can be filled</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Stop and escalate</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">a right, money or a customer</text>
</g></svg>
<figcaption>Drawn for this site: the three decision classes chapter 2 defines for ambiguity.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 170" role="img" aria-label="The four elements of any delegated task" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="14">
<rect x="22" y="34" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="107" y="66" text-anchor="middle" fill="#0d3b66" font-weight="700">Output</text>
<text x="107" y="92" text-anchor="middle" fill="#5b6773" font-size="11">what you get</text>
<path d="M196 82H212" stroke="#8aa4b8" stroke-width="2" marker-end="url(#a2)"/>
<rect x="212" y="34" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="297" y="66" text-anchor="middle" fill="#0d3b66" font-weight="700">Scope</text>
<text x="297" y="92" text-anchor="middle" fill="#5b6773" font-size="11">in or out</text>
<path d="M386 82H402" stroke="#8aa4b8" stroke-width="2" marker-end="url(#a2)"/>
<rect x="402" y="34" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="487" y="66" text-anchor="middle" fill="#0d3b66" font-weight="700">Acceptance criteria</text>
<text x="487" y="92" text-anchor="middle" fill="#5b6773" font-size="11">how it is judged</text>
<path d="M576 82H592" stroke="#8aa4b8" stroke-width="2" marker-end="url(#a2)"/>
<rect x="592" y="34" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="677" y="66" text-anchor="middle" fill="#0d3b66" font-weight="700">Execution limits</text>
<text x="677" y="92" text-anchor="middle" fill="#5b6773" font-size="11">allowed tools</text>
<defs><marker id="a2" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
</g></svg>
<figcaption>Drawn for this site: the four elements chapter 2 uses to turn a goal into a deliverable task.</figcaption>
</figure>

## Start from the result, not from the order

The chapter turns a goal into four elements: the <strong>output</strong> (what you will actually receive: a list of sorted complaints, a draft reply, a documented update to a customer record), the <strong>scope</strong> (what is inside the task and what is not), the <strong>acceptance criteria</strong> (conditions that can be checked to judge whether the output is usable), and the <strong>limits of execution</strong> (the tools, data and actions that are allowed).

An acceptance criterion is not a general compliment like "make it good", it is something observable. For a complaints summary: every message appears in the right category, messages that cannot be sorted with confidence are marked, and no detail is added that the messages do not contain. For a draft reply: it states the reason for contact and the next step, and it promises no compensation or deadline that is not documented.

If a precise criterion cannot be written before the experiment, write what can be checked and improve it after reviewing samples. "Produce a draft you do not send, cite the order number and the source of every fact, and leave a blank field when the source is missing" is more workable than "be accurate and helpful".

This separates completing the task from meeting its purpose. An agent can finish the summary on time, and the summary is still useless if it mixes a delivery complaint with a refund request. Completion describes the steps being done; acceptance describes whether the result is fit for the work. A "done" signal is not a substitute for checking quality.

The shop example: "answer customers quickly" is rewritten as "sort shipping questions, look up the order status in the shop's records, then produce a draft answer for each message. Do not send any answer. Include the order number and the source of the status, and escalate cases with no matching record, or that contain a complaint or a cancellation request." Now there is a defined output, a test and a clear limit. Some cases turn out to need a different path, which does not make the agent a failure; it makes the system able to tell an ordinary case from an exception.

## Split the work into units you can hand over

Splitting means turning a large goal into smaller steps, each with inputs, an output and a condition for moving on. You do not split to increase the number of agents. You split when the nature of the work differs, when one part needs data or permission the other parts should not have, or when checking a result before continuing is worth it.

Start by drawing the path in ordinary words: the message arrives, the order number is checked, the order records are searched, the case is sorted, a draft is prepared, then reviewed or escalated. Ask at each step: what must arrive here, what will it produce, how do we know the output is sound, and what happens if the input is missing?

Make each handover explicit. If the first agent sorts a message, it hands over the category, the reason for it and the facts it relied on, not just the word "shipping". If the next agent writes the reply, it must receive that data and its source, and must not fill gaps with guesses. A poor handover accumulates fog: each stage interprets the one before it, and a first assumption can harden into an unquestioned fact.

Fixed steps suit a task that can be divided into known stages with a check between them, such as confirming required fields are complete before creating the reply. When the branches cannot be predicted, you may need a coordinator that sets the sub-tasks according to the input. The chapter names the usual patterns: a fixed sequence, routing by input category, parallel splitting, and coordinator-with-workers. Each fits some cases, and the most complex is not always the right one.

It helps for each part to be small enough that its success and failure can be described. A single assignment that says "search, decide, write, publish and answer objections" makes it hard to find where it went wrong: was it the search, the reading of policy, the writing or the publishing?

In a product launch example, a researcher gathers specifications and their sources, an analyst extracts the audience and objections from approved data, a content agent writes a draft from the facts it was given, and an independent checker reviews the claims for consistency. Publishing stays a separate decision. None of this means four agents beat one: for a short message about a known product, a simple sequence may be enough. The choice balances the benefit of separation against the cost of coordination and rework.

## Responsibility, permission and what is forbidden

Responsibility answers: who is answerable for producing or reviewing the result? Permission answers: which actions and data may the agent reach? The forbidden list names actions that are not allowed even when they look useful. Being responsible for preparing a draft is not the same as holding the right to send it.

Every task records a human owner who approves the way the work is done and reviews exceptions. There may be an automated executor, a reviewer and a final decision maker. In a small business one person plays all three roles, but the questions stay separate: who prepared it, who checked it, and who authorised the outside effect?

Permission is granted to the extent needed. Start with read-only access if the job is searching or summarising. If a record must be updated, restrict it to specific fields and log the change. If the action sends a message, changes an order or makes a payment, ask whether a proposal waiting for approval could replace immediate execution. Wider permission is not granted just because it makes the experiment easier.

Limits are written in practical language. Instead of "do not act rashly": "do not send messages to customers, do not change order status, do not offer a discount, do not replace missing data with a guess, stop the task when the record conflicts with the message." Those rules can be tested. Barriers should combine instructions with technical access limits rather than relying on the model's goodwill.

Actions can be ordered by their effect: reading and summarising carries less exposure than editing a record, and editing carries less than sending a commitment to a customer or making a payment. Context matters, though: even a simple field change can trigger an invoice or a notification automatically. So ask about the effect of the action once it runs, whether it can be undone, and who is affected, not only about its name.

### A short delegation card

The chapter suggests filling a card before the task runs: the required result; the output and its format; the permitted information sources; what is allowed (what the agent may read, propose or change); what is forbidden; the acceptance criteria; stop and escalation (what signal makes it stop and where the case goes); and review (who approves external or high-impact execution). It is not a technical contract but a way to reduce mismatched expectations before starting, and it is reviewed whenever the workflow changes.

## Running several agents without chaos

Using several agents makes sense when sub-tasks are independent, when different specialisms are needed, or when you want several reviews to compare. It also multiplies handover points, conflicting results and the difficulty of locating the source of an error. A "team" should not be the goal in itself.

The coordination pattern follows the question. In a sequence, each part waits for the previous result, which suits analysis that depends on research data. In parallel, independent tasks run at the same time and the results are combined. In routing, the system identifies the type of request and sends it down a specialised path. In coordinator-and-workers, a coordinator splits a variable task into sub-tasks and assembles the results.

Add a rule against duplicated work: name an owner for each output, write what it needs from the previous step and what it hands to the next, and say who settles a conflict. Do not let two agents edit the same file without coordination. If you want two independent opinions, decide whether you want them merged or whether you only want the disagreement surfaced. Agreement between two agents does not prove a fact, since both may rest on the same incomplete source.

In a shop article review example, a research agent documents product specifications, a content checker confirms the claims do not go beyond them, and a human editor approves publication. If the checker finds a difference between the product page and the internal file, the agents do not vote on the truth: they stop publication and ask for the approved source to be settled. The path makes the disagreement visible instead of hiding it inside polished text.

Even in a small team, keep a short record of the task: the key inputs, decisions, changes, alerts and the name of whoever approved. It is enough to be able to answer: what did the agent do, on what basis, and did anything outside the draft change?

## Ambiguity, failure and escalation

Ambiguity is not exceptional: instructions may be incomplete, two sources may conflict, or a customer's wording may carry more than one meaning. An agent is not asked to "use its best judgement" without saying what that judgement costs. Instead the chapter defines three decision classes: <strong>continue</strong> when the information is sufficient and comes from approved sources, <strong>ask</strong> when the gap can be filled, and <strong>stop and escalate</strong> when the choice would change a right, an obligation, money or a customer's experience.

Escalation is a designed outcome, not a defect. The signal that triggers it, the person it goes to and the time it may wait should all be written down, because a case that is passed to a person who never sees it is worse than a case that stops.

## Chapter summary

A task worth delegating is described by its output, scope, acceptance criteria and limits, not by an ambition. The work is split where the nature of the work or the permissions differ, with explicit handovers that carry the facts and their sources. Responsibility, permission and the forbidden list are written for every task, and permissions are granted to the extent needed rather than to whatever makes the trial easy. Several agents are used when independence or specialism demands it, with one owner per output and a named way to settle conflicts. Ambiguity is handled by three classes of decision, and escalation is a planned path rather than a failure.
