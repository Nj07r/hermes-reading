# Module: `desktop/plugin.js`

[`desktop/plugin.js`](../../../desktop/plugin.js) is the Hermes Desktop part of Reading. It shows [`page.html`](reader-page.md) as a full page in the main area and gives the page a small bridge to the app.

## Registrations

`register(ctx)` keeps `ctx` in `pluginCtx` and registers two items:

| `id` | Area | Data |
|---|---|---|
| `page` | `ROUTES_AREA` | Route `/reading`. Renders `ReadingPage`. |
| `nav` | `SIDEBAR_NAV_AREA` | Sidebar row **Reading**, icon `book`, path `/reading`. |

## `ReadingPage`

1. The component gets the page HTML with `bridge.call('page')` once per app session and keeps it in `cachedDoc`.
2. `paneDoc()` removes `manifest`, `icon` and `apple-touch-icon` links and adds the app's background and accent colours as CSS variables.
3. `frameSrc()` adds `<meta name="reading-host" content="desktop" data-prefs="...">` and makes a `data:` URL.
4. The component renders the URL in the SDK's `SandboxedFrame` with its default sandbox (scripts, opaque origin).

If the fetch fails, the component shows the error and a **Retry** button. **Retry** increments `nonce`, which fetches the page again.

## Bridge

The page posts `{ type: 'reading-call', seq, op, args }`. The listener accepts a message only when its source is the frame's own window. It replies `{ type: 'reading-reply', seq, result }` or `{ type: 'reading-reply', seq, error }`.

| `op` | Arguments | Action |
|---|---|---|
| `call` | `name, id, method, body` | `ctx.rest('/call/<name>?id=<id>')`, timeout 120 s. Rejects a name that is not `[a-z_]+` or a method other than GET or POST. |
| `open` | `url` | `ctx.os.openExternal(url)` for `http` and `https` URLs only. |
| `copy` | `text` | `ctx.os.writeClipboard(text)` |
| `count` | `n` | Stores the number of waiting emails. |
| `ask` | `id` | New chat with `@newsletter:<id> ` in the composer. |
| `chat` | `text` | New chat with the text in the composer. |
| `savePrefs` | `prefs` | `ctx.storage.set('prefs', prefs)` |

`draftInNewChat()` calls `host.newChat()` and then tries `host.composer.setDraft('new', text)` up to 25 times, 120 ms apart. If all tries fail, it shows an error notification.

`loadPrefs()` reads `ctx.storage` first. If it is empty, it reads the old `reading.prefs` key of `localStorage`.

## Dependencies

- **Uses:** `@hermes/plugin-sdk` (`host`, `SandboxedFrame`, `ROUTES_AREA`, `SIDEBAR_NAV_AREA`), React, [`dashboard/plugin_api.py`](dashboard.md) through `ctx.rest`.
