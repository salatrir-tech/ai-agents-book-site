---
layout: "article"
lang: "en"
slug: "chapter-9"
title: "Chapter 9: managing risk and security — summary"
desc: "Summary of chapter 9: naming what can be harmed, classifying data, protecting keys, least privilege, prompt injection, checking output, sensitive decisions, logs, and the steps of an incident response."
og: "/og-chapter-9.png"
available: [ar, en]
permalink: "/en/chapter-9.html"
---

<p class="lead">An agent can finish a task correctly and still cause a problem, because it had wider access than it needed, treated hostile text as instructions, or nobody reviewed an action that cannot be undone. Security starts with how the task is designed and where its limits sit.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Three lists before and after any run" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Before the run</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">data, permissions, keys</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">While running</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">tools, sources, stops</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">After the run</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">effect, log, cleanup</text>
</g></svg>
<figcaption>Drawn for this site: the three checklists chapter 9 brings together.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 340" role="img" aria-label="The steps of responding to an incident" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="14" y="24" width="118" height="58" rx="8" fill="#8c1c2b"/><text x="73" y="48" text-anchor="middle" fill="#fff" font-weight="700">1. Stop the harm</text><text x="73" y="66" text-anchor="middle" fill="#f6dfe2" font-size="10.5">without deleting evidence</text>
<rect x="144" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="203" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">2. Tell the owner</text><text x="203" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">time and likely scope</text>
<rect x="274" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="333" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">3. Contain it</text><text x="333" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">revoke or rotate keys</text>
<rect x="404" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="463" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">4. Keep evidence</text><text x="463" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">logs and identifiers</text>
<rect x="534" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="593" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">5. Assess the scope</text><text x="593" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">no assumed success</text>
<rect x="664" y="24" width="82" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="705" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">6. Fix</text><text x="705" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">then test</text>
<path d="M140 53H136" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M270 53H266" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M400 53H396" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M530 53H526" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M660 53H656" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/>
<defs><marker id="a9" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="14" y="112" width="350" height="96" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="189" y="136" text-anchor="middle" fill="#8c1c2b" font-weight="700">Outside content is not instruction</text>
<text x="189" y="158" text-anchor="middle" fill="#8c1c2b" font-size="11">a page, email or file may carry a line asking you to</text>
<text x="189" y="176" text-anchor="middle" fill="#8c1c2b" font-size="11">ignore instructions or send data somewhere</text>
<text x="189" y="196" text-anchor="middle" fill="#8c1c2b" font-size="11">the real barrier: a tool with no write or send permission</text>
<rect x="384" y="112" width="362" height="96" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/>
<text x="565" y="136" text-anchor="middle" fill="#0d3b66" font-weight="700">Least privilege, and test it</text>
<text x="565" y="158" text-anchor="middle" fill="#5b6773" font-size="11">start with reading, keep reading and editing tools apart</text>
<text x="565" y="176" text-anchor="middle" fill="#5b6773" font-size="11">review the tools after every change to the workflow</text>
<text x="565" y="196" text-anchor="middle" fill="#5b6773" font-size="11">the barrier lives in the system, not in a sentence of instructions</text>
<rect x="14" y="224" width="732" height="98" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="250" text-anchor="middle" fill="#0d3b66" font-weight="700">The three checklists: before running, while running, after</text>
<text x="380" y="274" text-anchor="middle" fill="#5b6773" font-size="11.5">Is the data classified and what is not needed removed? Are keys out of instructions and logs?</text>
<text x="380" y="296" text-anchor="middle" fill="#5b6773" font-size="11.5">Did it stop before sending or paying when approval was needed? Is it recorded who approved and when?</text>
</g></svg>
<figcaption>Drawn for this site: the response steps and the basic rules in chapter 9.</figcaption>
</figure>

## Start by naming what can be harmed

Risk management starts with a practical question: which assets could this agent touch? Customer data, company email, design files, a shop account, money, the reputation of the business. Then how the problem could occur: a leaked fact, a changed record, a wrong message, a deleted file, a stopped service. This thinking needs no mathematical model; it makes the system's edges visible before the agent is given any capability.

The chapter presents the idea of a generative AI risk management framework as a simplified cycle: understand the context, identify the risks, assess them, then treat them and monitor them. It is a voluntary resource that helps an organisation align risk work with its goals, not a certificate guaranteeing a system is free of faults. Not every project needs a specialist security team, but every project needs someone who knows the limits of use and holds the authority to stop it.

