---
layout: "article"
lang: "en"
slug: "measuring-agent-team"
title: "How to tell whether your AI agent team is actually working"
desc: "Four measurements that separate a real agent operation from an expensive demo: accuracy on a fixed sample, time per task, cost per task, and rework rate."
og: "/og-default.png"
permalink: "/en/measuring-agent-team.html"
---

<figure>
<svg viewBox="0 0 760 178" role="img" aria-label="Four measurements: accuracy on a fixed sample, time per task, cost per task, rework rate" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="30" y="30" width="166" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66" stroke-width="1"/>
<text x="113" y="66" text-anchor="middle" fill="#0d3b66" font-size="14" font-weight="700">Accuracy</text>
<text x="113" y="92" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">on a fixed sample</text>
<rect x="212" y="30" width="166" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="1"/>
<text x="295" y="66" text-anchor="middle" fill="#0d3b66" font-size="14" font-weight="700">Time</text>
<text x="295" y="92" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">per task</text>
<rect x="394" y="30" width="166" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66" stroke-width="1"/>
<text x="477" y="66" text-anchor="middle" fill="#0d3b66" font-size="14" font-weight="700">Cost</text>
<text x="477" y="92" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">per task</text>
<rect x="576" y="30" width="166" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="1"/>
<text x="659" y="66" text-anchor="middle" fill="#0d3b66" font-size="14" font-weight="700">Rework</text>
<text x="659" y="92" text-anchor="middle" fill="#5b6773" font-size="11" font-weight="400">rate</text>
<text x="380" y="158" text-anchor="middle" fill="#1d7874" font-size="12" font-weight="700">the same four numbers, before and after, on the same sample</text>
</g></svg>
<figcaption>Four numbers that show whether the team is working, measured on the same sample before and after.</figcaption>
</figure>

The most common mistake after a successful agent pilot is to stop measuring. The demo worked, the team is happy, the workflow runs, and nobody can say whether it is better than what came before. A month later the output quality has drifted, and no one can prove it because there is no baseline.

Four numbers prevent that, and none of them require new software.

## 1. Accuracy on a fixed sample

Keep a set of twenty to fifty cases with known correct answers: real tasks, with the right outcome recorded by a person. Run the agent on them, score the results, and repeat monthly and after any change to the model, the instructions, or the tools.

A percentage on its own is not the point. The point is the trend, and the specific failures. Two or three wrong answers out of forty tell you what to fix; a rising error rate tells you something in the system moved.

## 2. Time per task

Measure the wall-clock time from task start to a result a person accepts. Include the waiting: a draft produced in ten seconds that sits in a queue for a day is a one-day process.

Compare it with the human baseline you recorded before the agent existed. If you did not record one, record it now with a stopwatch for a week; it is the only way to know whether the agent is buying you anything.

## 3. Cost per task

Add the subscription or API cost, the cost of the tools the agent calls, and the human minutes spent reviewing. Then divide by the number of tasks that were actually accepted.

That last word matters. Cost per attempt flatters any system. Cost per accepted result is the honest number, and it is the one that tells you whether a task is worth automating at all.

## 4. Rework rate

How often does a person have to correct, redo, or escalate the output? A team that produces fast drafts which are rewritten twice is slower than a team that produces fewer, cleaner ones. Track rework separately from accuracy, because rework is where the hidden hours live.

## Put them on one page, once a week

A weekly scoreboard of those four numbers, plus the volume handled, takes fifteen minutes and catches almost everything: a silent quality drift, a cost creeping up after a tool change, a queue forming behind an approval step, a task that should go back to being done by a person.

The discipline is the value. An agent operation without a scoreboard is a set of promises. With one, it is a business process you can defend, adjust, and price.

---

*Younes El Mouhtafid writes The Agent Manager Series, practical guides to directing AI agents without writing code.*

*AI-assistance disclosure: produced with AI assistance under the author's direction and review. This article teaches a method and does not promise or guarantee income.*
