---
title: Social media publishing
description: Prepare rules for publishing store products to Facebook and Instagram, and review the calendar and history in Saleswise.
---

# Social media publishing

This feature lets you prepare rules for publishing your store's products to Facebook Pages and Instagram professional accounts, and review planned times and history. Everything you see and save belongs to your own store.

> **Feature status:** Preparing rules, previews, and the calendar is available, but **actual publishing to Facebook and Instagram is not enabled yet**. Connecting Meta accounts is not available, and no preview or scheduled time on these pages creates a real post. This guide was checked in a local development smoke test on 2026-12-01 on the three pages in Arabic and English. Saving a draft and any real publishing were not verified.

## Before you start

- Sign in to your workspace with an account that has access to this feature. If the pages do not appear under **Marketing**, your account or workspace is not set up for it.
- Choose the store you are working on if your account has more than one.

## Where to find the pages

Under **Marketing** in the administration menu:

- **Social Media Publishing**: publishing rules and previews.
- **Meta Connections**: view the Facebook and Instagram accounts recorded for the store.
- **Publishing Calendar**: saved posts, history, and a **Demo** tab with sample data for trying the interface.

## Prepare publishing rules

![The Social Media Publishing page showing the draft note and the activation requirements list, each marked Needs attention](/images/tenant/marketing/social-publishing-requirements-en.jpg)

1. Open **Social Media Publishing**. A note says settings are saved as a draft and publishing is not active.
2. Review **Activation requirements**. This is a read-only list: an upcoming time in the preview and a valid time zone, target accounts, a product selection rule, a caption template, the Meta integration, and the publishing service. Some items stay "Needs attention" until the integration is available.
3. Under **Schedule**, set the store time zone, frequency, publishing times, start date, and optionally an end date. Enter times as `HH:mm`. **Daily** accepts exactly one time; **Multiple times daily** needs two or more separated by commas.
4. Under **Product selection**, choose the selection rule, the product cooldown, and stock options.
5. Under **Post content**, write the caption template, for example `{product_name}`, and choose what to include. Price, discount, and currency placeholders are not supported in templates yet.
6. Select **Save draft**. Publishing stays disabled.

After saving, **Upcoming times from saved draft** shows a 30-day preview that accounts for daylight saving time. It does not create or publish posts.

## Preview product eligibility

Choose a product under **Product eligibility preview** to see whether the saved rules allow it, with reasons when it does not. This check is advisory and does not guarantee publishing.

## Publishing calendar and history

![The Publishing Calendar with Saved posts, History, and Demo tabs, status, source, and platform filters, and a message asking to set the store time zone](/images/tenant/marketing/social-publishing-calendar-en.jpg)

- **Saved posts**: month, week, or day views in store time, with filters for status, source, platform, account, and category. If the store time zone is not set, a message asks you to set it.
- **History**: search and filter past posts and open their details.
- **Demo**: sample data that is not connected to your store and publishes nothing.

## Not available yet

![The Meta Connections page with the saved-state warning, a disabled connect button, and a message that no accounts are connected](/images/tenant/marketing/social-publishing-meta-en.jpg)

- Connecting Facebook and Instagram accounts (the connect button in **Meta Connections** is disabled).
- Real automatic or manual publishing, and a confirmed per-account result.

```mermaid
flowchart LR
  A[Save publishing rules as a draft] --> B[Preview times, eligibility, and caption]
  B --> C{Meta account and publishing service}
  C -- Not available yet --> D[No real publishing]
  C -- When available --> E[Publish and record each account result]
```

[Marketing and communication](/en/docs/tenant/marketing)
