# About the Reading architecture

Reading is a Hermes plugin with two halves. The agent half runs inside Hermes and gives it a CLI command, a context reference and a skill. The reader half is one HTML page. Hermes Desktop shows it as a page in the main area, and the Hermes dashboard serves it to any browser.

Both halves use one Python module, [`reading_core.py`](../../reading_core.py). This module keeps the sender list, writes the Gmail filters, scans the inbox, reads messages and unsubscribes. No other file talks to Gmail.

## The system

```mermaid
---
title: Reading system
---
flowchart TD
    User([User]):::cool --> Page["page.html<br>reader page"]
    User --> CLI["hermes reading<br>reading_cli.py"]
    Page -->|"web: fetch /call/name"| API["dashboard/plugin_api.py"]
    Page -.->|"Desktop: postMessage"| Pane["desktop/plugin.js"]
    Pane -->|"ctx.rest /call/name"| API
    API --> Core["reading_core.py"]:::hot
    CLI --> Core
    Ref["@newsletter: reference<br>__init__.py"] --> Core
    Core --> Req["credentialed_provider_request<br>Hermes sign-in"]:::hot
    Req --> Gmail{{"Gmail API"}}:::hot
    Core --> Files[("HERMES_HOME/reading<br>senders.json, state.json")]
    Core -.->|"one-click POST"| Sender{{"Sender unsubscribe URL"}}
```

## Where state lives

Reading keeps little state of its own. Gmail holds the mail, the label and the filters. Hermes holds the Google token in its own `auth.json`. Reading keeps two small files in `HERMES_HOME/reading/`:

- `senders.json` is the list of routed senders.
- `state.json` has the ids of the Gmail filters that Reading created and a hash of the last synced sender list.

The core also keeps caches in memory: message metadata, the label id and the account email. They live on a separate module object, `_reading_cache`, so that `importlib.reload()` does not clear them. See [the core module](modules/reading-core.md).

## Why Gmail filters move the mail

A sync job moves mail only when it runs. If the computer sleeps, new issues stay in the inbox. Native Gmail filters run on Google's servers, so new issues skip the inbox even when Hermes is off. The cost is the size of a filter query. Reading puts 20 senders in each filter (`FILTER_CHUNK`) and replaces all of its own filters when the sender list changes. A hash of the sender list and label id in `state.json` makes `sync()` skip the filter rewrite when nothing changed.

Filters act only on new mail. For this reason, `sync()` also moves the inbox mail of each routed sender into the label. It does not touch archived mail, because years of old issues would fill the reader.

## Why Hermes holds the token

Reading declares its Google client in the `oauth:` block of [`plugin.yaml`](../../plugin.yaml). Hermes runs the sign-in (`hermes auth add reading:google`), stores the grant and refreshes it. Every Gmail call in the core goes through `credentialed_provider_request("google", ...)`, which adds the token and sends it only to `gmail.googleapis.com`. Reading code never sees the token. One result is that `hermes auth logout reading:google` signs the user out in one place.

The user brings their own Google OAuth client. The setup is longer, but no shared client can read the mail of many users.

## Why one page for every screen

Desktop and the browser show the same `page.html`. One page means one set of keys, one dark mode and one set of fixes for difficult emails. The page detects its host with a `<meta name="reading-host">` tag that the Desktop pane adds.

- In a browser, the page calls `/api/plugins/reading/call/<name>` with `fetch`.
- In Desktop, the page runs in the SDK's `SandboxedFrame` with an opaque origin. It cannot call the API itself. It sends `reading-call` messages to `desktop/plugin.js`, which calls the plugin REST door and replies.

## Why the backend has only two routes

[`dashboard/plugin_api.py`](../../dashboard/plugin_api.py) has `GET /app` and `GET|POST /call/<name>`. The second route reloads `reading_core` and calls `api_<name>(id, body)`. A new page call is a new `api_` function in the core, with no new route and no gateway restart. The trade-off is a weak contract: the route does not know the arguments of a call. The `CHANGES` set in `plugin_api.py` lists the calls that must use POST.

## How the design limits risk

Email HTML and sender URLs come from strangers. Reading has these limits:

- The page removes scripts, event attributes, forms and nested frames from each email. The email renders in a frame with an opaque origin and a CSP that runs only the page's helper script.
- The backend refuses a call without `X-Reading: 1` or a JSON content type, and refuses a browser request that is not `Sec-Fetch-Site: same-origin`.
- A one-click unsubscribe POST goes only to an `https` host that resolves to public addresses. The check runs again on every redirect.
- `hermes reading setup` starts child `hermes` commands without `HERMES_YOLO*` or `HERMES_ACP_AUTO_APPROVE*` variables.

## Related pages

- [About Reading](../about-reading.md): the product view of the same design.
- [Sequence diagrams](diagrams/sequences.md): four flows, step by step.
- [Module map](README.md#module-map).
