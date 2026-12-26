---
title: Popups
description: Show a survey as a popup on your website or app, choose who sees it and when, and turn it on or off.
sidebar:
  order: 7
pagefind: false
head:
  - tag: meta
    attrs:
      name: robots
      content: noindex
---

A popup shows one of your surveys inside your website or app. Popups belong to an **App or website** integration: you set them up on its **Popups** tab.

Where: **Menu › Data sources › Integrations**, then your app or website, tab **Popups** ([app.deepdots.com/collections/integrations](https://app.deepdots.com/collections/integrations))

Who can do this: everyone whose role has **Integrations and surveys** can open the app's page. Changing popups needs **Edit** on **Popups** in the role.

Before your first popup, your developers add the popup SDK to the site or app: see [Popup Web SDK](/popup-web/) or [Popup Native SDK](/popup-native/). To add the app itself, see [Integrations](/platform/guides/integrations/).

## Add a popup

1. Open the app's **Popups** tab.
2. Click **Add new popup**.
3. In **Survey**, pick the survey to show.
4. Set the sections you need (below).
5. Click **Save** or **Save and exit**.

To start from an existing popup, use **Clone** on its card.

## Choose when and to whom

* **Trigger**: **Time on page**, **Scroll**, **On exit**, **Click** or **EVENT**. The value says when it fires; **Delay** waits that many more seconds. Use **Add trigger** for more than one.
* **Audience segmentation**: limit by **Language**, **Paths** and **Excluded paths**.
* **Audience**: show the popup only to people in one of these audiences. Empty means everyone. Manage audiences in **Menu › Settings › Audiences**.
* **Restriction**: **Add limit** to cap how many people see it or how many answers it collects.
* **Re-display rules**: avoid showing the popup again too soon.
* **Exclusions**: people who never see this popup, by user ID, email or `@domain`, by attribute, or because they saw or answered a popup recently.
* **Style**: title, position and font. **Custom actions buttons** changes the buttons.

## Turn a popup on or off

Each popup card shows **Live** or **Draft**.

* To stop it, click **Move to draft**. Nobody sees it until you activate it again.
* To start it, click **Activate** and confirm in **Activate this popup?**.

Both apply at once, without **Save**.

## Results and project rules

On the app's Popups tab, **Results** shows how the popups perform and **Exclusions** holds the project's own rules for every popup. The **Contacts** tab shows who saw the popups.

## Good to know

* A popup you add here is live as soon as you save it. A popup the assistant creates for you starts as **Draft**.
* With no limit, the popup can show every time its trigger fires.
* Anonymous visitors never match an audience.
* Exclusions by email, domain or attribute work only if the site sends them as contact attributes with the user ID.
* Changing page cancels a trigger's **Delay**.
* **Menu › Data sources › Surveys** may also show a **Popups** button, for popups not linked to an app. They work the same way.
