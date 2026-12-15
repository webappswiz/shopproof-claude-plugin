# Shopproof EU shop rules for Claude

This plugin helps people who run an online shop understand the consumer rules that apply when they sell to customers in the EU. It connects Claude to the public, read-only Shopproof rules server at https://shopproof.app/mcp and adds three skills that tell Claude how to use it well.

Shopproof gives technical help, not legal advice. Every answer names the official source, so you can check it for your situation.

## Install

In Claude, open Settings, then Plugins, and add Shopproof EU shop rules from the directory. In Claude Code:

```
/plugin install shopproof --marketplace webappswiz/shopproof-claude-plugin
```

## What it does

- **eu-shop-check**: asks where you sell, where your business is based and what you sell, then lists the EU and national rules that apply, checks your public shop pages if you give an address, and turns the result into an ordered to-do list with dates and official sources.
- **withdrawal-button**: gives the exact wording for the EU withdrawal button and its confirmation button, in the reviewed national wording for Austria, Germany, France, Italy and the Netherlands, or the directive wording in any of the 24 official EU languages, and the steps to add it on Shopify, WooCommerce, Shopware or JTL-Shop.
- **eu-rule-deadlines**: lists rules for online shops that start applying soon, by country, with dates and sources.

Full detail covers EU-wide rules plus Austria, Germany, France, Italy and the Netherlands.

## Example prompts

- "I run a WooCommerce shop in Austria and sell to Germany and France. Which EU rules apply to me, and what do I have to show?"
- "What must the withdrawal button say in Italian, and from when does it apply?"
- "Check my shop example-shop.de for German customers and tell me what is missing."
- "Which new EU rules for online shops start in the next six months?"

## Step-by-step guides

The same rules, written up for people, with official sources (all guides: https://shopproof.app/guides/, in German: https://shopproof.app/guides/de/):

- EU withdrawal button: [Shopify](https://shopproof.app/guides/shopify-withdrawal-button/), [WooCommerce](https://shopproof.app/guides/woocommerce-withdrawal-button/), [Shopware](https://shopproof.app/guides/shopware-withdrawal-button/), [JTL-Shop](https://shopproof.app/guides/jtl-shop-withdrawal-button/)
- [Legal guarantee notice and durability label](https://shopproof.app/guides/guarantee-notice-durability-label/)
- [GPSR product safety details in WooCommerce](https://shopproof.app/guides/woocommerce-gpsr/)
- [European Accessibility Act for online shops](https://shopproof.app/guides/accessibility-act-online-shops/)
- [EU Battery Regulation for online shops](https://shopproof.app/guides/battery-regulation-online-shops/)
- [Packaging registration in Germany (LUCID)](https://shopproof.app/guides/packaging-registration-lucid/)
- [New EU product liability rules](https://shopproof.app/guides/product-liability-online-shops/)

## What it connects to and sends

The plugin runs no code on your machine. It declares one remote MCP server:

- `https://shopproof.app/mcp`, run by Apex Point Consulting GmbH (Austria) on Amazon Web Services in Frankfurt, EU.

Claude sends the server only what a tool needs: country codes, what the shop sells, search words, a rule ID, or a public shop address for the shop check. There is no sign-in and no cookie. The server does not store questions. To stop misuse it counts requests per caller with a code made from the IP address and a key that changes daily, deleted after two days, and keeps only monthly counts of how often each tool is used. The shop check reads only public pages of the address you give. Answers may end with links to the free Shopproof apps and plugins on shopproof.app.

Privacy notice: https://shopproof.app/privacy/#mcp

## Support

- Setup page and documentation: https://shopproof.app/mcp/
- Support: https://shopproof.app/support/ or hello@shopproof.app
- Terms: https://shopproof.app/terms/

## License

MIT. See LICENSE.
