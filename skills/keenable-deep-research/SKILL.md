---
name: keenable-deep-research
description: "Run comprehensive multi-source web research with Keenable and synthesize a cited answer. Use for literature reviews, market and competitor analyses, and detailed comparisons."
---

# Keenable Deep Research

Produce a thorough, well-cited answer to a broad question by iterating over
`search_web_pages` and `fetch_page_content`. Use this for tasks a single search
can't cover: literature reviews, market and competitor analyses, and detailed
comparisons.

## Workflow

1. **Decompose.** Break the question into 3-6 concrete sub-questions. State them
   before searching so the plan can be checked.
2. **Search per sub-question.** Run a focused `search_web_pages` call for each,
   with a `query` that describes the ideal page and an `objective` of 2-3
   sentences on what that page should state, which sources count and what is
   still unknown. Narrow with `site` (official sources), `exclude_domains`
   (noise) and `published_after` (`30d`, `1y` or a date) when recency matters.
   Split further when coverage is thin.
3. **Read the strongest sources.** Fetch the most relevant results with one
   `fetch_page_content` call (up to 20 URLs) and read them rather than trusting
   snippets for anything consequential. On long pages, pass a `prompt` naming
   what to extract. Use `max_age_hours: 0` for pages that must be current, such
   as pricing.
4. **Cross-check.** Confirm every claim that affects the conclusion against at
   least one independent source. Note disagreements explicitly.
5. **Synthesize.** Write the answer in your own words, grouped by sub-question or
   theme, with a table where a comparison calls for one. Cite every factual
   claim with its source URL. Keep sourced facts apart from your own analysis,
   and call out gaps and low-confidence areas.

## Guidance

- Track which sub-questions are answered and which still need work; keep going
  until the question is covered, not just until the first search returns.
- Prefer primary and authoritative sources; treat aggregators and undated pages
  with caution.
- For relative dates, work out the exact dates from today before searching.
  `query_time` only hides newer pages; it is not a recency filter.
- Calls are rate-limited. A rate-limit error says how many seconds to wait: wait
  that long and retry once. If the limit persists, report what was covered so
  far and stop. Never ask the user to paste an API key or any other credential
  into the conversation.
