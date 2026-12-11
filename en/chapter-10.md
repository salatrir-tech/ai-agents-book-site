---
layout: "article"
lang: "en"
slug: "chapter-10"
title: "Chapter 10: measuring how an agent team performs — summary"
desc: "Summary of chapter 10: the baseline, the evaluation set, measures of accuracy, completion, time, cost and errors, fair comparison before scaling, a small-team dashboard, and a periodic evaluation log."
og: "/og-chapter-10.png"
available: [ar, en]
permalink: "/en/chapter-10.html"
---

<p class="lead">"It feels faster" or "I liked the output" is not enough. Measurement here is a tool for making a decision: improve the agent, keep it, narrow its role, or stop it.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="From a baseline to a decision" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Baseline</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">how the work runs today</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Test set</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">real cases and criteria</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Fair comparison</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">same difficulty, same terms</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Decision</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">improve, widen or stop</text>
</g></svg>
<figcaption>Drawn for this site: the path that ties measurement to a decision in chapter 10.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 340" role="img" aria-label="A dashboard for a small team" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="30" y="26" width="220" height="120" rx="10" fill="#0d3b66"/>
<text x="140" y="56" text-anchor="middle" fill="#fff" font-weight="700">1. Baseline</text>
<text x="140" y="82" text-anchor="middle" fill="#dbe7f0" font-size="11">what exactly happens today</text>
<text x="140" y="102" text-anchor="middle" fill="#dbe7f0" font-size="11">time · human time · errors · cost</text>
<text x="140" y="126" text-anchor="middle" fill="#dbe7f0" font-size="11">never assume it is "zero"</text>
<rect x="270" y="26" width="220" height="120" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="56" text-anchor="middle" fill="#0d3b66" font-weight="700">2. Evaluation set</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">usual, hard and ambiguous cases</text>
<text x="380" y="102" text-anchor="middle" fill="#5b6773" font-size="11">criteria written before results</text>
<text x="380" y="126" text-anchor="middle" fill="#5b6773" font-size="11">and a set never used for tuning</text>
<rect x="510" y="26" width="220" height="120" rx="10" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/>
<text x="620" y="56" text-anchor="middle" fill="#0d3b66" font-weight="700">3. A fair comparison</text>
<text x="620" y="82" text-anchor="middle" fill="#5b6773" font-size="11">tasks of similar difficulty and data</text>
<text x="620" y="102" text-anchor="middle" fill="#5b6773" font-size="11">settings held fixed for the round</text>
<text x="620" y="126" text-anchor="middle" fill="#5b6773" font-size="11">a reviewer who does not know the source</text>
<rect x="30" y="164" width="700" height="66" rx="8" fill="#fff" stroke="#e2e8ee"/>
<text x="380" y="190" text-anchor="middle" fill="#0d3b66" font-weight="700">The measures are read together, never alone</text>
<text x="380" y="214" text-anchor="middle" fill="#5b6773" font-size="11.5">accuracy · completion · time (and median) · cost per task · errors and rework · satisfaction · human involvement · productivity · return</text>
<rect x="30" y="248" width="700" height="76" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="380" y="274" text-anchor="middle" fill="#8c1c2b" font-weight="700">From a measure to a decision</text>
<text x="380" y="296" text-anchor="middle" fill="#8c1c2b" font-size="11.5">locate the fault: thin input, vague criteria, instructions, a tool, a permission, or a judgment that needs a person</text>
<text x="380" y="314" text-anchor="middle" fill="#8c1c2b" font-size="11.5">then: improve · run in a limited scope · scale gradually · stop</text>
</g></svg>
<figcaption>Drawn for this site: the measurement path as chapter 10 describes it.</figcaption>
</figure>

## Start from the result, not from the number of agents

A digital team is not successful because it contains many agents or uses a particular platform. Success is measured by how far it reaches a useful result within acceptable limits of quality, permission and cost. So measurement starts with a practical question: which decision will this measurement help us make? It might be: can the agent prepare a product description draft for review? Or is it better to leave replies to customer complaints with an employee?

For every task, write a result that can be observed. "Improve customer service" is a general aim, while "sort a customer message into the right topic, summarise it, and route it to the right employee without losing an essential fact" is a result that can be tested. Also define what counts as a failure: routing to the wrong department, dropping a refund request, or sending an unauthorised reply. Errors are not equal; a formatting error in a paragraph is not the same as a financial action or a disclosure of private information.

