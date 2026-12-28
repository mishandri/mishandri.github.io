---
layout: post
title: '"Calculate It" Is Not a Task'
categories: [Product analytics]
tags: [ProductAnalytics, DataAnalytics, Career, Analytics]
---
### Why "calculate it" is dangerous

"Calculate revenue for March" sounds clear—until two analysts come back with two different numbers. The denominator, period, grain, filters, and—most importantly—the decision that depends on the answer are not defined.

Without these, any result can easily be dismissed as wrong: "I meant something else."

### Five questions before calculating

| Question | Why it matters | Example answer |
| --------------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------- |
| What decision will we make? | Defines the required precision and slice | Whether to roll back a 15% discount |
| What are we counting, and at what grain? | Defines the numerator and the row | Orders, not line items |
| Over what period, and compared with what? | Protects against seasonality | March vs. February, weeks 1–4 |
| What are the exclusions? | Removes noise | Bots, employees, tests |
| What precision is sufficient? | Limits the scope of work | Estimate ±1 pp |

### A formula for framing the task

A well-defined task fits into one sentence:

**Decision + metric + slice + deadline.**

Example: "By the end of the week, we need to decide whether to roll back the discount on category A; we need revenue and margin by week for March compared with February, excluding returns and B2B; a 1–2% margin of error is acceptable."

### Example: conversion to first order

The request was: "calculate conversion to first order." After clarification:

1. **Entity:** users registered in March.
2. **Numerator:** users who placed their first order within 30 days.
3. **Denominator:** all users registered during the same period, excluding bots and employees.
4. **Comparison:** February cohort, same 30-day horizon.
5. **Purpose:** decide whether to change the welcome discount.

### Agreement template

#### Document the answers before calculating:

- **Question:** what exactly do we want to know?
- **Decision and owner:** who will do what with the answer?
- **Metric definition:** formula, grain, window, exclusions.
- **Breakdowns:** segments, channels, devices, geography.
- **Validation:** what we reconcile against and how we will know the number looks off.
- **Deadline and format:** when and in what form the answer is needed.

#### Where hidden scope creeps in

- **"Just one more breakdown."** Every new breakdown requires additional data validation and explanation.
- **"Same as the last report."** The old report may have been wrong; better verify the logic.
- **"Everything you can find."** Research without a stopping criterion drags on indefinitely.
- **"By tomorrow morning."** Urgency and quality are a trade-off that should be discussed before starting.

> Five lines of written documentation save days of debate later.
> If the task does not fit into one sentence—"decision—metric—slice—deadline"—it is not ready yet.

### Common mistakes

- Clarifying "what to count" while forgetting to ask "why."
- Asking questions after the number has already been calculated.
- Agreeing to a vague "approximately" and then arguing over tenths of a percent.
- Silently substituting a metric when the data does not allow calculating the requested one.

### Task intake checklist

- Is it clear which decision will change based on the answer?
- Are the formula, period, grain, and exclusions documented?
- Is there a comparison: prior period, target, or control group?
- Are the required precision and deadline stated?
- Is it agreed what to do if the data turns out to be poor?

> First agree on what exactly you will learn; only then start calculating.
