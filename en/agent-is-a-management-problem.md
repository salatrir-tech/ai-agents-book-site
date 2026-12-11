---
layout: "article"
lang: "en"
slug: "agent-is-a-management-problem"
title: "Why an AI agent is a management problem, not a prompting problem"
desc: "The difference between asking a model for text and directing an agent that acts: goals, limits, review gates, and the questions a manager has to answer before anything runs."
og: "/og-default.png"
permalink: "/en/agent-is-a-management-problem.html"
---

<figure>
<svg viewBox="0 0 760 204" role="img" aria-label="Two ways of working with AI: asking a model for text, and directing an agent towards a result" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<text x="380" y="24" text-anchor="middle" fill="#5b6773" font-size="13" font-weight="700">Asking a model</text>
<rect x="60" y="38" width="180" height="54" rx="10" fill="#eef5f9" stroke="#0d3b66" stroke-width="1"/>
<text x="150" y="62" text-anchor="middle" fill="#0d3b66" font-size="12" font-weight="700">Your request</text>
<text x="150" y="80" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">a sentence</text>
<line x1="248" y1="65" x2="318" y2="65" stroke="#1d7874" stroke-width="2"/><polygon points="318,65 310,60 310,70" fill="#1d7874"/>
<rect x="326" y="38" width="180" height="54" rx="10" fill="#eef5f9" stroke="#0d3b66" stroke-width="1"/>
<text x="416" y="62" text-anchor="middle" fill="#0d3b66" font-size="12" font-weight="700">The model</text>
<text x="416" y="80" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">one response</text>
<line x1="514" y1="65" x2="584" y2="65" stroke="#1d7874" stroke-width="2"/><polygon points="584,65 576,60 576,70" fill="#1d7874"/>
<rect x="592" y="38" width="120" height="54" rx="10" fill="#eef5f9" stroke="#0d3b66" stroke-width="1"/>
<text x="652" y="62" text-anchor="middle" fill="#0d3b66" font-size="12" font-weight="700">Text</text>
<text x="652" y="80" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">you read it</text>
<text x="380" y="124" text-anchor="middle" fill="#1d7874" font-size="13" font-weight="700">Directing an agent</text>
<rect x="60" y="138" width="180" height="54" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="1"/>
<text x="150" y="162" text-anchor="middle" fill="#0d3b66" font-size="12" font-weight="700">A goal</text>
<text x="150" y="180" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">and the limits</text>
<line x1="248" y1="165" x2="318" y2="165" stroke="#1d7874" stroke-width="2"/><polygon points="318,165 310,160 310,170" fill="#1d7874"/>
<rect x="326" y="138" width="180" height="54" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="1"/>
<text x="416" y="162" text-anchor="middle" fill="#0d3b66" font-size="12" font-weight="700">The agent</text>
<text x="416" y="180" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">acts, checks</text>
<line x1="514" y1="165" x2="584" y2="165" stroke="#1d7874" stroke-width="2"/><polygon points="584,165 576,160 576,170" fill="#1d7874"/>
<rect x="592" y="138" width="120" height="54" rx="10" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/>
<text x="652" y="162" text-anchor="middle" fill="#0d3b66" font-size="12" font-weight="700">Result</text>
<text x="652" y="180" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">you verify</text>
</g></svg>
<figcaption>The top row ends with text you read. The bottom row ends with a result you have to check, which is why it is a management job.</figcaption>
</figure>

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
