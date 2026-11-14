# API reference

Reading has two programming surfaces: the page API of the dashboard backend, and the message bridge between the reader page and Hermes Desktop.

## Page API

Base path: `/api/plugins/reading/`. The dashboard sign-in applies. Source: [`dashboard/plugin_api.py`](../../dashboard/plugin_api.py) and the `api_*` functions in [`reading_core.py`](../../reading_core.py).

| Route | Response |
|---|---|
| `GET /app` | `page.html` as HTML. |
| `GET\|POST /call/<name>?id=<arg>` | JSON from `reading_core.api_<name>(arg, body)`. |

### Request rules

- A call must have the header `X-Reading: 1` or a `Content-Type` that starts with `application/json`.
- If `Sec-Fetch-Site` is present, it must be `same-origin`.
- `trash`, `untrash`, `scan`, `senders_add`, `senders_remove` and `unsubscribe` must use POST.
- A POST body, when present, must be JSON.

### Errors

| Status | Cause | Body |
|---|---|---|
| 400 | Body is not JSON | `{"ok": false, "error": "body is not JSON"}` |
| 403 | A request rule failed | `{"ok": false, "error": "<reason>"}` |
| 404 | No `api_<name>` function | `{"ok": false, "error": "no such call: <name>"}` |
| 502 | The function raised an exception | `{"ok": false, "error": "<message>"}` |

### Calls

| Call | Method | `id` | Body | Result fields |
|---|---|---|---|---|
| `page` | GET | | | `ok`, `html` |
| `status` | GET | | | `ok`, `client`, `connected`, `label`, `senders`, `account`, `sign_in`, `ready`, `error` (optional) |
| `messages` | GET | | | `ok`, `items` |
| `message` | GET | message id | | `ok`, item fields, `html`, `gmail`, `web`, `minutes`, `dup`, `unsubscribe` |
| `trash` | POST | message id | | `ok`, `id` |
| `untrash` | POST | message id | | `ok`, `id` |
| `scan` | POST | | `{"days": N}` (optional) | `ok`, `days`, `scanned`, `candidates` |
| `senders` | GET | | | `ok`, `label`, `senders` (`email`, `name`, `count`) |
| `senders_add` | POST | address (when no body) | `{"emails": [...]}` | `ok`, `added`, sync report |
| `senders_remove` | POST | address (when no body) | `{"emails": [...], "restore": bool}` | `ok`, `removed`, sync report, `restored` (with `restore`) |
| `unsubscribe` | POST | message id | `{"trash": bool}` | `ok`, `email`, `method`, `url`, `sync` (optional), `trashed` (with `trash`) |

The `message` call marks the message as read when the `mark_read` setting is on.

The fields of each object are in [the data shapes](diagrams/class-diagram.md). The sync report is described in [the core module](modules/reading-core.md#senders-and-filters).

## Desktop bridge

Source: [`desktop/plugin.js`](../../desktop/plugin.js) and the `HOST` object in [`page.html`](../../page.html).

The page sends `window.parent.postMessage({ type: "reading-call", seq, op, args }, "*")`. The pane replies to the same window with `{ type: "reading-reply", seq, result }` or `{ type: "reading-reply", seq, error }`. The pane accepts messages from its own frame only.

| `op` | `args` | Result |
|---|---|---|
| `call` | `[name, id, method, body]` | The page API result. `name` must match `[a-z_]+`. `method` must be GET or POST. |
| `open` | `[url]` | Opens an `http` or `https` URL in the system browser. Other URLs give `false`. |
| `copy` | `[text]` | Result of the clipboard write. |
| `count` | `[n]` | Stores the count of waiting emails. |
| `ask` | `[id]` | Opens a new chat with `@newsletter:<id> ` in the composer. |
| `chat` | `[text]` | Opens a new chat with the text in the composer. |
| `savePrefs` | `[prefs]` | `true`. Stores the theme choices in plugin storage. |

An unknown `op` gives the error `Reading: unknown op <op>`.

NOTE: [docs/reference.md](../reference.md#desktop-page-bridge) describes an older bridge, `window.__readingHost`. The current code uses the messages on this page.

## Context reference

`@newsletter:<message id>` expands to `message_text(id)`. See [the plugin entry module](modules/plugin-entry.md#newsletterreference).
