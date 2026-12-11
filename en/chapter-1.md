---
layout: "article"
lang: "en"
slug: "chapter-1"
title: "Chapter 1: understanding the world of AI agents — summary"
desc: "Summary of chapter 1: model, assistant, agent and workflow, the parts an agent is made of, the plan-act-observe loop, the five levels of independence, and when plain automation is enough."
og: "/og-chapter-1.png"
available: [ar, en]
permalink: "/en/chapter-1.html"
---

<p class="lead">A digital task can be done in a single conversation, by a fixed automated workflow, or by an agent that picks its steps and tools while it runs. The right choice starts from the nature of the task, not from how appealing the word "agent" sounds.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Five levels of independence" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="-5" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="64" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Suggests</text>
<text x="64" y="82" text-anchor="middle" fill="#5b6773" font-size="11">no execution</text>
<rect x="153" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="222" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Prepares</text>
<text x="222" y="82" text-anchor="middle" fill="#5b6773" font-size="11">then review</text>
<rect x="311" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Limited action</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">after a check</text>
<rect x="469" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="538" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Chooses steps</text>
<text x="538" y="82" text-anchor="middle" fill="#5b6773" font-size="11">within limits</text>
<rect x="627" y="28" width="138" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="696" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Wider delegation</text>
<text x="696" y="82" text-anchor="middle" fill="#5b6773" font-size="11">with supervision</text>
</g></svg>
<figcaption>Drawn for this site: the five-level ladder of independence chapter 1 sets out.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 330" role="img" aria-label="The parts of an agent and the loop it runs" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="14">
<rect x="30" y="30" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700">Model</text><text x="145" y="80" text-anchor="middle" fill="#5b6773" font-size="12">reads, suggests, drafts</text>
<rect x="30" y="115" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Instructions and goal</text><text x="145" y="165" text-anchor="middle" fill="#5b6773" font-size="12">what counts as done, what must stop</text>
<rect x="30" y="200" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="228" text-anchor="middle" fill="#0d3b66" font-weight="700">Tools</text><text x="145" y="250" text-anchor="middle" fill="#5b6773" font-size="12">read or write in another system</text>
<rect x="520" y="115" width="210" height="70" rx="9" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="625" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Orchestrator</text><text x="625" y="165" text-anchor="middle" fill="#5b6773" font-size="12">runs, stops, asks for approval</text>
<path d="M265 65 L515 140" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 150 H515" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 235 L515 175" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<defs><marker id="e1" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="520" y="230" width="210" height="70" rx="9" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="625" y="258" text-anchor="middle" fill="#0d3b66" font-weight="700">Context and memory</text><text x="625" y="280" text-anchor="middle" fill="#5b6773" font-size="12">what it needs now, not everything</text>
<path d="M625 205 V228" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<text x="380" y="320" text-anchor="middle" fill="#5b6773" font-size="12">The loop: understand the goal, choose a step, act, read the result, decide</text>
</g></svg>
<figcaption>Drawn for this site: the parts of an agent as chapter 1 describes them.</figcaption>
</figure>

## Model, assistant, agent and workflow

A language model is a program that learns patterns in language and then produces text according to what it receives. It is the part that understands the request and generates the response, but it does not send an email or change a record in a shop on its own. It can suggest what should be done; reaching an outside service and carrying the action out need a connection and a permission.

An assistant is an interface that lets a person interact with a model, usually through conversation. Having a chat window does not turn every use of it into an agent: if you ask for a product description and get a paragraph you paste yourself, a model helped you and the system did not take the task further.

An agent is a system that uses a model to decide what it will do next within a known goal and known limits. It may call tools, read their results, and decide whether it needs another step. A workflow is a series of steps a person designed in advance, usually started by an event or a condition. It may include a step that uses a model for sorting or drafting, and the following steps are still fixed beforehand.

The practical distinction is one question: who decides the next step? If the designer fixed the order, the transitions and the expected results, you have automation. If the model chooses between available actions based on the state and the results, you have agent behaviour. Many systems combine both: a fixed flow receives the request, hands an ambiguous part to an agent, then takes control back to check the result or ask for human approval.

