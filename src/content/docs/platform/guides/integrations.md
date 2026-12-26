---
title: Integrations
description: Connect a source that brings feedback into your product, see its results, edit it, pause its analysis or its import.
sidebar:
  order: 8
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

An integration is a source that brings feedback into a product: your app or website, a support tool, a review site, a file drop or a data warehouse. Surveys have their own page: see [Surveys](/platform/guides/surveys/).

Where: **Menu › Data sources › Integrations** ([app.deepdots.com/collections/integrations](https://app.deepdots.com/collections/integrations))

Who can do this: everyone whose role has **Integrations and surveys** sees the list. Adding needs **Create**, editing and pausing need **Edit**, deleting needs **Delete** in that row of the role.

## Add a source

1. Click **New integration**. The **Add data** page opens.
2. Find the source with **Search sources**.
3. On its card:
   * **Connect** signs you in to that service first. When it is connected, click **Add data**. **Reconnect** renews the sign-in.
   * **Add data** opens the setup form directly.
4. Fill in the form: **Name**, **Description**, the product, and the source's own fields.
5. Click **Save**.

The cards come from the sources available to your project. They include:

* **App or website**: your site, web app or mobile app. It adds analytics, popups, contacts and goals.
* Help desks, CRMs and other tools: Zendesk, Dixa, Puzzel, Herodesk, ServiceNow, Salesforce, HubSpot, Gong, Outlook, Email, Slack and Power BI. Microsoft Teams connects the assistant to Teams and collects no feedback: its card shows **Install steps**.
* Calls: Zendesk and Dixa calls, and your own audio files.
* Reviews and social: Trustpilot, Google Maps, Apple App Store, Google Play, G2, Booking.com, Opiniones Verificadas, Steam, Reddit, YouTube, TikTok, and Facebook groups and pages.
* Surveys from other tools: Qualtrics.
* Files and data: CSV files, Google Cloud Storage, Amazon S3, SFTP, BigQuery, Snowflake, Databricks and Amplitude (audiences only).
* Exports: Medallia and Sprinklr receive your analysed feedback. They collect no feedback.

## See an integration

Click the row, or **View results**. Most integrations have these tabs:

* **Results**: answers per question, when the source has questions.
* **Feedback**: every response. Open one to see its details and **Metadata**.
* **Metrics**: the metrics this source produces and the KPIs that use them.

An **App or website** has its own tabs: **Summary**, **Audiences**, **Goals**, **Feedback**, **Popups**, **Contacts** and **Explore**. Storage, SFTP and Amplitude integrations have a page of their own.

## Edit an integration

1. Click **Edit integration** on the row.
2. Change the fields and click **Save**.

In **⋯**, **Assign** links metrics to the integration.

## Pause or turn off

1. Open **⋯** on the row and click **Pause analysis**.
2. Confirm in **Pause analysis?**.

New feedback is still saved but not analysed. The row shows **Analysis paused**. Click **Resume analysis** to start again. If feedback arrived while paused, you can tick **Analyse them** to analyse it too. It counts towards your monthly analysis limit.

For Google Cloud Storage and Amazon S3, **Pause** stops importing files: they wait in the bucket and are imported when you resume. For Amplitude, it stops the audience import.

### Stop the import

Sources imported every day (for example review sites, app stores, help desks and CRMs) also have **Pause sync** in **⋯**. The daily import stops and the row shows **Sync paused**. Nothing is deleted. Click **Resume sync** to import again from the next daily run. **Pause analysis** and **Pause sync** work separately.

To remove a source, click **Delete** in **⋯**.

## Good to know

* Feedback saved while the analysis is paused is analysed only if you tick **Analyse them** when you resume.
* Pausing an app or website also stops its analytics from updating.
* **Run analytics** in **⋯** starts an analytics run for an app or website. It needs a role that can also create research.
* To export a source's feedback, see [Exports](/platform/guides/exports/).
