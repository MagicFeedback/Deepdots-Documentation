---
title: Metrics and KPIs
description: Create the metrics read from every piece of feedback, build KPIs from them, and choose where they show.
sidebar:
  order: 13
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

A metric is something measured in every piece of feedback, such as a store, a brand or a rating. A KPI is a score calculated from metric values, such as a CSAT or an NPS.

Where: **Menu › Settings › Metrics** ([app.deepdots.com/metrics](https://app.deepdots.com/metrics)) and **Menu › Settings › KPI** ([app.deepdots.com/kpis](https://app.deepdots.com/kpis))

Who can do this: people whose role includes the **Metrics** permissions. Creating, editing and deleting are separate permissions.

## Metric types

The **Type** filter on the Metrics page shows three kinds:

- **Automatic** (**Auto** in the **Type** column): created for you from a field your source already sends, such as a column or a survey question. It stays out of filters and dashboards until you turn it on.
- **Manual**: created by you, usually read from the feedback text following the metric's **Query**.
- **KPI**: a score calculated from other metrics. These are managed on the KPI page.


## Create a metric

1. On the Metrics page, click **New metric**.
2. Click **Use templates** to start from a ready metric, or fill in the form yourself.
3. Fill in **Name**, **Description**, **Metric Name**, **Product**, **Type** and **Goal**.
4. Add the **Values** it can take, the **Query** (what to look for in the feedback) and some **Examples**.
5. Choose **Use as filter** and **Restricted**, then click **Send**.

## Edit or delete a metric

Open the **⋯** menu on the metric's row:

- **Edit** opens the same form. Click **Update** to save.
- **Assign** links the metric to the sources it should be read from.
- **Delete** removes it after you confirm.

On an **AUTO** metric most fields are locked, because the source decides them.

## Favourites, dashboards and filters

The icons on each metric row switch these on and off:

- **Favourite** (the heart): the metric shows as its own filter in the filter bar of **Dashboards** and **Explorer**.
- **Show in dashboards** / **Hide from dashboards**: whether dashboards can use it.
- **Use as filter** / **Stop using as filter**: whether it can be picked as a filter.

## Create a KPI

1. On the KPI page, click **New KPI**.
2. Enter a **Name** and pick the **Product**.
3. Choose the type: **CSAT**, **NPS** or **Net score**, and whether **Higher is better**.
4. Under **Metrics and how each value counts**, click **Add a metric**. Place every value as **Positive**, **Neutral**, **Negative** or **Not counted**.
5. Check the **Preview**, then click **Save**.

## Edit a KPI

Click the KPI in the list. In the **⋯** menu of a row you also find:

- **Make default**: the KPI used when a dashboard or Opportunities has none picked.
- **Delete**.

## Good to know

- Every value has to be placed before a KPI can be saved. Values left **Not counted** stay out of the total.
- The **Preview** counts all responses so far. Nothing is saved until you click **Save**.
- A restricted metric is only visible to roles allowed to see restricted metrics.
- Changing a metric's question only affects new feedback. Changing how a KPI counts the values also changes past results.
- When you have not picked a KPI, dashboards and Opportunities show the default KPI.