## What an agent is made of

An agent is not a magic model working alone. It is an arrangement of parts, each one defining a side of its ability and its limits.

- <strong>The model</strong> reads the input, suggests the next step and writes the output. Apparent intelligence in an answer should not be confused with holding a real permission.
- <strong>Instructions and goal</strong> describe the wanted result, the context, the shape of the output and what the system must not do. "Handle customers" is a vague goal. "Read the customer message, decide whether it asks about an order status or a product, collect the order number when needed, then produce a draft reply and do not send it" is an instruction that can be tested.
- <strong>Tools</strong> are the means of reaching information or actions outside the text: search, reading a file, checking stock, creating an email draft. A tool has inputs, outputs and permissions, and its real ability is what the system granted it, not what its name suggests.
- <strong>Context</strong> is what the model needs at this moment: the request, the instructions, retrieved information, tool results and the relevant earlier messages. Context is selected, not stuffed, because unnecessary detail makes the important part harder to see.
- <strong>Memory</strong> is the means of keeping information for later, from the conversation log to preferences that survive between sessions. Not every task needs long-term memory, and unnecessary retention adds things that must be organised and protected.
- <strong>The orchestrator</strong> manages the exchange between the model and the tools: it sends the request, receives the chosen tool and its inputs, runs it if it is allowed, then returns the result. It may stop the task at a limit, on a tool failure, or when a person needs to approve something.

One management point matters here: do not give an agent write access to every system just because it needs to read one piece of information. If its job is to check an order status, a narrow read tool is enough; if it must send a reply, make sending a separate step that can be reviewed.

## How an agent plans, acts and learns from what it sees

Running an agent can be described as a loop of four moves: it understands the goal and what is available, chooses a step or a short plan, carries out an action through a tool or produces an answer, then reads the result and compares it with what it expected in order to decide whether the task is finished or needs more work.

The late-shipment example shows this. The system reads the order number, calls the shop's tool, then reads the carrier's result. If the result says the address needs clarifying, it asks the customer for the missing information instead of inventing a reason for the delay. If no tracking tool is available or the order cannot be identified, the observation is a signal to stop or escalate, not an invitation to guess.

Planning does not mean writing a long list before every action. An agent may choose one step, review the result and then decide the next one, which helps when the information is not known in advance. But the longer the loop, the more room there is to drift, so it gets a scope: a maximum number of attempts, permitted actions, and clear conditions for finishing. In business design the aim is not to expose everything happening inside the model but to make the steps understandable: what information did it get, which tool, what did the tool return, and what made it continue or stop? A record of actions is clearer for review than a final answer on its own.

The chapter gives a hypothetical example of a coffee supplies shop where a customer asks whether a particular grinder suits their machine. The agent can search the catalogue for the specifications, ask for the machine model if it was not mentioned, then compare. If information is missing, the good behaviour is a specific question; if the catalogue does not state compatibility plainly, it says the catalogue does not establish it and passes the question to a person. No discount, no order change, no confirmation of compatibility based on similar names. An agent's quality shows in knowing when to proceed, when to ask and when to stop, not in how many tools it can call.

## Levels of independence: a design ladder, not a property

Independence is a scale, not something a system either has or lacks. The chapter offers five practical levels describing how much the system decides, what it costs if wrong, and where a person steps in.

1. <strong>Suggest, no execution:</strong> the agent reads the request and gives an answer or a recommendation, and a person carries out every outside action. Suits summarising and low-risk drafting.
2. <strong>Prepare and review:</strong> it gathers the data and prepares a draft or fills a form, and a person reviews before it is sent or saved. Suits customer replies and quotations.
3. <strong>Limited execution after a check:</strong> it performs one defined action under a checkable rule, such as labelling a message or logging a clear request, and unusual cases are left for review.
4. <strong>Choosing steps within limits:</strong> the agent decides which available tool to use and in what order, and the system stops it when a limit is crossed or a significant effect appears.
5. <strong>Extended delegation with supervision:</strong> it takes on a longer chain of steps, follows the results and escalates on exceptions, and needs stop conditions, a record and regular review. It does not mean open-ended authority.

