---
name: keenable-live-monitors
description: Watch the web for a topic and tell the user as soon as news appears. Use when the user asks to watch, follow, track or be told about news, releases, launches, incidents or mentions.
---

1. Turn the user's words into a plain-words query, e.g. "new model and product releases by xAI".
2. Inspect the signed-in MCP tool list and use only operations and arguments it advertises. For push delivery, check that `create_monitor` accepts `search` and `webhook.headers`. For live alerts, check that `schedule` accepts `"live"`. For a digest, check which interval or cron settings the server advertises. If push delivery is unavailable, offer to read deliveries on demand with the tools the connection exposes.
3. Verify that the routine can bind an HTTPS callback credential securely. If it cannot, offer on-demand reads. Reuse a routine created for this monitor when retrying setup, or create one with a webhook trigger. For each `monitor.delivered` event, read the results in `data.delivery`. Post the title and link in the user's selected destination. If the routine supports durable state, store the monitor and delivery IDs after successful posting and use them to recognize retries. Otherwise tell the user a retry can produce a duplicate.
4. Use the routine's HTTPS callback URL. If it requires a bearer credential, use the routine's secret binding to supply the Authorization header. Before creation, record a unique setup identifier in the monitor's metadata if supported and reuse the same idempotency key for retries when the tool accepts one. If creation times out, keep the routine and reconcile against that identifier using the advertised list tool. An empty list can precede a successful create. While the outcome is unknown, report setup as pending and avoid a second create without idempotency. Remove the routine only after confirming it is unused and setup has ended. Keep credentials out of chat, saved instructions and logs.
5. Call `create_monitor` with the following fields. The placeholder represents the credential supplied through the secret binding.

   ```json
   {"search":{"query":"New model releases by xAI"},"name":"xAI releases","schedule":"live","webhook":{"url":"https://example.com/routine","headers":{"Authorization":"Bearer <routine-secret>"}}}
   ```

   For a daily digest at 09:00 in the user's timezone, replace `"schedule":"live"` with `"schedule":{"cron":"0 9 * * *","timezone":"Europe/Belgrade"}` with their IANA timezone. For a weekly interval, use `"schedule":{"interval":"1w"}`. Omitting the schedule creates a ten-minute digest on v2. If the connected server does not advertise an explicit live option, tell the user which cadence it supports before creating a monitor. Set `min_importance` to `notable` or `major` when requested.
6. After successful creation, report the monitor ID and schedule. The first delivery can be empty. To check a callback, call `trigger_monitor` when available and confirm receipt in the routine before reporting success.

For catch-up on a topic, identify the requested monitor. Read across the account only if the user asks for all monitors. Follow the read tool advertised by the connection.

- With `get_deliveries`, scope the read to `monitor_id`. To consume unread deliveries, omit `after` and repeat while `has_more` is true, keeping the same monitor and reader. To inspect without consuming, use `peek: true` first, then page explicitly with the last delivery ID as `after`. An explicit `after` leaves the stored position unchanged. If a delivery returns a nonempty `next_cursor` and the tool accepts `cursor`, follow it to read the recorded results. When `truncated` is true, tell the user that the monitor capped this delivery. Paging cannot recover matches excluded by that cap.
- With `get_monitor_results`, follow its advertised selector and field names. To inspect unread results, peek once and report whether `hasMore` indicates more are waiting. To consume unread results, repeat the consuming read while `hasMore` is true. For an explicit per-monitor history replay, use `includeSeen` and follow `nextCursor` when available.

To pause, use `update_monitor` with status `paused` when advertised. Check the advertised deletion behavior before asking for confirmation. On a legacy connection, explain that deleting also permanently removes the results. Offer restoration only if the connection exposes soft deletion and `restore_monitor`, and report the deadline returned on deletion. If a requested operation is unavailable on this connection, tell the user.

Examples of what the user may ask, and the query to use:
- "Tell me when xAI ships something" → "new model and product releases by xAI"
- "Follow AI news" → "AI model releases, funding rounds and research breakthroughs"
- "Watch my competitors" → one monitor per competitor, "<competitor> product launches and pricing changes"
- "Alert me on security incidents" → "data breaches and security incidents at large companies"; importance `major` if they want only the biggest
- "Who writes about us?" → "mentions of <the user's company>"
- "Track funding in my market" → "funding rounds of AI search startups"
