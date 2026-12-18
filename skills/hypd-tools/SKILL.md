---
name: hypd-tools
description: How HYPD's tools work and the invariants to respect when calling them. Load before the first HYPD tool call in a session.
---

# Using HYPD's tools

Stable invariants:

- **Start with `hypd_list_connected_accounts`.** It lists the connected accounts with the id each platform's tools take.
- **Google Ads account IDs are 10 digits, dashless** (`2712366093`, never `271-236-6093`). Get them from `google_ads_list_accounts`.
- **Cap list-style requests** (top 5/10) so responses stay fast; external research tools (keywords, SERP, ads) want a country and language.
- **No accounts returned?** Follow the **hypd-getting-started** skill — the user needs to connect a source first.

If HYPD is unavailable or not authenticated, do not fail — follow the **hypd-getting-started** skill to guide the user through connecting.
