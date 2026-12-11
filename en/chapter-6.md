---
layout: "article"
lang: "en"
slug: "chapter-6"
title: "Chapter 6: connecting agents to tools and applications — summary"
desc: "Summary of chapter 6: API, webhook, OAuth and MCP, where to connect work tools, passing context between agents, permissions, failures and logs."
og: "/og-chapter-6.png"
available: [ar, en]
permalink: "/en/chapter-6.html"
---

<p class="lead">How does an agent's task get from the conversation into email, a spreadsheet or the customer system, and how does the result come back to the right person? Connecting to applications makes actions possible, but a connection on its own does not decide what should be done.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="The four pieces of any agent-to-system connection" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">API</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">reads and writes</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Webhook</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">a notice of an event</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">OAuth</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">limited delegation</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">MCP</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">a standard for tools</text>
</g></svg>
<figcaption>Drawn for this site: the four pieces chapter 6 separates before connecting any system.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 320" role="img" aria-label="The path of connecting an agent to a shop system" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12.5">
<rect x="24" y="30" width="140" height="58" rx="8" fill="#0d3b66"/><text x="94" y="55" text-anchor="middle" fill="#fff" font-weight="700">Event</text><text x="94" y="74" text-anchor="middle" fill="#dbe7f0" font-size="11.5">webhook or polling</text>
<rect x="184" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="249" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Verify</text><text x="249" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">signature, no duplicates</text>
<rect x="334" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="399" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Read</text><text x="399" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">API with read permission</text>
<rect x="484" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="549" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Hand over</text><text x="549" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">facts and their source</text>
<rect x="634" y="30" width="100" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="684" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Draft</text><text x="684" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">not sent</text>
<path d="M168 59H180" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M318 59H330" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M468 59H480" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M618 59H630" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/>
<defs><marker id="a6" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="394" y="130" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="152" text-anchor="middle" fill="#8c1c2b" font-weight="700">No order number?</text><text x="564" y="170" text-anchor="middle" fill="#8c1c2b" font-size="11.5">one specific question to the customer, plus a review queue</text>
<rect x="394" y="196" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="218" text-anchor="middle" fill="#8c1c2b" font-weight="700">System unreadable?</text><text x="564" y="236" text-anchor="middle" fill="#8c1c2b" font-size="11.5">"could not verify", never a guess or a claimed shipment</text>
<rect x="26" y="130" width="340" height="52" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="196" y="152" text-anchor="middle" fill="#0d3b66" font-weight="700">Human review before sending</text><text x="196" y="170" text-anchor="middle" fill="#5b6773" font-size="11.5">the employee approves the reply or the refund</text>
<rect x="26" y="196" width="340" height="52" rx="8" fill="#fff" stroke="#e2e8ee"/><text x="196" y="218" text-anchor="middle" fill="#0d3b66" font-weight="700">Task log</text><text x="196" y="236" text-anchor="middle" fill="#5b6773" font-size="11.5">identifier, time, source, result</text>
<text x="380" y="286" text-anchor="middle" fill="#5b6773" font-size="12">A webhook says an event happened; the API reads or writes; OAuth sets the scope of access; MCP standardises how tools are offered</text>
<text x="380" y="306" text-anchor="middle" fill="#5b6773" font-size="12">None of them replaces approval, permissions and failure handling</text>
</g></svg>
<figcaption>Drawn for this site: the connection path as chapter 6 describes it.</figcaption>
</figure>

## What an API is

An application programming interface (API) is a described way for one program to ask another for a service or for data: list the orders, add a note to a customer record, create a draft message. The program usually reaches the server over an HTTP request and response: the request names the operation and the destination and may carry data, and the response carries the result and a status code.

Having a connection to email does not mean an agent has every action available; the connection may allow only some of them, and it may be limited to one account or one folder. The API is the channel and its rules. The decision about which operation to use depends on the workflow or agent design, the instructions and the permissions. An API has no understanding and no goal of its own; even when a language model reads its responses to choose a step, the agency comes from the wider design, not from the API.

