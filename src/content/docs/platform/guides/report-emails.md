---
title: Report emails
description: Email a report as a PDF each time it is ready, change who receives it, or stop the email.
sidebar:
  order: 3
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

A report is emailed by an action: an automation that sends the report as a PDF each time it is ready. You see and manage these actions from the report itself or from the Actions page.

Where: **Menu › Reports** ([app.deepdots.com/insights/reporting](https://app.deepdots.com/insights/reporting)) and **Menu › Settings › Actions** ([app.deepdots.com/actions](https://app.deepdots.com/actions))

Who can do this: everyone who can open reports sees which actions send a report. Creating or changing those actions needs access to Actions in your role.

## See who receives a report

1. Open the report from **Menu › Reports**.
2. Click the actions button at the top (**Actions**, or for example **2 actions**).
3. The panel **Actions of this report** lists, under **Sends this report**, each action with its recipients, whether it is **On** or **Off**, and its last run.

In the Reports list, a report that is emailed shows a tag such as **1 by email**.

## Email a report

1. Open the report and click its actions button.
2. Click **Send this report**. A new action opens from the **Report ready** template, with the report already picked.
3. In **Who gets it**, type the email addresses, separated by commas.
4. Change the **Email subject** if you want. You can add dates such as `{{ monthName }}`, `{{ week }}` or `{{ previousMonthName }}`.
5. Click **Create**.

From now on the report is sent as a PDF each time it is ready. To get it every week or month, give the report a schedule: see [Reports and schedules](/platform/guides/reports-and-schedules/).

## Add or remove recipients

1. Open the report's actions panel and click the action, or find it in **Menu › Settings › Actions**.
2. Open the **Send email** step and change **Recipients**.
3. Click **Save**.

## Stop the email

1. Open the action.
2. Click **Turn off**, then **Deactivate**. The action stops running and you can turn it on again at any time.

You can also open the action's menu in **Menu › Settings › Actions** and choose **Deprecate action**. Choose **Delete** only if you never want it back.

## Good to know

* The email goes out when the report is generated. A report that runs **Once, now** is only emailed that one time.
* A report with **No data** in its period is not generated, so no email is sent.
* An action can also send every report of a type, or every report. The panel shows this under each action, for example **Every report of this type**.
* **Send a test** is not offered for report emails.
* A question repeated on a schedule in Research has its own email: the person who asked gets each run, plus anyone in **Cc**. See [Research](/platform/guides/requests/).
* Regenerating a report emails it to its recipients again only if you tick **Email it again to its recipients**. The box is off by default. Scheduled runs always email.
