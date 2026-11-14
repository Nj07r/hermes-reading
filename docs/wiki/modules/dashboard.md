# Module: `dashboard/`

The [`dashboard/`](../../../dashboard) directory is the web side of Reading. It has the backend that the reader page calls, and the files that make the page a phone web app.

## Files

| File | Content |
|---|---|
| [`manifest.json`](../../../dashboard/manifest.json) | Dashboard plugin manifest. `api` is `plugin_api.py`. |
| [`plugin_api.py`](../../../dashboard/plugin_api.py) | FastAPI router, served at `/api/plugins/reading/`. |
| [`open.html`](../../../dashboard/open.html) | Public launcher at `/dashboard-plugins/reading/open.html`. Has no data. |
| [`app.json`](../../../dashboard/app.json) | Web app manifest. `start_url` is `open.html`. `display` is `standalone`. |
| `icon.svg`, `icon-180.png`, `icon-512.png` | App icons. |

## `plugin_api.py`

### Routes

| Route | Response |
|---|---|
| `GET /app` | `page.html`, read from disk on each request, with `Cache-Control: no-store`. |
| `GET\|POST /call/{name}?id=` | The return value of `reading_core.api_<name>(id, body)`. |

### `/call/{name}` steps

1. `refusal()` checks the request. A refused request gets status 403.
2. `importlib.reload(core)` loads the current `reading_core.py`.
3. The route looks up `api_<name>`. If `name` is not an identifier or the function does not exist, the status is 404.
4. For a POST with a body, the route parses JSON. Bad JSON gets status 400.
5. The function runs in a thread pool. An exception gets status 502 and `{"ok": false, "error": "..."}`.

### `refusal(name, method, headers)`

Returns the reason for a refusal, or `""`. The checks are in this order:

| Check | Reason |
|---|---|
| `name` is in `CHANGES` and the method is not POST | `<name> needs POST` |
| `Sec-Fetch-Site` is present and not `same-origin` | `cross-site request` |
| No `X-Reading: 1` and no `application/json` content type | `missing X-Reading header` |

`CHANGES` is `{"trash", "untrash", "scan", "senders_add", "senders_remove", "unsubscribe"}`.

Both header conditions make a browser send a CORS preflight. The router never answers a preflight, so a cross-site page cannot make the call.

## `open.html`

The launcher fetches `/api/plugins/reading/app`.

| Result | Action |
|---|---|
| OK | Goes to the reader page. Keeps the URL hash. |
| 401 | Goes to `/auth/login?provider=nous&next=<open.html>`. |
| Network error or other status | Reloads after 3 s. |

The launcher exists because the sign-in does not return to an `/api` address.

## Dependencies

- **Uses:** [`reading_core`](reading-core.md), FastAPI, Starlette.
- **Used by:** [the reader page](reader-page.md) on the web, and [`desktop/plugin.js`](desktop.md) through `ctx.rest`.
