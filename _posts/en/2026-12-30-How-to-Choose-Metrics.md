---
layout: post
title: "How to Choose Metrics Instead of Collecting Numbers"
categories: [Product analytics]
tags: [ProductAnalytics, DataAnalytics, Метрики, Аналитика]
---
### A Metric Is a Decision-Making Tool
A metric exists not for the sake of *“knowing the number”* but to *change an action* (influence a decision): ship a fix, roll back a release, reallocate resources, or pause an activity.

#### Fitness check:
- What decision will be made if the metric deviates from its norm?
- Who is the owner, and what will they do?
- What threshold counts as normal, and what counts as an alert?
- How often do we review it, and how fresh does the data need to be?

> If a number cannot change a single action, it is not a metric — it is decoration for a report.

### Four Classification Axes

| Axis | Categories | Examples |
|---|---|---|
| Purpose | financial — profit; marketing — CAC; operational — cycle time; product — retention; HR — eNPS | profit, CAC, cycle time, retention, eNPS |
| Management level | strategic — market share; tactical — LTV; operational — support response time | market share, LTV, support response time |
| Data type | absolute — revenue; relative — CR; composite — LTV/CAC; qualitative — NPS | revenue, CR, LTV/CAC, NPS |
| Horizon | leading — activation; lagging — revenue | activation → retention → revenue |

**Classification** is not a label but a way to agree on which decision a metric serves and how often we review it. The same metric can belong to several categories at once.

### One Metric, Different Roles

| Metric | Purpose / Management level / Horizon | Context / decision |
|---|---|---|
| Churn rate | product / tactical / lagging | decision: rethink onboarding and retention scenarios when churn rises |
| LTV | product and financial / strategic / lagging | decision: approve acquisition budget, assess channel payback |
| ROMI | marketing / tactical / lagging | decision: reallocate budget across channels, cut off unprofitable ones |

Arguing about *“which category does this metric belong to?”* is pointless. The better question: *“what decision do we use it for, and what will we change if it deviates?”*

For a CEO, revenue is a strategic, lagging metric; for a head of sales, it is operational. Context matters more than the label.

#### A strong metric is not necessarily *expressed in money*, but it must have *a transparent link to the financial outcome*.

### Metrics: Who Works for Whom?
**Business metrics** describe the outcome: revenue, profit, company valuation.

**Product metrics** are the drivers a team can act on: activation, retention, conversion, feature usage.

| Business question | Product driver | How they connect |
|---|---|---|
| Revenue is not growing | conversion, ARPPU, retention | drivers directly affect the number of paying users and average order value, which determine revenue |
| Churn is rising | activation, time-to-value, usage frequency | early signals make it possible to forecast future churn and act before it spikes |
| Growth is expensive | CAC, LTV, payback | the product shapes acquisition payback: retention and engagement lower the per-customer cost |
| Profit is falling | margin, refunds, support load | the product changes the economics: better experience reduces refunds and service costs |

### Leading and Lagging Metrics
**Lagging metrics** — revenue, profit, churn — show the outcome when it is already too late to change anything.

**Leading metrics** — activation, time-to-value, frequency of the key action — move earlier and suggest what to do.

#### The value chain:
traffic → signup → activation → key action → retention → revenue.

The further left a metric sits, the stronger the product's influence on it — and the weaker its link to money.

Look not for the *“earliest”* metric, but for the one whose link to retention or revenue is backed by data.

That link is validated through history, cohorts, and experiments — not faith.

> A leading metric without a validated link to the outcome is just another number.

### Absolute, Relative, and Composite Metrics
- **Absolute** — revenue, number of users: good for scale, poor for comparing periods and segments.
- **Relative** — conversion, retention, share: comparable, but sensitive to the denominator and the composition of the base.
- **Composite** — LTV/CAC, ROMI, unit economics: answer a business question, but hide their components.
- **Qualitative** — NPS, CSAT, CES: show perception, do not replace behavior, and depend on the sample.

#### Examples:
- A rising average order value alongside a falling order count can mask declining overall revenue.
- A rising conversion rate against a shrinking user base distorts the true scale of engagement.
- An NPS rise based on twelve responses is not statistically reliable.

### Case Study: “We Need to Grow DAU”
A PM sets a goal: grow DAU by 10%. Before pushing more notifications or buying more traffic, let's break it down:
1. **Why does the business need it?** DAU is not an end goal but a proxy metric for engagement; its value depends on its link to retention and revenue.
2. **What is it made of?** DAU decomposes into three flows: new users, retained users, and returning (reactivated) ones.
3. **What growth is acceptable?** If DAU growth comes from cheap, unvetted traffic, the number will go up — but the share of valuable users will drop, worsening the product's long-term economics.
4. **What will we limit it by?** Guardrails: churn, notification opt-outs, complaints, D30, margin.
5. **How will we verify it?** An A/B test or a staged rollout; success is not “DAU went up” but “it grew sustainably, with no guardrail degradation.”

> First figure out what value — and money — the metric's growth is supposed to serve.

### Metric Passport
#### What to pin down before calculating:
- **Definition:** numerator, denominator, grain, window, time zone.
- **Exclusions:** bots, employees, test accounts, refunds and cancellations.
- **Owner and decision:** who reviews it, at what deviation, and what they do.
- **Threshold and cadence:** daily, weekly, monthly.
- **Version and history:** what changed and when; how to compare old and new periods — so that periods are compared correctly and different metric definitions are not mixed.
- **Source and quality:** where the data comes from, how quickly it arrives, what checks are in place.

A metric passport spares you chat arguments over “why is your number different” and makes period comparisons meaningful.

### Common Mistakes
#### Typical traps:
- Piling metrics onto a dashboard with no decisions or owners attached.
- Confusing a product metric with a business goal.
- Optimizing a single metric without guardrails.
- Comparing absolute numbers across different bases and periods.
- Drawing sweeping conclusions from averages without segmentation and cohort analysis — a sure way to make a decision on distorted data.
- Retroactively changing a metric's definition.
- Picking a fashionable metric without validating its link to retention or money.

> A good metric answers not “how much?” but “what should we do?”