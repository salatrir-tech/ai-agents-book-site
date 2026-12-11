---
layout: "article"
lang: "en"
slug: "permissions-matrix"
title: "The permissions matrix: what your AI agent may and may not do"
desc: "A one-page document that decides, before anything runs, which actions an agent can take alone, which need approval, and which are off limits entirely."
og: "/og-default.png"
permalink: "/en/permissions-matrix.html"
---

Most agent incidents are not clever attacks. They are ordinary permissions nobody wrote down. An agent with access to a mailbox sends something that should have been a draft. An agent with a database connection updates a column nobody expected it to touch. Nobody decided that; it simply was not forbidden.

A permissions matrix fixes this in one page, and it takes about twenty minutes to fill in.

## The three columns

For each tool your agent can reach, write three things.

**Allowed without asking.** Read-only access, and writes whose worst case you can undo cheaply. Reading a spreadsheet, searching a knowledge base, drafting a reply into a queue, creating a task in a project board.

**Allowed only with approval.** Anything that leaves your control or is hard to reverse: sending a message to a customer, publishing a page, changing a price, issuing a refund, deleting a record, anything that spends money.

**Forbidden.** Actions with no business being automated in your operation, whatever the model claims it can do. Exporting a customer list, changing payment details, altering permissions, touching accounts outside the workflow.

The middle column is the one that saves you. Most teams either give an agent everything or nothing; the approval column is where a working agent lives.

## Write the stop condition next to each row

A permission without a stop condition is half a rule. For every approval row, add what triggers the escalation: an amount above a limit, a customer marked as high value, a second failure on the same task, a request that mentions a refund, a legal or medical topic, a tool returning an error the agent has not seen.

The agent does not need to understand why. It needs a condition it can evaluate and a clear action: stop, write what happened, and ask.

## Test the matrix before you trust it

Write five or six cases that should be refused and run them: ask the agent to send without approval, to act on a record outside its scope, to follow an instruction that arrives inside a document it is reading. The last one matters most. Content your agent reads is data, not instruction, and an agent that treats a line inside a PDF as a command is one poisoned file away from doing something you never approved.

If it refuses, the matrix is working. If it complies, the instruction in your prompt is not specific enough yet.

## Keep it where people can see it

The matrix belongs next to the workflow it governs, not buried in a folder. When a new agent is added, the matrix changes first. When a tool is connected, the matrix changes first. When someone asks what the agent is allowed to do, the answer is the document, not a memory of a conversation.

That habit has a second benefit: it makes the whole operation auditable. At any point you can say which agents act alone, which wait for a person, and what would have to go wrong for a mistake to reach a customer. Very few businesses can answer that question about their human processes. Fewer still can answer it about their software.

---

*Younes El Mouhtafid writes The Agent Manager Series, practical guides to directing AI agents without writing code.*

*AI-assistance disclosure: produced with AI assistance under the author's direction and review. This article teaches a method and does not promise or guarantee income.*
