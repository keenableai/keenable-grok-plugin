---
name: keenable-live-monitors
description: Watch the web for a topic and tell the user as soon as news appears. Use when the user asks to watch, follow, track or be told about news, releases, launches, incidents or mentions.
---

1. Turn the user's words into a plain-words query, e.g. "new model and product releases by xAI".
2. Inspect the signed-in MCP tool list. For push delivery, check that `create_monitor` accepts `search` and `webhook.headers`. For digests, also check `schedule`. If push delivery is unavailable, offer to read deliveries on demand with the tools the connection exposes.
3. Verify that the routine can bind an HTTPS callback credential securely. If it cannot, offer on-demand reads. Reuse a routine created for this monitor when retrying setup, or create one with a webhook trigger. For each `monitor.delivered` event, read the results in `data.delivery`. Post the title and link in the user's selected destination. If the routine supports durable state, store the monitor and delivery IDs after successful posting and use them to recognize retries. Otherwise tell the user a retry can produce a duplicate.
4. Use the routine's HTTPS callback URL. If it requires a bearer credential, use the routine's secret binding to supply the Authorization header. If setup fails or the user switches to pull delivery, remove only the unused routine created during this attempt. If monitor creation timed out, first list monitors to check whether the request succeeded. Keep credentials out of chat, saved instructions and logs.
5. Call `create_monitor` with the following fields. The placeholder represents the credential supplied through the secret binding.

   ```json
   {"search":{"query":"New model releases by xAI"},"name":"xAI releases","webhook":{"url":"https://example.com/routine","headers":{"Authorization":"Bearer <routine-secret>"}}}
   ```

   For a daily digest at 09:00 in the user's timezone, add `"schedule":{"cron":"0 9 * * *","timezone":"Europe/Belgrade"}` with their IANA timezone. For a weekly interval, use `"schedule":{"interval":"1w"}`. Omit the schedule for live delivery. Set `min_importance` to `notable` or `major` when requested.
6. After successful creation, report the monitor ID and schedule. The first delivery can be empty. To check a callback, call `trigger_monitor` when available and confirm receipt in the routine before reporting success.

For catch-up on a topic, identify the requested monitor and call `get_deliveries` with its `monitor_id`. Use `peek: true` for an inspection that should preserve the reader's position. Within a delivery, follow its `next_cursor` with `monitor_id` and `cursor` to read the remaining results. While the delivery list reports `has_more`, continue with the last processed delivery ID as `after` and the same monitor ID. If discovery advertises only `get_monitor_results`, use its advertised monitor selector and pagination, and use `includeSeen` only for an explicit replay. Read across the account only if the user asks for all monitors.

To pause, use `update_monitor` with status `paused`. Confirm before deleting. Report the restore deadline returned by the tool.

Examples of what the user may ask, and the query to use:
- "Tell me when xAI ships something" → "new model and product releases by xAI"
- "Follow AI news" → "AI model releases, funding rounds and research breakthroughs"
- "Watch my competitors" → one monitor per competitor, "<competitor> product launches and pricing changes"
- "Alert me on security incidents" → "data breaches and security incidents at large companies"; importance `major` if they want only the biggest
- "Who writes about us?" → "mentions of <the user's company>"
- "Track funding in my market" → "funding rounds of AI search startups"
