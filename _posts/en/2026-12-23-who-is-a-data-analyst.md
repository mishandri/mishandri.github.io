---
layout: post
title: "Who Is a Data Analyst?"
categories: [Data analytics]
tags: [DataAnalytics, Career, Analytics, Data Analyst]
---
### What the business is buying

**A data analyst (DA)** turns raw data into an answer to a business question: what is happening, why, and what to do about it. The work is measured not by the number of reports but by the decisions that rely on them.

| Business question | What the DA does | Outcome |
| ------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| Revenue fell by 8% | Validates the data, segments, and channels | Hypothesized cause and next step |
| Should we change the price? | Calculates elasticity and scenarios | Range of impact and risks |
| Where are we losing customers? | Builds funnel and cohort analyses | Point of loss and its scale |

> If no one changes anything after the analysis, it was not analytics—it was a retelling of a table.

### How a DA differs from BI and PA

Roles differ not by tools but by the type of decision and the repeatability of the work.

| Role | Objective | Typical output |
| -------- | -------------------------------------------------------------------- | ----------------------------------------------------- |
| DA | One-off analysis for a specific question | Answer, calculation, recommendation |
| BI | Ongoing reporting and unified metrics | Dashboard, semantic layer |
| PA | Product decisions and effect validation | Decision metric, experiment |
| DE | Data delivery and quality | Pipelines, data marts, SLAs |

In a small team, one person may cover several roles, but responsibilities should be stated explicitly: who owns the number, who owns the decision, and who owns the pipeline.

### One problem, three perspectives

Example: "revenue fell by 8% in a week."

1. **BI** shows on the dashboard where and when the drop occurred.
2. **PA** decides whether to change onboarding or pricing and designs an experiment.
3. **DA** checks whether this is an artifact: data freshness, returns, traffic mix, segments.

Often the drop has a simple explanation: the marketing budget allocation changed or the data mart failed to refresh. Finding this is the DA's job.

### Tools serve the method

- **SQL** is the primary language for querying and aggregating data; most analyses run on it.
- **Python or R**—when statistics, modeling, or complex transformations are required.
- **Excel and BI**—for quick validation and presenting results.

Strength lies not in the list of technologies but in the combination: understanding the question, choosing a sufficient method, validating assumptions, and explaining the conclusion.

### Signs of mature work

- **There is a decision fork.** Before calculating, it is clear which decisions are possible and what will change based on the answer.
- **There is a contract.** The metric definition, period, filters, and owner of the number are documented.
- **There is validation.** The number is reconciled against the source or an alternative cut.
- **There are boundaries.** Assumptions, uncertainty, and what could invalidate the conclusion are stated.
- **There is a next step.** It is clear who will do what with the result.

### Common mistakes

- **A report instead of an answer.** The requester asks to "calculate" and gets a number or a dashboard without a conclusion.
- **Perfect data instead of sufficient data.** Waiting a week for a fully validated data mart when the decision is needed tomorrow.
- **Working in a vacuum.** Calculating without talking to the person who will make the decision.
- **Silence about assumptions.** The conclusion sounds more definitive than the data allows.

### When analysis is not needed

- The decision has already been made and will not be revisited—record the assumptions and the metric by which you will validate the result after launch.
- There is no data and none will be available soon—start with interviews or a small pilot.
- Someone asks you to confirm a predetermined answer—say so honestly and offer to test the alternatives.
- The question has no impact on anything—it is just reporting, and it is worth stating its cost outright.

> Knowing when to stop and propose a cheaper path is also an analytical outcome.

### Pre-start checklist

- Which decision does the question serve, and who makes it?
- What is already known, and which answer would change the plan?
- What data is available now, and what is its quality?
- What precision is sufficient for this decision?
- How will I validate the number before anyone else sees it?

> An analyst's value lies in the reliability of the team's decisions, not in the number of tables and charts.