Before choosing a connection, write practical answers to four questions: which event starts the task? Which data is needed? Which change is allowed? And which evidence proves the step succeeded? For example: a message about a returned order arrives (the event), the order number and the return reason are the data, creating an internal ticket is the change, and the ticket number appearing with its status is the evidence.

## The webhook: a notice when something happens

A webhook is a message a service sends automatically to a receiving address when a specific event occurs. With a traditional API another program asks "is there a new order?" at intervals; a webhook says "there is a new order now". That cuts down repeated polling, but it does not mean the notice is complete or that the receiver should trust it without checking.

When you set one up you choose the events you want, the receiving address and the next action. The receiving system checks that the notice came from the expected party and that its content did not change in transit, as in the shared-signature pattern services such as GitHub document. A service may resend a notice when it does not get a suitable response, so the handler is designed to survive the same event arriving twice: check the event or order identifier before creating a duplicate record.

A webhook alone is often not enough: it may carry only the order number and the event type, so the system uses the number to request the details through the API. It helps to separate "a notice arrived" from "processing finished": record the arrival, verify it, then fetch the data and continue. If the shop service cannot be reached, retry under a defined policy or put the task in a queue for review instead of dropping it silently.

## OAuth: delegation without sharing a password

OAuth 2.0 is a delegation framework that lets an application obtain limited access to a service on behalf of the account holder after their consent. Instead of giving a tool the password for email or the shop, the user agrees to a defined set of permissions, and the application receives an access token it uses when requesting protected resources. The scope describes the permission, such as reading messages or editing rows in a sheet.

If a workflow needs to read messages and add a label, it does not need permission to send or delete. Request only the permissions you need, and when a later step needs a new one, make it a separate consent point rather than granting it from the start. An access token is not a spare password to be passed around in conversations: keep it in a secret store or a secure connection setting, and never place it in instructions, logs or project files. Having OAuth does not make an application safe by itself: you still need to know who receives the data, review the permissions shown, and limit the accounts and resources it can reach.

## MCP: one standard way to offer context and tools

The Model Context Protocol (MCP) is an open standard for organising the connection between AI applications and data sources and tools. Instead of building a different approach from scratch for every application, the protocol defines roles and messages in a common shape: the host (the AI application that starts the connection), the client (the connection component inside the host), and the server (the service that offers capabilities or context, and may expose resources, ready-made instructions or tools the system runs on request).

The protocol does not grant every application automatic permission: it standardises how capabilities are offered and how messages are exchanged, while user identity, consent, permissions and the decision to run a tool remain design and operations questions. The specification stresses user consent, control over data and operations, and caution with tools that perform actions with effects. So do not install a server or connector just because it "supports MCP"; check what it can read or change, where it comes from, which account it will use, and whether it can be isolated or restricted. If the connection is to a local server that runs a program on your machine, treat it as seriously as running a trusted application.

## Where to connect work tools

- <strong>Email:</strong> you can watch a chosen folder or label, extract information, then create a draft or add a label, keeping reading separate from sending, because sending is an outside action that may reach a customer. Do not hand the whole mailbox to every agent when only order messages are needed.
- <strong>Spreadsheets:</strong> good for work lists and status tracking, with clear columns (order number, arrival time, status, owner, source link). Use a stable identifier for each record instead of relying on row order, and block overwriting original data when the job is to suggest, with a field showing where each fact came from and when it was updated.
- <strong>Files:</strong> assign one folder or a set of files rather than opening all of storage, and keep approved knowledge files apart from untrusted incoming files, because text inside a file can contain misleading instructions; treat the content of a document as something to analyse, not as an order that changes the agent's permissions. New documents go into a review folder before moving to the official ones.
- <strong>Customer relationship system (CRM):</strong> connect it to record a call summary or add a follow-up, remembering that a customer may appear in more than one record, that updates should use the customer identifier rather than a similar name, and that "suggested update" and "approved update" are different states.
- <strong>Online shop:</strong> you can receive an order notice, read its details and add an internal note, keeping operational information apart from sensitive payment data, and keeping reading apart from actions such as cancelling, refunding or changing a price, because those need limits and approvals and are not available by default to an agent that summarises messages.
- <strong>Databases:</strong> a beginner is better off starting with a ready connector or a service layer that offers specific operations than with a direct administrative connection. Keep queries specific, use an account that owns only the needed tables or operations, test changes on a copy with a recovery plan, and never put passwords or connection keys in the text of the instructions.

