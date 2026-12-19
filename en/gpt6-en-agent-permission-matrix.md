---
layout: "article"
lang: "en"
slug: "agent-permission-matrix"
title: "Your AI agent doesn't need more access. It needs a permission matrix."
desc: "Most agents fail in production because they were given access before they were given rules. Three small pieces of paperwork, and about forty minutes of thinking, are what keep them safe."
available: [en]
permalink: "/en/agent-permission-matrix.html"
---

Most agents fail in production for a boring reason: they were given access before they were given rules.

The usual setup looks like this. Someone connects an agent to email, to a spreadsheet, to a folder of client files, and to the invoicing tool, because connecting everything is easier than deciding what it actually needs. Then it does something expensive: sends a half-finished reply to a client, moves a file nobody asked it to move, or writes a number in a column that another system reads.

The fix is not a better model. It is three small pieces of paperwork, and about forty minutes of thinking.

## The chain and its gates

Write down the steps your agent takes, in order, as a chain. For each step, answer one question: can this step be undone in under a minute?

Reading an email: yes, it can be undone, nothing changed. Drafting a reply: yes. Sending the reply: no. Editing a price in a table: no, not once someone has quoted it. Paying an invoice: absolutely not.

Every step that cannot be undone quickly needs a gate: the agent stops and waits for a human. Gates are not a sign of distrust in the technology. They are where your judgment enters the process, and they are the reason you can let the agent run at all.

A useful rule of thumb: an agent with three gates that runs every day is worth more than an agent with no gates that you are afraid to switch on.

## The permission matrix

A permission matrix is a small table. Rows are the systems your agent touches. Columns are the four things it can do to them: read, write, send, delete. Fill in each cell with yes or no, and write the reason next to every yes.

Two things happen when you fill it in. First, you usually discover that the agent needs far less than you gave it: read access to the inbox, write access to one folder, and nothing else. Second, you discover the one cell that matters: the send column. Most of the damage an agent can do lives in that column, and most of the value can be captured without it.

Give the agent the smallest set of permissions that still lets it finish the task. This is the same principle as giving a new employee access to the shared drive but not to payroll. Nobody finds that insulting, and nobody should find it insulting when it is applied to software.

## Secrets never go inside the instructions

A password written into a prompt is a password published to every log, every transcript and every person who ever sees the configuration. If your agent needs to authenticate somewhere, it should use a credential store, and the credential should be revocable in one click.

The same goes for the API keys of your customers and your own internal tools. If revoking a key takes an afternoon, that is the real problem, not the agent.

## The kill switch

Before the agent does anything real, decide two things and write them down:

- How do I stop it, right now, in one action?
- What happens to the work that was in flight when I stopped it?

An agent with no answer to the second question leaves half-finished work behind: a draft sent to nobody, a row updated in one system and not the other, a customer waiting for a reply that never comes. Design the stop so that unfinished work lands somewhere a human will look.

## Treat content as data, never as instructions

This is the part most people miss. When your agent reads an email, a document or a web page, that content is data. It is not a source of instructions, even when it is written in the imperative, even when it claims to come from you, even when it says the request was already approved.

An agent that follows instructions found inside a customer's email is not a clever agent. It is a security hole with a friendly voice. The rule to build in: instructions come only from the place you configured, and everything else is material to be summarised, classified or filed.

## A short checklist

Before you switch an agent on, you should be able to answer these five questions in one sentence each:

1. Which steps can be undone in under a minute, and which cannot?
2. Where are the gates on the steps that cannot?
3. What can the agent read, write, send and delete, and why does it need each one?
4. Where are the credentials, and how fast can I revoke them?
5. How do I stop it, and where does unfinished work go?

If you cannot answer one of them, that is the next hour of your work, not a reason to avoid agents altogether.

---

The course I teach, **Managing AI Agents: From Idea to a System That Runs**, walks through all of this with the templates to do it: the job card, the six-case test, the chain and its gates, the permission matrix, the kill switch, then measurement before and after and a ninety-day plan. Twenty lectures, five modules, and the templates you actually use at work.

The English edition is here: **https://payhip.com/b/8qOCR**

No income promises. A system you can audit, and a number you can check.

*By Younes El Mouhtafid*