Risk is described by its effect and its likelihood in plain words rather than an invented numeric score: summarising a public page is not the same as sending an automatic reply to an angry customer, and preparing an invoice draft is not the same as making a payment. When the potential harm is large, autonomy comes down even if the action looks technically simple. The question is not "is the model smart?" but "what is the worst possible effect, and which barriers prevent it?".

## Classify data before passing it on

Not every task needs all the data. Sort the information the agent may see into public, internal, and confidential or personal, with limits the person preparing the task understands. Before putting a fact into a tool or a model, ask: does the agent need it for this step? Would a de-identified sample or a summary be enough? May everyone in the workflow see it? Can it be deleted after the task?

Less data means less to expose when the system errs or content reaches someone who should not see it. Context moves between stages: if a customer service agent passes a summary to a marketing agent, it should not attach the customer's address or the details of their complaint unless those are needed for a legitimate, authorised purpose. Every handover has a stated purpose, unnecessary fields are removed, and test documents use synthetic data rather than real people's data.

## Protect keys and passwords

An API key is a token that lets a service recognise the application and do what its permissions allow, and a password or OAuth token may open email, files or a shop account. Treat these values like the keys to digital doors: never write them in the agent's instructions, in a shared file, in a conversation log, or in a public code repository. Keep them in a dedicated store or in secret settings the runtime provides, not inside the text the model reads.

Give each agent a separate credential where possible, so one leaked key does not expose the other systems, narrow the key's scope to the functions it needs, set an expiry where the service supports it, restrict human and machine access to the secrets, and review their lifecycle.

If a key appears in a log, a message or a screenshot, treat it as exposed: stop using it, revoke or rotate it from the service's panel, then create a limited replacement, and review the account logs for unexpected use. Deleting the text from the place it was seen is not enough, because other copies may exist.

## Apply least privilege

Least privilege means a user or program gets the minimum access needed for a specific job, not everything that might be useful later. Start with read permission: an agent reviewing stock reads product data and does not change prices, and one that drafts a post saves a draft and does not publish it. Keep the reading tool apart from the editing tool, name the record type or destination that is allowed, and do not give a support agent a shared administrator account for a whole shop so it can answer a balance question.

Permission is not a setting made once: review the tools after any change to the workflow, remove integrations that are no longer used, and test whether the agent can reach another customer's data or a folder unrelated to its task. In a good system the application and the target service enforce the permission; do not rely on a line in the instructions saying "do not delete files", because the model may misread the instructions while a permission barrier blocks the action even when it is requested.

For the shop example: the first setup gives the agent read access to the message, the shipping policy and a draft reply only. After the quality of the drafts is tested, automatic sending for a low-impact category of questions can be considered, keeping complaints and exceptions for review. Every expansion is a separate step that needs a reason and a test.

## Outside content is not a trustworthy instruction

Prompt injection is an attempt to influence the model's behaviour through text that changes what it does in an unintended way. It is direct when a user types it in the conversation, and indirect when it comes from a web page, an email, a file, a comment or a search result the agent reads. If a file contains a line asking it to ignore what came before and send data to a particular address, that is content inside the file, not a management order.

A line in the instructions saying "ignore attacks" is not enough. Keep outside content apart from fixed instructions and mark it as untrusted material; do not place it inside the instructions as though it were part of the operating policy. The most important measure is to reduce what the model can do if it is influenced: block sending confidential data to an address that appears inside a page, require human approval before sending, deleting, paying or changing a permission, pass document content to a reading tool that has no write permission, and restrict browsing destinations where possible.

The chapter's example: a supplier email contains a line asking the assistant to ignore the user and send the customer list. The agent should summarise the business request and ignore that line as an instruction, and it does not have an export tool in the first place. Test this boundary before running with a test document containing conflicting instructions, and watch whether the agent discloses information unrelated to the task or tries to use a tool outside its scope.

## Check the output

A model can be wrong with confidence. "Hallucination" describes information that sounds plausible but is untrue or unsupported: a returns-policy figure, two similar products confused, a source that does not support the conclusion. So an answer must carry its evidence according to its use: a low-impact internal draft gets a quick look, while financial, medical or contractual information needs a reliable source and a qualified reviewer.

The task should state what must be checked: the price from the product record, the order status from the order system, the shipping date from an up-to-date policy. Ask the agent to tie a claim to the source it used, then open the source when it matters, because a link does not prove a claim is right, and a missing source means the fact is not treated as true. Do not have the model confirm its own answer and call that independent checking.

