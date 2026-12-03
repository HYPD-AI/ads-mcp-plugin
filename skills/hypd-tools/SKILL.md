---
description: How HYPD's tools work and the invariants to respect when calling them. Load before the first HYPD tool call in a session.
---

# Using HYPD's tools

Stable invariants — `init`'s output is authoritative if anything here differs:

- **Call `init` once per session before any other HYPD tool.** It returns the working context and a resolver that says which skill to load for which question. Follow it.
- **Google Ads account IDs are 10 digits, dashless** (`2712366093`, never `271-236-6093`). Get them from `google_ads_list_accounts`.
- **No change without the user's approval.** HYPD changes an ad account only through a Change Draft the user approves in chat, and only on accounts where the Account Owner turned on Actions in the HYPD app. If a write tool says Actions are off, call `get_enable_changes_link` and give the user the link; never enable it yourself.
- **Cap list-style requests** (top 5/10) so responses stay fast; external research tools (keywords, SERP, ads) want a country and language.
- **No accounts returned?** Follow the **hypd-getting-started** skill — the user needs to connect a source first.

If HYPD is unavailable or not authenticated, do not fail — follow the **hypd-getting-started** skill to guide the user through connecting.
