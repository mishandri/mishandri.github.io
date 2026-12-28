---
layout: post
title: "Who Is a Product Analyst?"
categories: [Product analytics]
tags: [ProductAnalytics, DataAnalytics, Career, Analytics]
---
### Reducing Decision Uncertainty

A product analyst (PA) is not "the person who builds reports" but a decision-making partner. Their work starts with a decision fork: what options exist, what we stand to lose if we are wrong, and what information is missing.

| What they do | Outcome |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Narrow the question | A clear decision fork and selection criterion |
| Gather evidence | Data, an experiment, or research tailored to that fork |
| Provide a recommendation | A conclusion with assumptions, risks, and guardrails |

> Guardrails are constraint metrics that prevent one metric from growing at the expense of another.

> Before you start calculating, check whether this is the right question and which decision it should serve.

### Role Boundaries

#### Defined by responsibility, not tools

| Role | Question it answers | What it owns |
| -------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| BI | What happened, and why, in the numbers? | Unified definitions, dashboards, semantic layer |
| PA | What should we do with the product, and what will the impact be? | Evidence design, decision metric, guardrails |
| DS / ML | What pattern, forecast, or model should we use? | Model correctness and its effect in production |
| DE / AE | Can data be delivered on time and without duplicates? | Pipelines, quality, data marts, and SLAs |

A data analyst (DA) more often answers ad-hoc business questions and prepares analyses. In a small team, roles overlap, but it is important to state explicitly who owns the decision, who owns the number, and who owns the pipeline.

### Four Shifts in an Analyst's Mindset

- **Question:** not "how do we calculate this?" but "which decision will change, and what precision is sufficient?"
- **Metric:** not a ready-made formula, but a definition, owner, version, and guardrails.
- **Method:** not a dashboard or A/B test by default, but the minimum sufficient way to test, given the constraints.
- **Conclusion:** not a report full of numbers, but an actionable recommendation with uncertainty stated honestly.

> Influence begins with the ability to distinguish an important question from an urgent one.

### Case: "Conversion Dropped—Build a Dashboard"

The PM says: "Paid conversion dropped by 12% in a week; build a dashboard."

1. **Decision fork.** If the problem is in the payment release, roll it back; if it is in traffic, change the channel.
2. **Artifact or fact?** Check the event logic, calculation window, Android/iOS share, and traffic mix.
3. **Where is it dropping?** Funnel steps × segments × app versions.
4. **What do we see?** The drop occurs only in app 5.2 on Android after the release—at the payment confirmation step.
5. **Action.** Roll back or ship a fix, set up an alert, and build a monitoring dashboard.

> If the request sounds like "build a dashboard," clarify which decision fork it should serve.

### Method Follows the Question, Not the Reverse

| Question | Suitable method | What to remember |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Where is the drop? | Funnel, cohorts, segments, data reconciliation | Describes but does not prove the cause |
| Did the release help? | A/B test or phased rollout | Requires proper randomization and power |
| Is A/B testing impossible? | Difference-in-differences, pre/post with control, switchback | Relies on assumptions; check parallel trends |
| What will happen next? | Baseline, scenarios, forecast | A forecast is not proof of effect |
| Why do users behave this way? | Interviews, usability tests, surveys | Small samples; these are hypotheses, not percentages |

First assess the cost of error, then choose the cheapest method that can withstand it, and state the limitations explicitly.

### A Metric Is a Contract

A metric is ready when it has:

- **Definition:** numerator, denominator, grain, window, exclusions—bots, employees, returns.
- **Owner:** who is accountable for the number and what they do when it deviates.
- **Guardrails:** what price of growth the team is not willing to accept.
- **Version:** what happens when the formula changes—recalculation, a new metric, or an effective date.
- **Monitoring:** freshness, volume, anomalies, and reconciliation with the source of truth.

Example: activation = share of new users who complete the key action (window: 7 days); UTC; excluding bots and employees; version 2 after the tracking release.

> If two reports calculate a metric differently, the problem is not SQL—it is the lack of a contract.

### Influence Without Hierarchy

An analyst's influence is built on trust and predictability, not hierarchy.

- **With the PM:** discusses decision forks and the cost of error, not the beauty of charts; is comfortable saying "there is not enough data yet."
- **With engineering:** comes with an event model before implementation, not a complaint after release.
- **With DE and AE:** agrees on grain, SLAs, definitions, and quality; does not fix data alone.
- **With DS and ML:** defines the business metric and the action, not just ROC-AUC; validates the effect after rollout.
- **With leadership:** translates impact into money, risk, and time; presents uncertainty as a range rather than a point estimate.

> Trust in an analyst = accuracy of commitments × transparency about limitations.

### When Analysis Is Not Needed

- **The decision has already been made and will not change.** Do not spend weeks confirming what has already been decided; record the assumptions and the metric for post-launch validation.
- **There is no data and none will be available soon.** Start with interviews, logs, or a small pilot rather than an "ideal" calculation.
- **Someone asks for a dashboard with no decision fork.** First clarify what action it is supposed to trigger.
- **A complex model where a rule would suffice.** A simple solution is faster to test and cheaper to maintain.
- **The metric does not affect any action.** That is reporting—state its cost honestly.

> Knowing when to stop and proposing a cheaper path is also an analytical outcome.

### Signs of a Strong Product Analyst

- **Problem framing:** turns a vague complaint into a decision fork and a testable hypothesis on their own.
- **Analytical judgment:** chooses a method that fits the constraints and knows where its conclusions might break down.
- **Impact:** their recommendations change decisions, and the effect is measured after release.
- **Value:** the team makes decisions faster after working with them: definitions, templates, and tools remain.

> An analyst's value is not in the number of dashboards built, nor even in the complexity of the SQL queries they write. The value lies in how much more reliably the team makes decisions under deadline pressure and with incomplete data.
