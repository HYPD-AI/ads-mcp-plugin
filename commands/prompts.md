---
description: Browse HYPD's full prompt library — ready-to-run analyses by category and platform
argument-hint: "[category, platform or search term]"
---
Help the user find and run a HYPD prompt template.
1. Ensure `init` has been run once this session — call it first if not.
2. Call `hypd_show_prompt_library`, with `category`, `platforms` or `query` set from $ARGUMENTS when given.
3. If the client shows the library as a table, stop there and let the user pick from it. Otherwise present the keys and titles as a short grouped list and let the user pick.
4. Call `prompt_templates_get` with the chosen key and follow its [input] directives.

If HYPD is unavailable or not authenticated, do not fail — follow the **hypd-getting-started** skill to guide the user through connecting.
