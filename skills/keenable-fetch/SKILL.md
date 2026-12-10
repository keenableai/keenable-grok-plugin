---
name: keenable-fetch
description: "Reads web pages with Keenable and returns their main content as clean markdown, up to 20 URLs per call. Use when the user gives a URL, when search snippets fall short, or when exact wording matters."
---

# Read web pages

`fetch_page_content` takes `urls` (1-20 http(s) URLs) and returns each page's
main content as markdown with its title and, when known, author and publish
date.

## When to fetch

- The user gives a URL.
- Search snippets don't settle the question, or you need exact wording, numbers
  or a quote.
- You are about to rely on a source for a consequential claim.

Batch every URL you need into one call instead of one call per page.

## Keep the answer the right size

- A call returns at most 20,000 characters in total unless you set `max_chars`.
- On a long page, pass a `prompt` that says what to pull out ("the pricing table
  for the Team plan", "every breaking change in 3.0") instead of raising
  `max_chars`. The prompt can be up to 2,000 characters.
- Set `max_age_hours` to `0` to read the page live from the source instead of
  Keenable's indexed copy, for pages that change often: prices, status pages,
  release notes. A larger value accepts a copy up to that many hours old.

## Failures

A URL that can't be read comes back with an error for that page; the other pages
in the call still return. Private, internal and non-http(s) addresses are
refused. Report a failed page to the user rather than guessing its content.

## Limits

Calls are rate-limited per organization. A rate-limit error says how many
seconds to wait: wait that long and retry once. If it keeps failing, tell the
user plainly and stop. Never ask the user to paste an API key or any other
credential into the conversation.