The level is chosen by the consequences of the action, not by what the model managed to do in one successful test. Preparing a draft that can be undone is less risky than sending a commitment to a customer, and reading a stock log matters less than changing a quantity. The level also moves with data quality and checkability: if the system can verify the result automatically, a limited step can be allowed; if success depends on a fuzzy interpretation, it is better to ask for clarification or hand the task to a person.

## Types of agent in commercial work

Types differ by the work, not by the platform name, and one product may combine several.

- <strong>Retrieval and search agent:</strong> gathers information from available sources and summarises it while showing what it relied on, and does not fill a gap in the evidence with a guess.
- <strong>Customer service agent:</strong> sorts the message, looks up the order status and prepares a reply. It may send simple predefined cases and pass a complex complaint to a person. Creating the reply and sending it are two different permissions.
- <strong>Analysis agent:</strong> turns files or operating data into observations and follow-up questions, and the commercial decision, such as changing a price or stopping a product, stays with the owner of the business.
- <strong>Coordination agent:</strong> receives a broader goal, splits it and routes the parts to tools or sub-systems. Coordination does not require a team of independent agents; one coordinator with a fixed flow and a human review point is enough.
- <strong>Content production agent:</strong> helps prepare a product description or a campaign draft from approved specifications, and does not publish directly when the text contains claims that need review or a commitment to a brand.

In the example of turning a question into a support draft, the message says the product arrived incomplete and the customer wants a solution today. The agent establishes that the message is about an existing order, finds or asks for the order number, reads the shipment record, and prepares a draft that states what the system knows and proposes the next step according to policy. If the case matches a clear rule, it puts the draft in front of a person for approval; if the record conflicts or the policy does not cover the case, it passes it on without promising compensation.

## When plain automation is enough

Choose plain automation when the steps are known, the inputs are structured and the decision needs no varying interpretation. If every new order needs the same confirmation message in the same form, a rule that sends the confirmation when an order arrives is easier to test than an agent deciding each time how to confirm. Automation also makes the failure point visible: the event did not arrive, the connection failed, or the rule did not match.

Choose an agent when cases differ from one request to the next and the system needs to understand text or context, choose a tool among alternatives, or continue after an unexpected result. That is not a licence for wide freedom: execution can stay on a controlled path with the choice limited to a few options. Often the best design is a mixture: explicit rules for the fixed parts, a model or an agent for the part that needs interpretation, and human approval for the action that carries weight.

Before adding an agent, describe the task in a sentence: what event starts it, what result you want, how often cases appear that the rule does not cover, whether the result can be checked, and what happens if the system is wrong. Compare in every case the quality of the result, the running cost and the review time against what happened before automation.

The chapter's example: a shop that wants a review when stock reaches five units is served by an automatic alert. Proposing a purchase quantity from changing demand, supplier lead times and seasonality needs an analytical model or an agent that gathers the factors and drafts a recommendation, and the purchase decision still needs limits set by the owner: approved suppliers, a spending ceiling, and perhaps approval before sending.

## Questions to ask before choosing a solution

- Are the steps of the task fixed, or do they change with the meaning of the input?
- Do I need an answer only, or a read or a write in an outside system?
- Which tools are genuinely necessary, and what is the least permission each needs?
- What result can be checked before the task counts as done?
- Which cases must stop execution or ask for more information?
- Which actions need human approval before they take effect?

## Chapter summary

The model generates a response, the assistant provides an interface, the agent can direct its steps and use tools within limits, and the workflow runs an order fixed in advance. An agent is made of a model, instructions, tools, context and memory where needed, with an orchestration mechanism that runs the calls and returns the results. Independence comes in levels set by the effect of the action and how far it can be checked: where the steps are clear and the inputs structured, automation is simpler; where cases vary and the decision needs interpretation, the task may deserve a limited agent or a design that combines both.
