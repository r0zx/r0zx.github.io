---
title: "Cheesy Does It (Easy): A Negative-Tip Logic Bug"
date: 2026-02-03 05:35:29 +0000
permalink: /posts/cheesy-does-it-easy-walkthrough/
categories: [CTF, Web Security]
tags: [bugforge, business-logic, burp-suite, input-validation]
description: "A BugForge.io CTF walkthrough of a business-logic flaw caused by accepting a negative tip percentage."
image:
  path: /assets/img/posts/ctf-cheesy-cover.png
  alt: Pizza order receipt and balance scale illustrating a negative-tip logic bug
---

This walkthrough covers the **Cheesy Does It (Easy)** challenge. The issue is a server-side validation bug: the order flow accepts a negative tip percentage, allowing the submitted total to be reduced to zero.

## Find the behavior

After registering, I tested the order flow and inspected the request in Burp Suite. The request exposed a tip value that the client could change before sending the order.

The original notes show the value changing from `100` to `-100`. The application accepted the modified value, and the challenge returned its flag in the response.

## Why it works

The likely calculation is:

```text
calculated_total = items_total × (1 + tip_percentage / 100)
```

When `tip_percentage` is `-100`, the multiplier becomes zero. The total therefore becomes zero regardless of the item total.

## Takeaway

Treat values from browser requests as untrusted, even when the interface normally limits them. Validate the allowed range on the server and calculate totals from validated values. A minimum of zero would block this particular negative-tip case; a stricter design would accept only the intended range for the challenge’s tip field.
