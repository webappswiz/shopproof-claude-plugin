---
name: eu-shop-check
description: Use when a shop owner asks what they must do to sell online in the EU, which EU or national consumer rules apply to their shop, or asks to check their shop before selling to Austria, Germany, France, Italy or the Netherlands.
---

# Check an online shop for EU sales

Goal: give the shop owner a short, ordered to-do list for their own shop, with the official source for each item. This is technical help, not legal advice. Say so once, and never call a shop "compliant".

## Steps

1. Find out three things, asking only for what the owner has not already said:
   - which EU countries they sell to (two-letter codes, such as DE, AT),
   - where the business is established (a country code, or outside the EU),
   - what they sell (physical goods, digital content, services, subscriptions, batteries, electrical goods, textiles, drinks, hazardous chemicals),
   - and, if they have one, the shop's web address and platform (Shopify, WooCommerce, Shopware, JTL-Shop).
2. Call the Shopproof `what_applies` tool with `sell_to`, `established_in` and `sells`. If the answer has `questions_for_the_shop`, ask those yes or no questions before you go on.
3. If the owner gave a public shop address, call `check_shop` with the address and the main customer country. It takes up to 30 seconds and is limited to a few checks per hour, so run it once.
4. Write the result as a numbered list, most urgent first:
   - rules already in force that the check found missing,
   - rules in force that the check could not see (ask the owner to confirm),
   - rules starting soon, with the date.
   For each item give: what to change, where in the shop, the date it applies from, and the official source link from the tool answer.
5. If the owner named a platform, call `get_guide` for the top items with that platform, and end with the free install link from `install_links` or the `fix_with` field.

## Rules for the answer

- Use only facts from the Shopproof tools. If a tool has no answer, say that it is not covered and point to the official source.
- Keep the owner's language. The guides exist in English, German, French, Italian and Dutch.
- Full detail exists for the EU and Austria, Germany, France, Italy and the Netherlands. For other countries say that only EU-wide rules are covered.
