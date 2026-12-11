---
layout: "article"
lang: "en"
slug: "agent-is-a-management-problem"
title: "Why an AI agent is a management problem, not a prompting problem"
desc: "The difference between asking a model for text and directing an agent that acts: goals, limits, review gates, and the questions a manager has to answer before anything runs."
og: "/og-default.png"
permalink: "/en/agent-is-a-management-problem.html"
---

Most people meet AI in a chat window. They type a request, they get text, and tomorrow they start again from nothing. That habit is hard to unlearn, and it is the main reason so many agent projects stall: people treat an agent as a better prompt box, when it is closer to a new employee who works very fast, never gets bored, and cannot tell when it is about to do something expensive.

An agent differs from a model in one decisive way. The model produces a response. The agent directs its own steps and uses tools within limits you set, then observes the result and decides what to do next. That loop is what makes agents useful, and it is also what makes them a management problem. You are no longer choosing words; you are choosing goals, permissions, stop conditions, and how you will check the work.

## The four questions before anything runs

Before an agent touches a real task, four answers need to exist in writing.

**What is the result?** Not the activity. "Follow up on late orders" is activity. "Every order more than seven days late has a message drafted in the customer's thread by 10am" is a result you can check.

**What may it touch?** An agent that can read your inbox is useful. An agent that can send from your inbox is a different risk class entirely. Write the permitted actions down, and write the forbidden ones next to them, because the forbidden list is the part people skip and later regret.

**When must it stop?** Every agent needs at least one condition that ends its autonomy and hands the decision to a person: an amount above a threshold, a customer who has complained before, an output that fails a check twice, a tool that returns an error the agent has never seen.

**How will you know it was right?** Pick the method before the first run: a sample you read yourself, a match against an existing record, or a human approval before anything leaves the building. If you cannot describe the check, you are not ready to delegate the action.

## Autonomy is a dial, not a switch

The useful question is not "should this be an agent" but "how much autonomy does this task deserve". A draft that a person reviews is cheap to get wrong. A sent message, a changed price, a payment, or a deleted record is expensive. Set the dial by the cost of the worst plausible mistake, not by how impressive the demo looked.

That single rule resolves most arguments about whether a task is "ready" for AI. If the worst mistake is a bad paragraph you delete, run it wide. If the worst mistake is money leaving an account or a customer receiving something false, keep a person in the loop and make the agent stop before the irreversible step.

## What a manager actually does all day

Once a few agents run, the work stops being technical. It becomes the ordinary work of management: writing clear instructions, deciding who owns which outcome, reviewing samples, correcting drift, and noticing when a process quietly stops producing what it used to.

That is good news for anyone without a coding background. The skills that make a good manager of people, made explicit and written down, transfer almost directly. The skill that does not transfer is improvisation. An agent cannot read your mood or infer what you meant. It executes what you wrote, which is why the writing has to be better than what you would say out loud to a colleague.

## Start smaller than feels interesting

The reliable first project is one repeated task, one tool, one stop condition, and one check you perform yourself for two weeks. If the output is consistently good and you can explain why, widen it. If you cannot explain why it worked, you have a demo, not an operation.

The difference between an agent hobby and an agent operation is not the model, the framework, or the number of automations. It is whether the work is defined, limited, reviewed, and measured. That is management, and it is learnable.

---

*Younes El Mouhtafid writes The Agent Manager Series, practical guides to directing AI agents without writing code.*

*AI-assistance disclosure: produced with AI assistance under the author's direction and review. This article teaches a method and does not promise or guarantee income.*
