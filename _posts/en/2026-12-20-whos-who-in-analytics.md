---
layout: post
title: "Who's Who in Analytics"
categories: [Data analytics]
tags: [ProductAnalytics, DataAnalytics, Career, Analytics]
---
### Why Distinguish Between Analyst Roles

Job titles look similar, but the work is different. In one company, a data analyst builds reports; in another, they run product experiments and write SQL data marts. That is why it helps to understand who answers which question and whom to hand a task to.

| Role | Core question |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Data Analyst (DA) | What is happening in the data, and why? |
| Product Analyst (PA) | What changes user behavior and product metrics? |
| BI Analyst / BI Developer | How do we make metrics accessible, consistent, and clear? |
| Analytics Engineer (AE) | How do we turn raw data into reliable, well-understood datasets? |
| Data Engineer (DE) | How do we deliver data reliably and on time? |
| Data Scientist (DS) | What pattern or model should we look for in the data? |
| ML Engineer (MLE) | How do we train, deploy, and prevent a model from degrading? |

In a small team, one person may perform several roles.

In IT, a business analyst (BA) is more often about requirements and processes than about data analysis.

### DA and BI: Data for the Business

**Data Analyst, DA**

- Answers business questions: what happened, where the deviation is, which segments contribute.
- Performs ad hoc analysis, reports, and research; uses SQL, Excel, Python/pandas, and visualization.
- The output is a well-reasoned conclusion and recommendation, not just a table of numbers.

**Business Intelligence, BI**

- Builds governed reporting: dashboards, a semantic layer, a metrics catalog, and access controls.
- A BI analyst is stronger in data modeling, DAX, and report performance.
- The goal is a single source of truth and scalable dashboards (Power BI, Tableau, Looker, Superset).

### PA and AE: Product and Reliable Data

**Product Analyst, PA**

- Studies user behavior: funnels, activation, retention, cohorts, features, A/B tests.
- Connects product changes to metrics and revenue; helps decide what to do, not just what happened.
- Strengths: SQL, statistics, experiment design, product thinking.

**Analytics Engineer (AE)**

- Turns raw data into clean data marts: dbt/SQL, tests, documentation, versioning.
- Sits between DE and DA/BI: eliminates duplicate calculations and conflicting versions of the same metric.
- This is neither infrastructure nor dashboards—it is the layer of trusted data.

### DE, DS, and ML Engineer: Engineering and Models

**Data Engineer (DE)**

- Builds pipelines: sources → storage → data marts; ETL/ELT, orchestration, quality, SLAs.
- Tools: SQL, Python, Airflow/Dagster, Spark, Kafka, cloud DWHs.
- Owns data freshness and reliability, not product insights.

**Data Scientist and ML Engineer**

- DS looks for patterns and builds models: forecasting, segmentation, causality.
- An ML engineer takes the model to production: serving, feature store, drift monitoring, retraining.
- In a small team, one person may cover both roles.

### How They Work Together

1. **Question.** The business or PM brings a problem: conversion dropped, churn increased, revenue does not reconcile.
2. **PA/DA** turns it into a question, a metric, and a hypothesis; determines which data is needed.
3. **DE** provides the sources, pipeline, and freshness.
4. **AE** builds the data marts and validates quality.
5. **DA/BI** produces the breakdown and dashboard.
6. **PA** tests the hypothesis and designs the experiment.
7. **DS/ML** step in if a forecast or scoring is needed.
8. **ML engineer** deploys the model to production.
9. **Analyst** measures the effect and ensures the metric does not improve at the expense of others.

> This is a single chain: if data is missing or dirty, every subsequent step breaks.

### Analyst and Data Engineer

- **Data requirements:** the analyst describes the event, grain, fields, history, and refresh frequency.
- **Data contract:** for events and tables, the field composition, formats, and SLAs are agreed in advance.
- **Lineage:** it is important to understand where the data came from and what transformations were applied.
- **Separation of responsibilities:** DE fixes the pipeline; the analyst validates the logic and interpretation.
- **Shared language:** duplicates, late-arriving data, time zones, missing values, and schema changes.
- **Good practice:** build quality checks and documentation rather than firefighting on report day.

### Analyst and ML Engineer

- **Task and metric:** the analyst helps determine what we are predicting and which action will change the metric.
- **Data and features:** the analyst knows the domain and helps validate labeling and data leakage.
- **Model metrics:** precision, recall, ROC-AUC, and calibration need to be translated into business language.
- **Experiment:** A/B design, uplift, and control group matter more than a pretty training curve.
- **Ownership:** ML owns the model and production; the analyst owns the conclusion and business impact.
- **When ML is not needed:** when a rule, segment, or simple analysis solves the problem faster and more cheaply.

### Should Analysts Get into Engineering?

**Short answer:** basic engineering—yes; deep engineering—only deliberately.

- **SQL:** aggregations, window functions, CTEs, query plans, and an understanding of how the warehouse works.
- **Data model:** grain, normalization, star schema, data marts, keys, and relationships.
- **Python and automation:** pandas, scripts, regex, APIs, and JSON.
- **Tools:** git, command line, ETL/ELT, orchestration, and basic cloud DWH work.
- **Quality:** data tests, reconciliations, checks for duplicates, missing values, and freshness.
- **Optional:** Spark, Kafka, Kubernetes, and MLOps—these are separate professions.

> Engineering literacy is needed to understand data provenance and speak the same language as DE.

### Career Paths for Analysts

- **DA/PA → Analytics Engineer:** SQL, dbt, modeling, and tests—the closest engineering transition.
- **DA/PA → Data Engineer:** pipelines, orchestration, cloud, and software engineering.
- **DA/PA → DS/ML:** statistics, ML, experiments, and MLOps.
- **Stay an analyst:** deepen product, causality, statistics, and communication—this is also career growth.

**Key takeaway:** a strong analyst is a ***T-shaped specialist***: deep expertise in the domain and metrics, but broad foundational knowledge of engineering and tools.

*Do not chase the tech stack at the expense of your ability to ask the right questions.*

> Role matters more than title: an analyst is someone who turns data into a decision, not the person who lists the most tools.
