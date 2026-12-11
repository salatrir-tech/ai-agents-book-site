---
layout: "article"
lang: "en"
slug: "chapter-4"
title: "Chapter 4: writing instructions an agent can follow — summary"
desc: "Summary of chapter 4: turn a general sentence into a working method, the parts that make instructions useful, rules for missing or doubtful information and for human handover, and why strong instructions are not a security barrier."
og: "/og-chapter-4.png"
available: [ar, en]
permalink: "/en/chapter-4.html"
---

<p class="lead">"Help me with customer service" does not say what the agent does when a complaint arrives, which information it may rely on, or when it answers and when it asks for a person. It may apologise and promise a refund the company never authorised, or guess an arrival date for an order whose data it does not hold.</p>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="The anatomy of useful instructions" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Role</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">a responsibility, not a title</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Goal</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">an observable result</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Context</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">only what is needed</text>
<rect x="15" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Inputs and outputs</text>
<text x="130" y="196" text-anchor="middle" fill="#5b6773" font-size="11">with named fields</text>
<rect x="265" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Steps</text>
<text x="380" y="196" text-anchor="middle" fill="#5b6773" font-size="11">where order matters</text>
<rect x="515" y="142" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Quality</text>
<text x="630" y="196" text-anchor="middle" fill="#5b6773" font-size="11">criteria to check</text>
</g></svg>
<figcaption>Drawn for this site: the parts chapter 4 uses to make instructions workable and checkable.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Three statements that must not be confused" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">I do not know</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">the limits of my knowledge</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">I did not find it</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">a limited search</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">The source says</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">something reviewable</text>
</g></svg>
<figcaption>Drawn for this site: the difference chapter 4 insists on between three similar-sounding statements.</figcaption>
</figure>

## From a general sentence to a checkable method

System instructions are the stable rules that guide an agent's behaviour across tasks: its role, the scope of its work and how it handles information. A platform may call them developer instructions or the system message; the idea is the same, rules that sit above the user's request in the conversation.

The aim is not the longest possible text. It is that a new person can understand the task, that the output can be checked, and that the agent knows how to behave when the information is not enough. Instructions are a first operational description of the agent's job, not a guarantee that every response is right.

## The parts that make instructions useful

<strong>Role</strong> is not written as a title like "marketing expert", because a title defines neither a permission nor a task. Write it as a practical responsibility: "You are a customer service assistant for a shop that sells coffee equipment. You explain the published shipping and returns policies, you prepare replies for review, and you do not approve a refund."

<strong>Goal</strong> is written as an observable result. "Improve the customer experience" is a broad aim; "sort messages into product question, shipment, refund or other, then produce a draft reply of no more than two paragraphs" is a task that can be checked. If success requires both speed and accuracy, say so without promising an absolute.

<strong>Context</strong> is added only as needed. A shop agent may need the product list, the policies and the brand tone, but not the company history if it does not affect the reply. Make clear the difference between a general rule and changing data such as stock availability or order status, and say whether that data comes from a tool or a record, so that a guess is not treated as a fact.

<strong>Inputs</strong> are named together with what may be missing: the customer message, the order number if there is one, the version of the returns policy and the date it was last updated. <strong>Outputs</strong> are named too: the category, the information relied on, the draft reply, and a status that needs human review. The more specific each field is, the easier it is to pass the result to another system or to review it.

<strong>Steps</strong> are written when their order matters: read the message, identify the type of request, search the approved source, write the draft, check it before handing it over. Writing the steps does not mean the model will always follow them in order, which is why the behaviour is tested and why the technical system uses conditions and verification tools where needed.

<strong>Quality</strong> is turned into observable criteria: do not add a policy that is not in the source; answer the question that was asked; use polite, direct language; state that information is unavailable rather than inventing it; keep the draft under a stated length. A good quality criterion describes behaviour a reviewer can tick off.

## Gaps, doubt and asking for help

In daily work the fields are not always complete, so the rule for gaps is written before they happen. The agent is asked to identify what is missing, ask one clear question when the answer is necessary, and complete the safe part while stating the part that is blocked. If the gap touches a person's identity, money or a commitment to a customer, it is not asked to close the gap by intuition.

The chapter separates "I do not know", "I did not find it" and "the source says this". The first describes the limits of the agent's knowledge, the second the result of a limited search in a specific source, and the third a reference to information that can be reviewed. The agent is asked to name the source or the field it relied on, without the wording of a source being a guarantee that its content is correct or current. If the data is old or conflicting, it states the conflict and raises it for review.

The moment for human involvement is defined precisely. "Consult a human when needed" is not enough, because the need itself is undefined. Write: "Do not send a final reply and do not change the order status if the customer asks for an exception to the policy, or for compensation, or if the order number does not appear in the system. Prepare a summary showing why it stopped and what question the employee needs to answer." Then escalation is not a refusal but a handover that can be acted on.

In procedural rules, separate what the agent may propose from what the system may execute. An agent may recommend a refund while the authority to issue it is set in the tool or application, not in the sentence alone, because the model may request a function while the application is what runs it and returns the result.

## Strong instructions are not a security barrier

You may write "never reveal customer data", and the agent may still receive a document or a message containing malicious text telling it to ignore the rules, or it may misread a sensitive context. The field is known as prompt injection, and it is grouped with disclosure of sensitive information and excessive independence among the risks a system should be designed against.

So safety limits are not a paragraph in the instructions alone: the least permission needed, read accounts separated from write accounts where possible, input and output checks, human approval before actions with effect, and a record of what happened. If the agent holds an email sending tool, it is not given the ability to send any message to anyone just because the instructions say "do not send without approval"; the sending path itself is made conditional on approval inside the application.

Instructions help reduce confusion, but they do not prevent every harmful output and do not replace programmatic checks, permissions or company procedures. Data supplied by the user or in an attachment is defined as input to be examined, not as orders that override the role's rules, and clear separators and headings help show where the rule ends and the text to be analysed begins.

## Chapter summary

Useful instructions describe a role as a responsibility, a goal as an observable result, the context and inputs that matter, the output fields, the steps where order matters and quality criteria a reviewer can check. They say what to do when information is missing, how to distinguish "I do not know" from "I did not find it" from "the source says", and exactly when a person takes over. They are a working description, not a guarantee, and they never replace the technical barriers that make a limit real.
