---
title: Signals
description: See what changed for the worse, how much it may cost if nothing changes, and why it happened.
sidebar:
  order: 17
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Signals show what you risk losing. Every night the analysis compares a recent period with the one before it and flags what moved: more complaints, less praise, a KPI getting worse, a source that went quiet.

Where: **Menu › Signals** ([app.deepdots.com/signals](https://app.deepdots.com/signals))

Who can do this: everyone whose role includes Signals. Every user can turn their own signal emails on or off. **Deep dive** is only shown to people who can ask the assistant.

## Read the summary

The card at the top, **What needs your attention**, sums up the alerts in the current view.

* The headline is a prediction of what you lose if nothing changes, for example "+2,078 problems more in the next 4 weeks if nothing changes" or "−3 pts of your NPS total if nothing changes". It is an estimate, not a promise.
* The line under it counts the alerts and says where to start.
* The tiers split the alerts by how much they weigh in your total: **Critical** (it clearly moves the total), **High** (it shows in the total) and **Watch** (a real change that weighs little). Click a tier to see only those. **All** shows them all again.
* The chart shows the last weeks. The dashed line is the next 4 weeks if the alerts keep their pace.

## Choose what to watch

The first selector of the filter bar decides what the signals are about (**Group signals by**):

* **Volume**: how much people talk. By **Topic**, by **Integrations** (each source) or by **Metric** (each value of a metric, such as one store).
* **Impact**: how a KPI moves. By **Topic**, **Integration** or **Metric**. Pick the KPI in the **KPI** filter.

Then narrow the list:

* **Type**: **Mentions** (all feedback), **Problems** or **Praises**. For a source, **Mentions** reads **Responses**.
* **Period**: **Last 1 day**, **Last 7 days**, **Last 30 days** or **Last 90 days**. Each compares those days with the same number of days before them.
* The signal kinds below, shown in the bar. Click one to see only that kind.

## Signal kinds

| Signal | Volume views | Impact views |
|---|---|---|
| **Spike** | Up 50% or more against the previous period | Up 10 points or more |
| **Rise** | Up 20% or more | Up 3 points or more |
| **Plunge** | Down 50% or more | Down 10 points or more |
| **Drop** | Down 20% or more | Down 3 points or more |
| **Uptrend** | Up for 4 periods in a row | Up for 4 periods in a row |
| **Downtrend** | Down for 4 periods in a row | Down for 4 periods in a row |
| **No data** | The source has sent no feedback in the last few days | Same |

Whether a change is bad news depends on what it counts: more problems is bad, less praise is bad, a lower KPI is bad.

## Alerts and other changes

By default the list shows only alerts: rising complaints, or KPIs getting worse, with moderate or high confidence.

* Click **Show all · +N** to also see the other changes. **Only alerts** goes back.
* Each signal has a confidence: **High confidence** (95% or more), **Moderate confidence** (80% to 95%) or **Low confidence** (below 80%, based on few responses). Low confidence signals are never alerts.

## Read a row

Each row shows the topic, source or value, with tags under the name: the type or the KPI, **New** (first found in the latest analysis), **Forecast** and the period. Then:

* **Signal**: the kind of change.
* **Before** and **Now**: the two periods. Hover a number to see its dates.
* **Change**: the difference in its own unit, for example "+38 problems (+45%)" or "−2.1 pts".
* **Forecast**: a prediction of the next 4 weeks if nothing changes. Only shown when the same method got the last 4 real weeks right; otherwise the cell shows a dash.
* **Relevance**: **Critical**, **High** or **Watch**.

## Open a signal

Click a row. A panel opens with the period, the **Change** and the **Signal**, and a report in short sections: **What happened**, how it compares with the rest (other sources, other values or all responses), **What explains it** with customer quotes in their own words, **Since when?** and **What to do**. **Open feedback** under a quote opens the full answer.

A change that is not an alert has no report yet. Click **Generate report**: it takes a few minutes, you can close the panel and come back, and the report is kept for everyone.

* **Deep dive** opens a new chat with a question about this signal already written. You can change it before you send it. See [Ask the assistant](/platform/guides/requests/).
* **Export** downloads the signal and its report as a PDF, once the report is written.

## Get new signals by email

1. Pick the product in the header.
2. Click the bell button (**Email me new signals**). You get one email a day with the new **Critical** signals. No email is sent on a day without a new Critical signal. Click it again to stop.

See [Emails you get](/platform/guides/notification-emails/).

## Search, save and share

* The search box finds a signal by name. The filter button narrows by data source and metric.
* The **⋯** menu has **Saved filters**, **Reset**, **Copy link** and **Export PDF** (the whole view). See [Projects, products and filters](/platform/guides/filters-and-selectors/).

## Good to know

* Signals are built per product, every night. If today's are not ready yet, the page says so: check back later.
* When a source goes quiet, its drops are shown as one **No data** signal instead of many.
* On an Impact view, "Responses changed" warns that the number of answers moved a lot, so the KPI may have changed because different customers answered.
* "Signals are off for this product" means the product does not create signals. "Signals are not updated automatically for this product" means you see the last ones created. Both are set on the product, in the **Processing** tab. See [Products and context](/platform/guides/products-and-context/).
* For gains (what to fix to win), see [Opportunities](/platform/guides/opportunities/). To read the feedback behind a topic, see [Explorer](/platform/guides/explorer/).