## The baseline: what happens today?

A baseline is a documented description of how the current method performs before the change, whether that is manual work, ordinary automation or a single assistant. Do not assume the baseline is "zero" just because agents have not been used yet; manual work can be very good, and it has a cost, a time and risks that should be counted.

Choose a period or a sample that represents normal work, and record for each task: the size of the work, the time from start to delivery, the time a person actually spent, the result accepted, errors, rework, and the direct cost. Keep waiting time apart from active work time when the delay comes from waiting for an approval or for data, and write down the sample's context: task type, the channel it arrived on, its level of complexity, and any unusual conditions.

Do not compare a quiet day after go-live with a busy week before it. Compare similar tasks, or split them into categories such as a common question, a request needing research, and a sensitive complaint. When the volume of requests, the employee's experience or the task instructions change, record it so the effect of a change is not wrongly credited to the agent. The baseline can be a simple reference system: if the agent handles invoices, compare it with the employee or the existing automatic rules, not with an imaginary system that never errs.

## The evaluation set: a test sample you return to

An evaluation set is a group of cases and inputs used to test performance against defined criteria: earlier messages with personal data removed, synthetic requests the team wrote, or cases a domain expert reviews. Each case carries a description of what happened, what result is acceptable, and which errors matter. Do not fill the set with easy examples; include the usual, the hard, the ambiguous and the exceptions that appear in real work.

Start with records that may legitimately be used, removing or altering anything that identifies people where needed, and add cases designed to test specific weak points: an incomplete message, conflicting instructions, a question outside the agent's scope. A person who knows the work reviews the reference answers, and the model's suggestions are not treated as reference truth just because they are written confidently. Keep a fixed set for comparison, and add new cases from operations after reviewing them.

Write the success criteria before seeing the results of the new version: "the agent must identify the right department, keep the order date and number, and not send a final reply when the policy is unclear". That limits moving the evaluation rules to justify a wanted result. A task may need more than one criterion: correct classification, complete fields, compliance with policy, and a clear summary. Evaluation does not mean every answer has one form; in summarising, several versions may be right, so define the essential features that must survive, then assess their accuracy and completeness, combining a human checklist with an automatic measure.

## The measures that explain performance

- <strong>Accuracy:</strong> the share of results that are correct by a stated definition, showing the rate of each error type separately when some errors are more serious than others, because an overall average can hide that the system is excellent on common questions and poor on sensitive requests.
- <strong>Completion rate:</strong> tasks finished to the quality standard divided by tasks started, with a note on whether completion means producing a draft or finishing after human review. A partial or out-of-scope piece of text does not count as completion.
- <strong>Time to finish:</strong> from a defined start to a defined end, recording total time, active human time and waiting time. Show the median next to the average, because a few long cases can distort the average.
- <strong>Cost per task:</strong> platform, usage and related service fees, plus the cost of review time, rework and maintenance tied to the task. Show setup costs separately from recurring cost so the cost of building does not blur into the cost of running.
- <strong>Error rate:</strong> tasks with a defined error divided by tasks evaluated, recording the error type, its severity and where it happened, with a simple scale: low, medium, high. Important incidents should be traceable to the case, version and settings that produced them.
- <strong>Rework rate:</strong> the share of tasks that needed correction or a re-run, with the reason (missing information, factual error, unacceptable wording, integration failure, the user changing the request) and the extra time it caused.
- <strong>Customer satisfaction:</strong> measured with a suitable question after the service, a later complaint review, or an operational measure with a clear link, not by the tone of the agent's reply. Record how many people answered, because those who respond may not represent all customers.
- <strong>Human involvement rate:</strong> defined precisely: a quick review, a substantive correction, a decision the agent does not own, or rescuing a failed task. A low rate is not a goal in itself; when involvement prevents a high-impact error it is a deliberate part of the design.
- <strong>Productivity:</strong> the volume of accepted work over a period or per hour of work, not the raw output count, stating whether the figure includes setup and maintenance time. Read it beside accuracy, errors and satisfaction, because productivity can rise while quality falls.
- <strong>Return on investment:</strong> the value of the benefits compared with the costs over a period, in the simple form (benefit − cost) ÷ cost. Explain how the benefit was attributed to the system: hours actually saved, or losses avoided that can be shown. Do not confuse time freed in theory with revenue actually earned; when the money value cannot be estimated with confidence, show the time and quality differences separately instead of a false ratio.

