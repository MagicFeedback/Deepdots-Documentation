---
title: Surveys and URL parameters
description: Create, edit and share a survey, and pass values such as a customer number in the survey link.
sidebar:
  order: 6
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

Surveys collect answers with your own questions. You build them in the editor, share a link or show them in a popup, and every answer lands in your feedback.

Where: **Menu › Data sources › Surveys** ([app.deepdots.com/collections/surveys](https://app.deepdots.com/collections/surveys))

Who can do this: everyone whose role has **Integrations and surveys** sees the list. Creating needs **Create**, editing needs **Edit** in that row of the role (**Menu › Settings › Users**).

## Create a survey

1. Click **New survey**.
2. Type the **Survey name** and click **Create**. The editor opens.
3. On **Questions**, add questions. The picker groups the types: **Text & Image** (**Short Text**, **Long Text**), **Choice** (**Single-choice**, **Multiple choice**, **Drop Down**, **Yes / No**, **Image**), **Ratings** (**Rating Emoji**, **Rating Number**, **Rating Stars**, **Slider**), **Other** (**Number**, **Date**, **Email**, **Consent**, **Name & Email**, **Info page**) and **Rankings** (**Priority list**, **MaxDiff**, **Point system**, **Matrix**).
4. Use **Workflow** for conditional logic between pages.
5. Click **Save**. **More save options** has **Save and exit** and **Save and test**.

**Help me create a survey with AI** writes questions from a short description.

## Settings and themes

The **Settings** tab has **Survey details** (name, description, **Survey languages**), **Survey styling**, **Progress**, **Responses**, **Survey links & redirects** and **Browser tab styling**.

To reuse a look, pick a saved theme in **Survey styling** (**Theme:**). Manage themes with **Themes** on the Surveys page.

## Share the survey

In the list, open **⋯** on the survey row:

* **Copy link** copies the survey link.
* **Share** shows the link and lets you prefill answers (see below).
* **Setup** shows the code to embed the survey. For developers, see the [Surveys SDK](/surveys/).

**Preview** opens the survey in demo mode: answers there are not saved. To show the survey on your site or app, use a [popup](/platform/guides/popups/).

The link accepts answers as soon as you save the survey.

## URL parameters and hidden metadata

Add your own values to the end of the survey link, for example `?customer=12345&store=north`. The respondent does not see them.

* Every parameter is saved with the answer as metadata, named `query-` plus the parameter name, for example `query-customer` with the value `12345`.
* To see it, open the survey, go to **Feedback**, open a response and click its **Metadata** tab.
* A parameter with the same name as a question's reference prefills that question. In **Share**, pick the question under **Questions**, choose a **Value** and click **Add**: the link updates.
* `?lang=` with a language code opens the survey in that language.

To accept one answer per customer, turn on **One response per link** in **Settings › Responses** and enter the parameter in **URL parameter**, for example `orderId`. Each value of that parameter can answer once.

## Edit, pause or delete

From the row: **Edit survey**, **View results**, and in **⋯**: **Duplicate**, **Pause analysis**, **Delete**.

## Good to know

* Answers sent while the analysis is paused are saved but not analysed. When you resume, tick **Analyse them** to analyse them too. It counts towards your monthly analysis limit.
* **One response per link** counts only answers finished after you turn it on. The parameter name is not case-sensitive.
* Parameter values can be added as columns in exports from the panel: pick them in **Metadata to add as columns** (Rows or Columns only).
* The copied link already contains `?project=...`. Add your own parameters with `&`.