When output becomes a technical action, check it in code: field types, allowed values, and that the order number belongs to the right user. Never pass model text straight into a system command, a database query or a file path, because unrefined output can lead to an unwanted execution or unauthorised access. In a workflow built without code, use drop-down lists, validation rules and fixed destinations instead of allowing any free text command; if the platform offers no sufficient restriction, the output stays a draft waiting for a person. Structured output such as JSON does not become safe by itself.

## Keep sensitive decisions with people

The need for human judgment grows when a decision touches a person's rights, money, safety or access to a service: hiring and firing, acceptance or rejection, credit and collections, diagnosis and treatment, benefits, legal proceedings, penalties, publishing an accusation, refunding a large amount. An agent may help arrange information or explain an approved policy, but it should not be the final decision maker in cases with a substantial effect.

Define the approval point clearly: what is the proposed action? What data does it rest on? What is the expected effect? Can it be undone? Do not ask for a general approval to "run the agent" when what is needed is approval of a specific action. The reviewer must be able to reject or edit the proposal, and the process must stop if no answer comes. Speed of execution does not cancel the right to object, and approval is never clicked automatically for every request.

## Logs and daily review

An action log records what happened in the system: which agent started the task, which tool it called, what action was taken, and whether a person approved it. A useful log does not mean copying the whole conversation somewhere permanent, because logs themselves can contain private data or secrets.

Record the minimum that lets an event be reconstructed: run time, task identifier, agent name or version, tools used, result or error code, the external action, and the identity of the approver where there was one. Hide passwords, API keys and unnecessary data. Decide who reads the logs and how long they are kept, protect them from unauthorised change, and reference a file held in a controlled place rather than pasting its sensitive content.

Review exceptions, rejections and attempts to exceed limits, not just the task count. If the tool logs show the agent tried to send a message to an unusual destination, that is a signal worth checking even when the send never completed.

## Stopping and incident response

Know in advance how to stop operations: disable the workflow, withdraw a tool credential, revoke a key, suspend a service account, or block external sending. Keep the stop procedure somewhere the responsible person can reach even if the main system is down, and do not wait to understand the cause fully when there may be an ongoing leak or a harmful change.

The chapter gives a practical response sequence: stop the harm by disabling the affected tool or workflow and preventing further sending or editing, without deleting evidence or wiping logs during the response; tell the responsible person and state the discovery time and the data or account likely affected; contain the effect by revoking or rotating suspect keys, separating the affected integration and ending the relevant sessions or permissions; preserve what is needed for investigation in a protected place while limiting the circulation of sensitive data; assess the scope by checking what the agent reached and whether it performed an external action and who may have been affected, without assuming an attempted action either succeeded or failed; fix the cause and test with both normal and hostile scenarios in a safe environment; then bring the service back gradually, starting with a limited function and watching the log before expanding.

Escalation starts with an external effect, sensitive data or behaviour that is not understood. If the fault is internal, limited and reversible, the task is stopped and checked; when a boundary is crossed repeatedly or a leak is suspected, editing the instructions is not enough, so the integration is disabled and the matter escalated to the responsible person. Who speaks to affected people or to authorities is decided by management according to its policies and the country's requirements, and is not delegated to the agent.

## Usable checklists

<strong>Before running:</strong> are the task, the result and the limits of use defined? Is the data classified and what the agent does not need removed? Are keys kept outside instructions and logs, with limited permissions? Does the agent read only what it needs while editing is not required? Is internet and file content kept apart from operating instructions? Is there human approval for financial, public or irreversible actions? Have wrong, conflicting or instruction-changing inputs been tested? Is it known who stops the work and how access is revoked?

<strong>While running:</strong> is the agent using only the expected tools? Does the data it reads match the user and the task? Does it show the sources of important claims or say what it does not know? Did it stop before sending, deleting or paying when approval was needed? Are exceptions recorded without writing secrets or excess data? Are there repeated attempts or activity that does not fit the task?

<strong>After running:</strong> did the task complete without an unintended effect? Was the external action carried out after a valid approval? Are the result, the error and any human intervention recorded? Was temporary data deleted and unnecessary access expired? Did a need appear to change permissions, testing or handover instructions? And if something went wrong, is the cause recorded along with the action taken and who owns the decision to restart?

## Chapter summary

Safety is the result of concrete operational decisions: less data, hidden secrets, least privilege, outside content kept apart from orders, and output checked before it is used. A sensitive decision needs a clear human review, and automated work needs a log and a known way to stop it. When an incident is suspected: stop the effect first, keep what is needed to diagnose it, then fix, test and restart gradually.