## A fair comparison before scaling

When comparing a human method with one run by an agent, make the tasks similar in difficulty, available information and deadline. Use the same cases where possible, or split them at random into two balanced groups. Do not re-use the same example unchanged if the system was tuned on it; keep a test set that was never used for tuning, so you measure generalisation rather than memorisation.

Compare the outputs of both methods against one standard, and preferably keep the assessor from knowing which result came from the agent, because that reduces the effect of expectation. Where possible, ask a second reviewer to assess a sample and record where they disagree so definitions get clearer. Automatic evaluation is useful for repeated sorting but needs calibration against samples a person reviewed, because model judgments can be affected by answer order or length.

Hold the version of the instructions, model, tools and settings fixed for the whole test round, and record any change to the knowledge base, connection permission or platform version. Generative systems may give different results for the same input, so repeat tests on important cases or record the variation, rather than picking the single best output. Break the result down by work category, channel and risk level, respect data privacy, and do not hide a weak small category by folding it into a large average.

## A dashboard for a small team

Keep the dashboard to one page, with each measure defined, the period and the source stated, and do not fill it with figures that lead to no decision. The chapter presents a template where each measure has: its calculation or definition, the baseline, the current team value, the local target, and a signal that calls for a check. Example signals: a decline in a high-risk category, many tasks stopping or completing only formally, an apparent saving matched by a larger human burden, a repeated consequential error, a substantive intervention hidden by a low average, raw output rising while quality falls, or an unearned benefit and an undercounted cost.

The numbers in the cells come from your own measurement, and a local target is set after understanding the baseline, the level of risk and what the team can bear. Do not import another company's target into your context without checking it. A stopping rule can be descriptive: "no automatic sending while price or refund accuracy stays unconfirmed", rather than a numeric threshold the data does not support.

## The periodic evaluation log

Keep a short record of every round: the measurement date, the task name, a description of the baseline, the source of the sample and how it was chosen, the number and categories of cases, the acceptance criteria, the version of instructions and tools, the results for each measure, representative error examples, human review time, any unusual operating conditions, and then the decision, the owner and the next review date. This record is what lets you understand why a result changed instead of guessing.

Shop example: before the trial the team records a sample of ordinary messages, marks by hand the correct department and the fields that must not be lost, and measures active time, total time, errors and rework count. The agent then handles another similar set without sending any message to a customer, and an employee reviews the sorting and the summary. If sorting time falls but cases appear where the agent confused a cancellation request with a status question, declaring the trial a success because it was faster is not enough: the manager reviews the type of error and its effect, improves the sorting rule, and re-tests on the same cases and on a new set. If the target category improves without a decline in the other measures, limited operation with continuous monitoring can follow; if the consequential error repeats, the human decision stays at the routing point.

## From a measure to a decision

When a result is weak, locate the fault before changing everything: thin input, vague criteria, the agent's instructions, a tool that does not return the data, insufficient permission, or a case that needs human judgment. Tie each change to the error type it targets, and re-test on a fixed set plus new cases, so you know whether the improvement is real or only an improvement on familiar examples.

Review the dashboard at a rhythm that fits the volume and risk of the work: a low-volume task may be reviewed weekly or monthly, while an action that affects customers' money or data needs closer review and clear stop signals. Review the measures themselves too: a speed measure may become useless when quality is the concern, and an accuracy rate may not be enough when rare errors have large effects.

Give each measure an owner and a clear responsibility: who confirms the sample is sound? Who classifies an error? Who approves moving the agent to a higher permission level? Who stops it when a fault repeats? The aim is understanding and improving the process while respecting the privacy of employees and customers, not sterile surveillance of individuals.

Measurement supports judgment, it does not replace it: a decision to scale combines how well the results fit, the limits of the risk, the full cost and user satisfaction. If performance is good in a narrow scope, widen it gradually with evaluation continuing; if the result is unstable or does not cover the important cases, keep operation limited; if the risk or cost exceeds the expected value, stop the experiment or redesign the task.

## Chapter summary

Measurement starts with a baseline describing current work, then an evaluation set representing real cases, and success criteria written before the trial. Accuracy, completion, speed, cost, satisfaction, errors, rework, human involvement, productivity and return are read together, the result is not reduced to a single number, and different samples or shifting settings are not compared as though the comparison were fair. Everything is recorded, and every round turns into a specific decision: improve, run in a limited scope, scale gradually, or stop.
