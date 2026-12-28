---
layout: post
title: "Product Questions"
categories: [Product analytics]
tags: [ProductAnalytics, DataAnalytics, Career, Analytics]
---
### A question is the interface between a decision and data

A vague question such as "why did retention drop?" can keep a team busy for weeks. A good question starts with the decision: "Should we roll back the new onboarding?" "Should we cut the low-cost traffic channel?"

A good question:

- names the decision and the alternatives;
- specifies the baseline, time period, and precision sufficient for making the choice;
- allows for the answer "no" or "not enough data";
- accounts for the cost of error: what happens if we are wrong?

> A good question is one you can answer "no" to, and that answer will change the action.

### Five types of questions

| Type | Example | How it is answered / resolved |
| ------------------------------ | -------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Diagnostic | Where is the drop? | Funnel, cohorts, segments, reconciliation |
| Causal | Did the release help? | A/B test, quasi-experiment |
| Forecast | How many will come in Q3? | Baseline, scenarios, model |
| Evaluative | How convenient and clear is it? | Interviews, usability testing, surveys |
| Prioritization | What should we do first? | Impact × confidence / cost, adjusted for time horizon |

Mixing question types is a source of debate: a descriptive question is asked to prove causality, while a causal question is answered with a pretty chart.

### Question ladder

Using "retention dropped" as an example:

1. **What happened?** D30 fell from 35% to 30% (5 pp, ≈14% relative) in March; check whether the definition of activity changed.
2. **Where?** Examine cohorts, channels, platforms, and activation steps.
3. **Why?** Formulate hypotheses about the mechanism: a new screen, traffic quality, seasonality.
4. **What should we do?** Roll back, iterate, change the channel, or collect more data.
5. **How do we verify?** A/B test, phased rollout, or holdout cohort; metric and guardrails.

Do not jump from level 1 to level 3: before diagnosing the cause, those are just hypotheses.

### Case: "retention dropped, figure out why"

1. **Situation:** The PM asks for an urgent root cause of the D30 drop.
2. **Clarify the decision:** If onboarding is the culprit, fix or roll it back; if the channel is the culprit, revisit acquisition spend.
3. **Check artifacts:** Has the window, activity definition, or share of new cohorts changed?
4. **Narrow down:** The drop is only among March cohorts from paid traffic, after the onboarding release.
5. **Mechanism:** Users do not reach the key action on the new step.
6. **Verify the fix:** A/B test or phased rollout with new users; guardrails: error rate and churn.

> A strong question narrows the search space rather than expanding it.

### Question decomposition

A large question is broken down into parts, each of which can be answered.

- **DAU** = new + retained + returning users.

> The groups do not overlap. Retained users were active yesterday and today; returning users were not active yesterday. For management decisions, "returning" users should be split into short-term return and reactivation (inactive for N days, with N explicitly defined).

- **Revenue** = DAU × conversion to paying × ARPPU.

> All three components must use the same window (day or month). ARPPU = revenue / paying users (calculated per paying user, not per all active users).

- **Paid conversion** = conversion (visit → cart) × conversion (cart → payment).

> Both conversions must use the same unit of analysis: either both by visits or both by users. Do not mix users with visits.

- **Cohort retention** = activation rate × post-activation return rate of activated users.

> Both rates apply to the same cohort. This is retention from activation; if D30 is calculated from registration, that is a different metric—define the starting point explicitly.

### A hypothesis is a bet with a criterion

We believe that *[change]* will cause *[effect]* among *[segment]* within *[timeframe]*, because *[mechanism]*. It will be refuted by: *[result]*. We will test it with: *[method]*, guardrails: *[...]*, business threshold: *[minimum effect worth implementing]*, test MDE: *[what the test can detect with the given sample size]*.

**Good hypothesis:** "We believe that *shortening onboarding from 5 to 3 steps* will cause *a 3–5 pp increase in activation* among *new users* within *2 weeks*, because *fewer users drop off during registration*. It will be refuted by: *an activation increase below the business threshold (3 pp) or a guardrail breach (higher error rate)*. We will test it with: *an A/B test on new users*, guardrails: *error rate and churn*, business threshold: *3 pp*, test MDE: *2 pp*."

> Important: MDE is a property of the test design (sample size, α, power), not a desired effect. If the MDE is larger than the business threshold, the test will not detect a meaningful effect—you need a larger sample or a different design.

**Bad hypothesis:** "improve onboarding."

> If you cannot name the result that would refute your hypothesis, it is not a hypothesis—it is a belief.

### How much analysis is enough

Depth depends on the cost of error and the cost of getting an answer.

| Situation | What to do |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Decision is reversible, answer is cheap | Quick snapshot; decide and move on |
| Decision is expensive, testing is feasible | A/B test or phased rollout |
| Testing is slow or impossible | Interviews + proxy metrics + checkpoints |
| Error is irreversible | Invest in design, data, and external validation |
| No data, urgent decision | Decide with explicit assumptions; record the metric and review date |

An ideal answer in a month is worse than a good answer in a day when the decision is reversible. For irreversible decisions, the cost of waiting is justified.

### Seven questions before SQL

- Do we have data for this question, and what is its quality: freshness, completeness, duplicates?
- Which decision will change based on the answer, and what will we do in each scenario?
- What do we already know, and which beliefs are we testing?
- What precision is needed: direction, order of magnitude, or specific percentage points?
- Who is in the base, what is the window, and what counts as activity?
- What could have changed in the data, product, or environment?
- What evidence would convince a skeptic, and what would refute it?

If the first two questions have no answers, do not open SQL: you risk producing a rigorous answer to the wrong question.

### Anti-patterns in question framing

- "Why did it drop?" with no baseline, period, or decision—an endless search.
- "Confirm that the feature works"—confirmation seeking instead of testing.
- "Pull data for X" with no decision fork—a report for the sake of a report.
- A question for which there is no data and no plan to collect it.
- A question framed around a predetermined answer—the analyst knows what they want to hear and shapes the wording accordingly.
- Mixing types: attributing causality to a descriptive question.
- Applying the same depth to reversible and irreversible decisions.
- An answer like "the average went up" without segments, cohorts, and guardrails.
- A metric with no owner and no guardrails—a good question, but the answer will not become a decision.

> Frame the question so that the answer changes an action rather than merely satisfying curiosity.
