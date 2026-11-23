# Module: `page.html`

[`page.html`](../../../page.html) is the reader. It is one HTML file with inline CSS and one inline script, about 1,400 lines. The same file runs in a browser through the dashboard and in Hermes Desktop through [`desktop/plugin.js`](desktop.md). The backend reads it from disk on each request, so a change needs no gateway restart.

## Host detection

`HOST` is `null` in a browser. It is a bridge object when the page has `<meta name="reading-host">` and runs in a parent window.

| Item | Browser (`HOST` is `null`) | Desktop (`HOST` is set) |
|---|---|---|
| API calls | `fetch(API + "/call/<name>?id=")` with `X-Reading: 1` | `HOST.call()`, a `reading-call` message to the parent |
| `API` base | Page path without `/app`, for example `/api/plugins/reading` | `""` |
| Links | `window.open(url, "_blank", "noopener")` | `HOST.open(url)` |
| Copy | `navigator.clipboard.writeText` | `HOST.copy(text)` |
| Preferences | `localStorage["reading.prefs"]` | `data-prefs` on the meta tag, saved with `HOST.savePrefs()` |
| URL hash | Message id in `location.hash` | Not changed |
| **Ask Hermes** button | Hidden | Shown |

`api(name, id, method, body)` wraps both cases. It throws when the reply has `ok: false`. In the browser it aborts after 120 s. A 401 sends the browser to `open.html` for the sign-in.

## State

`S` is the one state object of the page.

| Field | Content |
|---|---|
| `all` | All messages from `api("messages")`. |
| `view` | `all`, filtered by the selected sender. |
| `cur` | Index in `view` of the open message, or `-1`. |
| `cache` | Message id to the promise of `api("message", id)`. |
| `ready` | Message id to the loaded full message. |
| `undo` | The last deleted message and its positions, for **Undo**. |
| `deleted` | Number of deletes in this session. |
| `first`, `loaded` | Flags for the first load. |

## Startup

`boot()` calls `api("status")`.

| Status | Next step |
|---|---|
| Call fails | `load()`. The list shows the error. |
| `connected` is false | Setup at the **connect** step. |
| `senders` is 0 | Setup at the **pick** step. |
| Otherwise | `load()` |

At the **connect** step, the page shows the client steps or the sign-in command and polls `status` every 3 s. When Gmail is connected, it goes to the **pick** step. That step calls `scan`, ticks the suggested senders and sends the selection to `senders_add`.

## Reader carousel

The reader has three slots: previous, current and next. Each slot has a fully rendered email frame. A move to the next email rotates the slot order (`rotate()`), so the email under the finger stays loaded. `loadNeighbours()` fills the side slots and prefetches two more messages. The queue wraps from the last email to the first.

## Email frames

`frameDoc(html, mode)` prepares each email for its frame:

- It removes `script`, `noscript`, `iframe`, `frame`, `frameset`, `object`, `embed`, `applet`, `base`, `form` and `meta[http-equiv]` elements.
- It removes `on*`, `srcdoc` and `formaction` attributes, and `javascript:`, `vbscript:` and `data:text/html` URLs.
- It adds a CSP with a random nonce: `script-src 'nonce-...'; object-src 'none'; frame-src 'none'; form-action 'none'; base-uri 'none'`.
- It adds `FRAME_HELPER`, the only script with the nonce.
- It applies the color mode: `dark`, `light` or `original`. If the email has a `prefers-color-scheme: dark` media query, `dark` turns that query on, `light` turns it off and `original` follows the system color scheme. Else, `dark` inverts the email with a CSS filter, and `light` and `original` show the email as it is. The page puts a soft contrast filter on dark frames in `dark` mode only.

The frame has `sandbox="allow-scripts allow-popups allow-popups-to-escape-sandbox"` with no `allow-same-origin`, so it has an opaque origin.

`FRAME_HELPER` sends messages with `rf: 1` to the page:

| `t` | Data |
|---|---|
| `h` | Height of the email, for the frame size. |
| `key` | A key press. The page sends it to `onKey()`. |
| `ts`, `tm`, `te` | Touch start, move and end, for swipes. |
| `link` | A link click (Desktop only). |

The page sends `top` (scroll position) and `dark` (theme change) back to the frame.

## Keys

| Key | Action |
|---|---|
| `j`, `ArrowRight` | Next email |
| `k`, `ArrowLeft` | Previous email |
| `d`, `Delete`, `Backspace`, `#` | Delete (moves to the Gmail Trash) |
| `z`, `u` | Undo the last delete |
| `c` | Copy the web link, or the Gmail link |
| `a` | Ask Hermes (Desktop) |
| `s` | Senders panel |
| `o`, `Enter` | Open in Gmail |
| `t` | Next color mode (dark, light, original), saved per sender |
| `r` | Refresh |
| `space` | Scroll. `shift` + `space` scrolls up. |
| `Escape` | Back to the list |
| `?` | Key help |

## Touch

- Swipe left or right on the reader: previous or next email.
- Swipe a list row left past 32 % of its width: delete.
- Pull down on the list: refresh.
- Pull down at the top of an email (phone): back to the list.

## Calls used

`status`, `scan`, `messages`, `message`, `trash`, `untrash`, `senders`, `senders_add`, `senders_remove`, `unsubscribe`. See [the API reference](../api.md).
