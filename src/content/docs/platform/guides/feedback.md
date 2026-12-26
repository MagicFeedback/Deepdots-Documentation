---
title: Feedback
description: Read and search every answer you receive, filter them, and see what the analysis found in each one.
sidebar:
  order: 19
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

The Feedback page lists every answer you receive, from every source, one by one. Next to each answer you see what the analysis found in it: problems, praise, topics and metrics.

Where: **Menu › Data sources › Feedback** ([app.deepdots.com/feedback](https://app.deepdots.com/feedback))

Who can do this: everyone who can see feedback.

## What is on the page

* Cards with the totals for your filters: **Feedback**, **Problems**, **Praises** and your main KPI, each with its change over the last 30 days.
* A **Timeline** of the three over time. Switch between **Total** and **By data source**.
* The list, in three tabs: **Feedback** (the answers), **Problems** and **Praises** (what the analysis found in them). Each tab shows its count.

The product at the top right of the page decides which feedback you see. See [Projects, products and filters](/platform/guides/filters-and-selectors/).

## Read the list

In the **Feedback** tab, each row is one answer:

| Column | What it shows |
|---|---|
| **Date** | When the customer gave the feedback. |
| **Source** | The survey or integration it came from. |
| **Status** | Where the analysis is: **In queue**, **Processing**, **Done**, **Partial** or **Error**. |
| **Quality** | How useful the answer is: low, medium or high. Hover over it to see why. |
| **Summary** | A short summary of the answer. |
| **Problems**, **Praises**, **Metrics** | How many of each the analysis found in it. |

In the **Problems** and **Praises** tabs, each row is one problem or praise, with its **Date**, its name, the **Customer Quote** it comes from and its **Source**.

**Partial** means the analysis finished but part of it is missing, such as the summary or the problems. Use **Regenerate** to complete it.

## Search and filter

1. Type in the search box. In **Feedback** it looks in the title, the summary and what the customer wrote (survey answers, call transcripts and reviews; not support tickets). With no dates set, the search covers the last 90 days, up to today; clear the dates to search everything. In **Problems** and **Praises** it looks in their name and reason.
2. Set the date range, **Data source** and **Metrics** in the filter bar. Favourite metrics also appear as their own filters.
3. For more, open the **⋯** menu and click **More filters**: **Status**, **Quality**, and in the **Feedback** tab also **Completed** (only finished survey answers) and a minimum and maximum number of **Problems** and **Praises**. Click **Save** to apply them.

The **⋯** menu also has **Saved filters**, **Reset**, **Copy link** and **Export table**.

## What the analysis adds to each answer

Every answer is read when it arrives. The analysis adds:

* **Problems**: what went wrong for the customer, each with a reason and the customer's own words.
* **Praises**: what the customer liked, in the same way.
* **Topics**: every problem and praise is filed under one or more topics of your [topic tree](/platform/guides/topic-tree/).
* **Metrics**: the values read from the answer or sent by the source, such as a store, a plan or a score. See [Metrics and KPIs](/platform/guides/metrics-and-kpis/).
* A **Summary** and a **Quality** level.

These are what [Explorer](/platform/guides/explorer/), dashboards, [Signals](/platform/guides/signals/) and [Opportunities](/platform/guides/opportunities/) count.

## Open one response

Click a row in any tab. The response opens in a panel on the right:

1. At the top: the source and **Original source**, a link to the answer in the tool it came from, when there is one.
2. **Details**: the **Status**, the **Quality** and the dates. Click to open it.
3. **Summary** and **Original text**: the answer as the customer wrote it. For a survey, every question with its answer. For a call, the **Transcription**.
4. Tabs with what was found: **Problems**, **Praises**, **Metrics**, **Metadata** (the extra data sent with the answer), and **Profile** or **Journey** when the source sends them.

Each problem and praise shows its topics and the customer's quote. **See the original** shows the quote in the customer's language. The thumbs next to it tell us if the analysis got it right or wrong.

With a response open, **Copy link** gives a link that opens the same response.

## Export

1. Open the **⋯** menu and click **Export table**.
2. Choose the format:
   * **CSV Excel**: pick **Feedback**, **Problems**, **Praises** or more than one. You get an Excel file with one sheet for each.
   * **PDF**: the page as you see it.
3. Click **Export**.

The Excel file follows the filters on the page. To export every answer of one source, see [Exports](/platform/guides/exports/).

## Good to know

* New answers show **In queue** or **Processing** until the analysis ends. Their problems and praise appear when it is **Done**.
* Answers can be in any language. Problems, praise and summaries are shown in the language of your product.
* Saved filters are kept in your browser. They do not follow you to another computer.
* In **Details**, people who can edit feedback see **Regenerate**, and people who can delete feedback see **Delete**. **Regenerate** analyses that answer again, at no extra cost and without counting towards your monthly analysis limit. Deleting cannot be undone.

