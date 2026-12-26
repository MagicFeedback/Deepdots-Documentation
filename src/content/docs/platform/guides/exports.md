---
title: Exports
description: Download the responses of a survey or integration as CSV or Google Sheets, or save a page as PDF.
sidebar:
  order: 9
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

You can take your responses out of the platform as a CSV file or a Google Sheet, and save results pages as PDF.

Where: **Menu › Data sources › Surveys** or **Menu › Data sources › Integrations** ([app.deepdots.com/collections/surveys](https://app.deepdots.com/collections/surveys))

Who can do this: everyone whose role can view **Integrations and surveys**.

## Export everything from a source

1. Open **⋯** on the survey or integration row and click **Export**.
2. In **Export data**, set the **Name** and the **Format**: **CSV Excel** or **Google Sheets**.
3. In **How to display the questions & answers**, pick **Rows** or **Columns**. Google Sheets also offers **Pivot (Questions in columns and answers in rows)**.
4. Optional: pick metrics to add as columns in **Select the metrics to display**, and tick **Use only completed feedbacks**.
5. Click **Export**.

This export takes every response of the source, with no date filter.

## Export a period or a filtered view

1. Open the survey or integration and go to **Results**.
2. Set the period and the answer filters on the page.
3. Click **Export results** and pick **PDF**, **CSV Excel** or **Google Sheets**.
4. For CSV, **Results** gives the totals per answer instead of one line per response.
5. Click **Export**.

The CSV and Google Sheets files follow the page's period and filters. The PDF is the Results page as you see it.

## What you get

* **CSV Excel** downloads a CSV file that opens in Excel.
* **Google Sheets** creates a new sheet, shares it with your email and opens it in a new tab. With **Pivot**, the sheet has a second tab with the numeric values.
* **PDF** saves the page as you see it.

## Other PDF exports

**Explorer** and **Dashboards** have **Export PDF** in their menu. **Signals** and **Opportunities** also export as PDF.

## Good to know

* **Rows**, **Columns** and **Pivot** include only responses whose analysis has finished. A response sent a few minutes ago may be missing. Responses received while an integration's analysis is paused do not appear in the panel or in exports, unless you choose to analyse them when you resume.
* A CSV from the row menu, or with **Results** chosen, comes from a download link that works for 24 hours.
* Values passed in the survey link (URL parameters) can be added as columns in **Rows** and **Columns**: pick them in **Metadata to add as columns**. Each one adds two columns, its name and its value. The option shows only when the survey has them. They also show in each response's **Metadata** tab.
* Sources without feedback, such as Google Cloud Storage, Amazon S3 and Amplitude, have no **Export**.
* The **Feedback** page in **Menu › Data sources** exports from **⋯** › **Export table**: see [Feedback](/platform/guides/feedback/).
