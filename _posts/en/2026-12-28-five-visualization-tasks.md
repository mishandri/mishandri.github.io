---
layout: post
title: "Five Visualization Tasks"
categories: [BI analytics]
tags: [BI, DataAnalytics, Career, Analytics, Dashboards]
---
### What a BI Analyst Does
The key difference between a **BI analyst** and other analysts is that a BI analyst focuses on building and maintaining data visualization platforms rather than performing one-off data processing or gathering requirements.

The work revolves around the cycle "question — data — analysis — visualization — conclusion."

#### Core areas of responsibility:
- **Gathering stakeholder requirements.** Clarifies business objectives to determine which data and metrics are needed, and translates requests into specific analytical tasks.
- **Data collection and cleansing.** Extracts information from various sources: CRMs, ERP systems, ad platforms, databases, and analytics services. Then identifies and resolves errors and duplicates and standardizes data into a consistent format.
- **Data visualization.** Uses BI tools (Power BI, Tableau, DataLens, etc.) to build clear reports and interactive dashboards that help stakeholders quickly assess key performance indicators.
- **Data analysis.** Identifies patterns, compares metrics, forms hypotheses, and answers questions such as how demand is changing, which channels bring in customers, and where the business is losing money.
- **Formulating conclusions and recommendations.** Explains what is happening in the business, what drives the changes, and what can be improved.
- **Reporting automation.** Sets up scheduled report refreshes and integrations so that data is always up to date and does not require manual exports.

### A chart is an answer to a specific question
Visualization is not about aesthetics or showing all the data at once. It shortens the path from a table to a decision: the eye grasps shape, difference, and outliers faster than a person can read rows.

*Rule of thumb:* first define the question, then identify the type of task, and only then choose the chart. One chart — one question.

> If you cannot name the question the chart answers, you should not build it.

### Five visualization tasks

| Task | Question | Basic form |
|---|---|---|
| Comparison | Who is larger, and by how much? | Sorted bar chart, dot plot |
| Distribution | How are values spread? | Histogram, box plot |
| Relationship | Does one variable change together with another? | Scatter plot |
| Composition | What is the whole made of? | Stacked bar chart, 100% bar |
| Trend over time | What has changed over time? | Line chart, columns over time |

> Comparison and trend over time are the most common tasks in business reports.

> Composition is almost always better shown as a stacked bar rather than a pie chart.

### What the choice looks like in practice
#### Example:
12 traffic channels; you need to understand where to allocate budget.
1. **Question:** Which three channels generate 80% of conversions?
2. **Task type:** comparison and ranking.
3. **Form:** horizontal sorted bar chart with values labeled.
4. **Validation:** the sum of shares and the denominator used; check whether channels with different economics are mixed together.

If the question is "*has it improved?*", you need a trend over time with the same window and baseline, not a single-day snapshot.

### A single number does not describe a distribution
An average order value of RUB 2,400 and a median of RUB 1,500 characterize different aspects of the distribution: a few large orders pull the mean upward.

**Why this matters for decisions:** a "for the average customer" discount may not reach the typical buyer, yet it will reduce margin on large orders.

### Common mistakes
- **One chart for two questions:** trend and channel comparison on the same canvas.
- **A pie chart for ranking:** slices are hard to compare visually, and the ordering of shares is not apparent.
- **A line chart for categories:** connecting "Moscow — Kazan — Novosibirsk" with a line is meaningless.
- **A scatter plot without handling overplotting:** 10,000 points in a single blob do not reveal a relationship.
- **A non-zero baseline on bar charts:** bar length starts to mislead.

### Trade-off: overview vs. detail
An executive dashboard typically contains 3–5 charts that answer questions, not 20. Investigating an anomaly requires a separate detailed view: the same data, but with filters and labels.

A useful technique is small multiples: one chart form, many small panels by segment. This keeps comparisons valid while preserving detail.

### Chart selection checklist
- What single question does the chart answer?
- Is it comparison, distribution, relationship, composition, or trend over time?
- Can the value be read without hovering?
- Does sorting help answer the question?
- Does the axis or area distort the magnitude?
- Is it clear what exactly is being counted and for what period?

> Question and decision first, chart type second. Form follows the task, not habit.