## Context and handing information between agents

Context is the information an agent needs to do the current task, not the whole database. Pass the smallest amount that is enough, in a clear and consistent shape: instead of a long conversation about a customer, a summary with the customer number, the reason for contact, the confirmed facts and what still needs checking.

When a task moves from one agent to another, "continue from here" is not enough on its own. Build a short handover pack containing the task identifier, the goal, the relevant data, what has been done, the result, the source of each fact, and what is left or needs approval. Add a date or status to facts that can change, such as an order status, so an agent does not act on stale information.

It helps when every fact carries a description of where it came from: "stated in the customer's message", "read from the order record", or "an unconfirmed inference". When two systems disagree, do not leave the choice to chance: name the reference system for each kind of fact, or raise an exception for review.

## Example: from a question about an order to a suggested reply

A message arrives asking when an order will ship. The path starts with a webhook when the message lands in the enquiries folder, or with a scheduled run that checks the folder. The system verifies the notice if one was used, extracts the order number, reads the order status and expected ship date through the shop connector, and an analysis agent writes a short summary containing the fact and its source. The workflow then matches the order number in the tracking sheet and adds the record link and the check time, a customer service agent creates a draft reply and does not send it, and an employee reviews the draft and sends it themselves.

If there is no order number the agent does not guess: it prepares one question asking the customer for the order number and puts it in the review queue. If the shipping status in the sheet disagrees with the shop system, the system uses the source chosen in advance or raises the case to an employee. If the shop service is down, the task is recorded as "could not verify" and never written up as shipped. The quality of the path does not rest on the model's ability to write a convincing sentence, but on naming the source, the failure state and the limits of the action.

## Permissions, failures and logs

Write permissions as specific actions, not as a general phrase such as "access to the shop": the sorting agent reads the subject and body of a message and sets a label, the status agent reads orders and does not change them, the reply agent creates a draft and does not send, and only the employee approves a send or a refund. Separate the connection accounts where possible, and do not use the general administrator account for everything. Approval should match the weight of the action: reading an internal, non-sensitive sheet does not need a review of every row, while sending an outside message, changing an order status or deleting a file is better preceded by a human confirmation.

Failures are not all the same: a temporary outage, an expired authorisation token, a rejected operation because a permission is missing, an empty result, or missing data from the user. Each needs a clear message and a different step: retry a temporary failure after a wait, do not repeat an action that may have a double effect without checking, check the current state when it is unclear whether the operation succeeded, and escalate a permission error rather than retrying forever.

Keep a short reviewable log: the task identifier, the event time, the source system, the requested action, who or what started it, the result, the reason for failure if any, and the exception reference. One correlation identifier helps gather related events even when they pass through several services. Do not turn the log into a second copy of the mailbox or the customer database: hide sensitive fields, decide who sees the logs and how long they are kept, and never log access tokens or passwords.

Put in place a way to stop the flow when an unexpected pattern appears: a rise in failures, a sudden change in message volume, or an attempt to perform an action outside the scope. Stopping may mean temporarily disabling the write step, routing every case to human review, or revoking the access token. What matters is knowing in advance who owns the decision to stop and how work resumes once the cause is understood.

## Chapter summary

The API defines how to request data or perform operations in another service, the webhook sends a notice when an event occurs, OAuth organises delegated limited access without sharing the account password, and MCP standardises how context and tools are offered between AI applications and services, though it does not replace approvals and safety controls. In every case: start from the event, the data, the action and the result, then design the context handover, the permissions, the failure handling and the log. Connecting applications makes a workflow possible; it does not decide its purpose on its own, and it does not turn it into an agent by itself.
