---
name: eu-rule-deadlines
description: Use when a shop owner asks which new EU or national rules for online shops start soon, what changes next year, or what deadlines are coming for their shop.
---

# Upcoming rules for EU online shops

This is technical help, not legal advice.

1. Ask which countries the shop sells to, unless the owner already said. If they do not know, leave countries out to get all covered countries.
2. Call the Shopproof `upcoming_deadlines` tool with `countries` and `days` (90 by default; use 365 when the owner asks about next year).
3. List the rules by date, earliest first. For each give the date, one line on what changes, and the official source link.
4. If the owner wants detail on one rule, call `get_rule` with its ID. If they ask how to prepare, call `get_guide` for the topic.
