---
title: Reports and schedules
description: Create a report, read and export it, change its settings and have it run again on a schedule.
sidebar:
  order: 2
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Reports turn your feedback into a document you can read, export and send. A report runs once or again and again on a schedule.

Where: **Menu › Reports** ([app.deepdots.com/insights/reporting](https://app.deepdots.com/insights/reporting))

Who can do this: everyone whose role includes reports can open and export them. Creating, editing, regenerating and deleting reports each need that right in your role.

## Find and open a report

1. Go to **Menu › Reports**. Each row shows the report, its **Type**, **Schedule**, **Status**, **Created by** and when it was **Updated**.
2. Narrow the list with **Type**, **Status** or **Search reports**.
3. Click a report with the status **Ready** to open it. To go back, click **All reports**.

Other statuses: **Pending** (still being generated), **Failed**, **No data** (no responses in its period, so nothing was generated or sent) and **Check settings** (its settings need a change).

## Create a report

1. Click **New report**.
2. Choose how to start:
   * Describe the report under **What report do you want to create?** and send it. The assistant opens a new chat and builds the report with you there.
   * Or pick a type under **or start from a report type**: **Standard reports**, or **Custom · saved from the agent** for reports your team built with the assistant.
3. Give it a **Name**. Click **Add description** if you want one.
4. In **Runs**, choose **Once, now** or **On a schedule**.
5. Set what goes in on the **Data** tab (period, sources, filters, KPIs) and what it shows on the **Content** tab (language, sections, format). More settings are under **Format and fine tuning**.
6. Click **Create**. The report is generated and appears in the list.

## Run a report on a schedule

1. In **Runs**, choose **On a schedule**.
2. Under **Schedule**, pick a **Preset** (**Daily**, **Weekdays**, **Weekends**, **Monthly (day 1)**, **Monthly (first business day)**, **Bimonthly (days 1 and 15)** or **Custom** days) and the **Hour** and **Minute**.
3. Save the report. The **Schedule** column shows when it runs; a report without one shows **One-off**.

Times are in Central European Time (CET, CEST in summer). A report can start a couple of minutes after the time you set.

## Edit, regenerate or delete a report

Open the **⋯** menu on a report's row:

* **Edit**: change its name, schedule, data and content, then click **Save**.
* **Regenerate**: build the report again now. Its recipients get no new email unless you tick **Email it again to its recipients**.
* **Copy link**: a link to the report for teammates.
* **Delete**: remove the report.

## Export a report

On the report page, click **Export** and choose **PDF**, **Word (.docx)** or **Google Docs**. A KPI Report is a slide deck: it exports as **PDF**, **PowerPoint (.pptx)** or **Google Slides**.

To email a report each time it is ready, see [Report emails](/platform/guides/report-emails/).

## Good to know

* A scheduled report that has not run when expected shows **Delayed**. It tries again at its next time, or you can regenerate it.
* Google Docs and Google Slides copies are shared with your own email only.
* **Edit** is offered for standard reports and for reports you saved from the assistant. You can change the name, the schedule and the report's settings. Saving a change to the name, description or schedule does not run the report again; changing its settings does.
