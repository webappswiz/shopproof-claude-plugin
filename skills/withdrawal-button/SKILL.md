---
name: withdrawal-button
description: Use when a shop owner asks about the EU withdrawal button (cancel or withdraw from contract button) required from 19 June 2026, what it must say in a language or country, or how to add it to their shop.
---

# Add the EU withdrawal button

The EU withdrawal button comes from Directive (EU) 2023/2673. Shops that sell to consumers online need a clearly labelled button to withdraw from a contract, followed by a confirmation button. This is technical help, not legal advice.

## Steps

1. Ask which country or language the shop's customers use, unless the owner already said.
2. Call the Shopproof `withdrawal_wording` tool with `country` (AT, DE, FR, IT or NL give the reviewed national wording with alternatives) or `language` (any of the 24 official EU languages gives the directive wording).
3. Give the owner the exact text for both buttons, as written in the tool answer, and the official source link.
4. If the owner wants to know where the button goes or how to add it, call `get_guide` with topic "withdrawal button" and their platform (shopify, woocommerce, shopware or jtl), and summarise the steps.
5. If the owner gave a shop address, offer to run `check_shop` to see whether the button is found.
6. End with the free install link for their platform from `install_links`.

Never invent or translate the button wording yourself. If the tool has no wording for a language, say so.
