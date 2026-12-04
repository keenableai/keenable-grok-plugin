---
name: keenable-live-monitors
description: Watch the web for a topic and tell the user as soon as news appears. Use when the user asks to watch, follow, track or be told about news, releases, launches, incidents or mentions.
---

1. Turn the user's words into a plain-words query, e.g. "new model and product releases by xAI".
2. Create a routine with a webhook trigger. Its instruction: "Each request is a Keenable delivery. Post each match as one line: title and link. If this delivery id was already posted, skip it."
3. Read the routine's webhook URL and key. If you cannot read the key, ask the user to copy it from the routine's Webhook section into a secret.
4. Call `create_monitor` with `query`, `name` and `webhook: {url: <routine URL>, authorization: "Bearer <key>"}`. Keep the other fields at their defaults; set `importance` to `notable` or `major` only if the user wants big news only.
   - Without a schedule the monitor is live: it sends each new match within minutes, and the routine runs every time.
   - If the user wants a digest instead, set `schedule: {daily_at: "09:00", timezone: <the user's>}` for a daily one, `{every: "1w"}` for a weekly one, or a cron; then one delivery comes at each scheduled time.
5. Tell the user the monitor is live, whether news comes as it appears or as a digest, and that it will appear in this chat. The monitor runs at once on creation: matching pages of the last days come as the first delivery, usually within a minute or two.
6. If nothing came and the user wants to check the setup, call `trigger_monitor`: it makes a delivery even with no matches, so the routine runs and shows that the webhook works.

To catch up or answer "what's new?": call `get_deliveries` without `monitor_id`. Deliveries of all monitors come in order, each with its `monitor_id`; group them by monitor when you report.

To stop: `update_monitor` with `status` `paused`, or `delete_monitor` after the user confirms.

Examples of what the user may ask, and the query to use:
- "Tell me when xAI ships something" → "new model and product releases by xAI"
- "Follow AI news" → "AI model releases, funding rounds and research breakthroughs"
- "Watch my competitors" → one monitor per competitor, "<competitor> product launches and pricing changes"
- "Alert me on security incidents" → "data breaches and security incidents at large companies"; importance `major` if they want only the biggest
- "Who writes about us?" → "mentions of <the user's company>"
- "Track funding in my market" → "funding rounds of AI search startups"
