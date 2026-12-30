# Caching and error handling

## Cache by kind of rate

- **Mid-market:** refreshed about every 60 seconds, so a shorter cache buys nothing. For price display, 10 to 60 minutes is usually enough.
- **Official:** a released table does not change during the day. Cache it until the next release is due.
- **Dated tables:** store them for good.

## Handle these statuses

| Status | Meaning | What to do |
|---|---|---|
| 400 | Missing or invalid parameter | Fix the request, don't retry |
| 401 | No key or a wrong key | Check the `Authorization` header |
| 403 | The plan does not include this call | History and dated tables need a [paid plan](https://allratestoday.com/pricing/) |
| 429 | Rate limit or quota reached | Back off, serve the cached rate |
| 5xx | Temporary problem | Retry with increasing delays, serve the cached rate |

## Fail safely

Keep the last good rate and its time. If a refresh fails, keep using that rate and show its age. Set a limit, for example 24 hours for price display, after which you stop converting instead of using an old number. Never fall back to `1.0`.
