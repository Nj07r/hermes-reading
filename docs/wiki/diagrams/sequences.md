# Sequence diagrams

Four flows, traced from the code. Each participant is a file or a service.

## Open an email in Hermes Desktop

The user selects an email in the list. The page gets the full message through the Desktop bridge.

```mermaid
---
title: Open an email in Desktop
---
sequenceDiagram
    participant Page as page.html
    participant Pane as desktop/plugin.js
    participant API as plugin_api.py
    participant Core as reading_core.py
    participant Gmail as Gmail API
    Page->>Pane: reading-call op=call ["message", id]
    Pane->>API: ctx.rest GET /call/message?id=
    API->>API: refusal(), reload(core)
    API->>Core: api_message(id, None)
    Core->>Gmail: GET /messages/id format=full
    Gmail-->>Core: payload
    Core->>Gmail: POST /messages/id/modify (remove UNREAD)
    Core-->>API: item + html, web, minutes, dup, unsubscribe
    API-->>Pane: JSON
    Pane-->>Page: reading-reply result
    Page->>Page: frameDoc(html), srcdoc on the slot frame
```

### Walkthrough

1. **Page call**: `fetchMsg()` and `api()` in [`page.html`](../../../page.html) send the call through `HOST.call()`.
2. **Bridge**: the `message` listener in [`desktop/plugin.js`](../../../desktop/plugin.js) runs `bridge.call()`.
3. **Route**: `call()` in [`dashboard/plugin_api.py`](../../../dashboard/plugin_api.py).
4. **Core**: `get_message()` in [`reading_core.py`](../../../reading_core.py). The `modify` call runs only when the `mark_read` setting is on and the message is unread.
5. **Render**: `renderFrame()` and `frameDoc()` in `page.html`.

In a browser, step 2 does not exist. The page calls `/api/plugins/reading/call/message` with `fetch`.

## Add senders

The user ticks senders in setup and presses **Move**. The CLI `hermes reading add` uses the same core function.

```mermaid
---
title: Add senders and sync
---
sequenceDiagram
    participant Page as page.html
    participant API as plugin_api.py
    participant Core as reading_core.py
    participant Files as senders.json, state.json
    participant Gmail as Gmail API
    Page->>API: POST /call/senders_add {"emails": [...]}
    API->>Core: api_senders_add()
    Core->>Files: save_senders()
    Core->>Gmail: GET /labels (create label if missing)
    Core->>Files: read state.json
    alt digest changed
        Core->>Gmail: DELETE /settings/filters/id (old filters)
        Core->>Gmail: POST /settings/filters (one per 20 senders)
        Core->>Files: write filters and digest
    end
    loop each chunk of 20 senders
        Core->>Gmail: GET /messages q=from:(...) in:inbox
        Core->>Gmail: POST /messages/batchModify (add label, remove INBOX)
    end
    Core-->>API: added + sync report
    API-->>Page: JSON
```

### Walkthrough

1. **Page**: the `#pickGo` handler in `renderPick()` in [`page.html`](../../../page.html).
2. **Core**: `add_senders()`, then `sync()` in [`reading_core.py`](../../../reading_core.py).
3. **CLI**: the `add` branch of `run()` in [`reading_cli.py`](../../../reading_cli.py) calls the same `add_senders()`.

## Attach a newsletter to a chat

The user presses **Ask Hermes** in Desktop, or types `@newsletter:` in a chat.

```mermaid
---
title: Ask Hermes about a newsletter
---
sequenceDiagram
    participant Page as page.html
    participant Pane as desktop/plugin.js
    participant Hermes as Hermes chat
    participant Ref as __init__.py NewsletterReference
    participant Core as reading_core.py
    participant Gmail as Gmail API
    Page->>Pane: reading-call op=ask [id]
    Pane->>Hermes: host.newChat(), composer.setDraft("@newsletter:id ")
    Hermes->>Ref: expand(id)
    Ref->>Core: message_text(id)
    Core->>Gmail: GET /messages/id format=full
    Gmail-->>Core: payload
    Core-->>Ref: Markdown, max 40,000 characters
    Ref-->>Hermes: text for the model
```

### Walkthrough

1. **Page**: `ask()` in [`page.html`](../../../page.html).
2. **Pane**: `bridge.ask` and `draftInNewChat()` in [`desktop/plugin.js`](../../../desktop/plugin.js).
3. **Reference**: `NewsletterReference.expand()` in [`__init__.py`](../../../__init__.py).
4. **Core**: `message_text()` in [`reading_core.py`](../../../reading_core.py). It does not mark the message as read.

## Unsubscribe

The user presses **unsubscribe** on an email and confirms the dialog.

```mermaid
---
title: Unsubscribe from a sender
---
sequenceDiagram
    participant Page as page.html
    participant Core as reading_core.py
    participant Gmail as Gmail API
    participant Site as Sender URL
    Page->>Core: POST /call/unsubscribe?id= {"trash": bool}
    Core->>Gmail: GET /messages/id (List-Unsubscribe headers)
    alt one-click POST works
        Core->>Site: POST List-Unsubscribe=One-Click
    else mailto target
        Core->>Gmail: POST /messages/send
    else https only
        Core->>Core: method=link, keep url
    end
    Core->>Core: remove sender, sync()
    opt trash
        Core->>Gmail: POST /messages/id/trash (each message from the sender)
    end
    Core-->>Page: method, email, url, trashed
```

### Walkthrough

1. **Page**: `unsub()` in [`page.html`](../../../page.html). For `method=link`, the page opens `url`.
2. **Core**: `unsubscribe()`, `_one_click()`, `public_https()`, `_PublicRedirects` and `_send_mailto()` in [`reading_core.py`](../../../reading_core.py).
3. The call goes through `plugin_api.py` like the other calls. The diagram leaves it out.

If one-click is offered but the POST fails, the core tries the `mailto` target, then the link.
