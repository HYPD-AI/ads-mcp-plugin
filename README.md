# HYPD AI - Paid Ads & Analytics

Analyze your paid marketing in plain language with Claude. HYPD connects your **Google Ads**, **Meta (Facebook) Ads**, **Google Analytics (GA4)** and **Merchant Center** accounts, then answers questions about them from your real account data.

Works in Claude Code, the Claude desktop app and Claude Cowork.

## What it does

- **Google Ads**: campaign performance, spend, ROAS and CPA, account overviews, custom queries across any date range.
- **Meta (Facebook) Ads**: campaign, ad set and ad performance, creative details, audience insights, catalogs, lead forms.
- **Meta Ad Library**: competitors' live and past ads across Facebook and Instagram.
- **Google Analytics (GA4)**: ecommerce and campaign performance, landing pages, funnels, conversion paths, attribution comparison.
- **Merchant Center**: feed diagnostics, disapproved products, product performance, price competitiveness, competitive visibility.
- **Research**: keyword ideas and search volume, competitor ads from Google's Ads Transparency Center, live results pages and Shopping data.
- **Landing pages**: quality audits, performance scores, resource breakdowns, screenshots.
- **Prompt templates and marketing skills**, so answers follow a method and not only the numbers.

## Use it

Add it from **Plugins** in Claude. In Claude Code, add this repository as a plugin marketplace and pick **HYPD AI - Paid Ads & Analytics**.

1. Create a HYPD account in the HYPD app and connect at least one source on its Sources page.
2. Connect the **HYPD AI Ads** connector from the plugin's **Connectors** tab, or approve the **hypd** server in Claude Code, and sign in with your HYPD account.
3. Ask, for example:
   - "Audit my account and tell me where budget is being wasted."
   - "How are my Meta ads performing, and which creatives are fatiguing?"
   - "Compare attribution between Google Analytics and Google Ads."
   - "Show the ads a competitor is running on Facebook and Instagram."

The plugin's listing links the step-by-step guide.

## Changes

Every account starts read-only. Its owner can turn changes on per account in the HYPD app, on the platforms where HYPD supports them. A change then goes through a draft: Claude drafts it, you approve it in chat, and only then does HYPD apply it.

## Data

The plugin has no hooks, scripts or commands. Its skills are instructions only. Your data is read and written through HYPD's MCP server, using the access you grant when you connect. The plugin's listing links HYPD's privacy policy.

HYPD AI is an independent product and is not affiliated with or endorsed by Google or Meta. Google Ads, Google Analytics and Merchant Center are trademarks of Google LLC. Meta, Facebook and Instagram are trademarks of Meta Platforms, Inc.

## License

MIT. See the LICENSE file.
