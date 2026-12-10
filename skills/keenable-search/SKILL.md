---
name: keenable-search
description: "Searches the live web with Keenable and returns ranked, citable results. Use for current information, recent news, documentation, prices, people and companies, and anything after the training cutoff."
---

# Search the web

`search_web_pages` returns ranked results with title, URL, snippet and the
publish date when known. The snippets often answer the question on their own;
read a page with the keenable-fetch skill when they don't.

## Write the query

- Pass `query` and `objective` on every search.
- The query describes the ideal page, not keywords: "blog post comparing React
  and Vue performance", not "React vs Vue".
- The objective is 2-3 plain sentences: the facts a useful page would state, the
  task context the query leaves out, which sources count, and what is already
  known or still open. Don't paste the conversation into it: it is sent to
  Keenable with the query, so leave out personal or confidential details.
- Split a broad or multi-part question into several focused searches rather
  than one wide query.

## Narrow the results

| Need | Argument |
| --- | --- |
| Recent pages | `published_after`: a date or a relative offset such as `24h`, `7d`, `30d` |
| An upper date bound | `published_before` |
| One site, such as official docs | `site` |
| Drop sources | `exclude_domains` |
| Pages Keenable indexed in a window | `acquired_after` / `acquired_before` |
| More or fewer results | `max_results` (1-50) |
| Longer snippets | `snippet_max_length` (180-10,000) |

`query_time` is for point-in-time questions only ("what did the docs say on
1 March?"): it hides everything newer than the time given. Never use it to get
recent results; use `published_after`.

For relative dates such as "last week", work out the exact dates from today.

## Use the results

Cite each factual claim with its source URL. Prefer primary and authoritative
sources, cross-check consequential claims against an independent source, and
keep sourced facts apart from your own analysis.

## Limits

Calls are rate-limited per organization. A rate-limit error says how many
seconds to wait: wait that long and retry once. If it keeps failing, tell the
user plainly and stop. Never ask the user to paste an API key or any other
credential into the conversation.
