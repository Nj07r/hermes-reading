# Data shapes

Reading has few classes. Most data moves as Python dicts and JSON objects. This diagram shows the dicts that the core returns, with their real keys, and the three classes in the code.

## Messages and senders

```mermaid
---
title: Reading data shapes
---
classDiagram
    class MessageItem {
        +str id
        +str threadId
        +str from
        +str email
        +str subject
        +str snippet
        +int ts
    }
    class FullMessage {
        +str html
        +str gmail
        +str web
        +int minutes
        +bool dup
        +dict unsubscribe
    }
    class Candidate {
        +str email
        +str name
        +int count
        +str last_subject
        +int last_ts
        +bool list_id
        +bool platform
        +bool suggest
    }
    class SyncReport {
        +int senders
        +str label
        +int filters_created
        +int filters_deleted
        +int moved
    }
    class State {
        +list~str~ filters
        +str digest
    }
    class Senders {
        +list~str~ addresses
    }
    MessageItem <|-- FullMessage : get_message adds
    Senders ..> SyncReport : sync()
    SyncReport ..> State : writes
    Candidate ..> Senders : add_senders()
```

| Shape | Made by | Source |
|---|---|---|
| `MessageItem` | `_meta()`, `list_messages()` | [`reading_core.py`](../../../reading_core.py) |
| `FullMessage` | `get_message()`. Has all `MessageItem` keys. `unsubscribe` has `available` and `one_click`. | `reading_core.py` |
| `Candidate` | `group_candidates()`, `scan()` | `reading_core.py` |
| `SyncReport` | `sync()`. With `dry_run`, `moved` becomes `would_move` and `filters` is added. | `reading_core.py` |
| `State` | `HERMES_HOME/reading/state.json` | `sync()` |
| `Senders` | `HERMES_HOME/reading/senders.json`, a JSON array of addresses | `save_senders()` |

## Classes

```mermaid
---
title: Reading classes
---
classDiagram
    class RuntimeError
    class GmailError {
        +str code
    }
    class ContextReferenceProvider {
        <<Hermes>>
    }
    class NewsletterReference {
        +prefix = "newsletter"
        +description
        +autocomplete(query, limit) list
        +expand(target) str
    }
    class HTTPRedirectHandler {
        <<urllib>>
    }
    class _PublicRedirects {
        +redirect_request(req, fp, code, msg, headers, newurl)
    }
    RuntimeError <|-- GmailError
    ContextReferenceProvider <|-- NewsletterReference
    HTTPRedirectHandler <|-- _PublicRedirects
```

`GmailError` and `_PublicRedirects` are in `reading_core.py`. `NewsletterReference` is in [`__init__.py`](../../../__init__.py), inside `_make_provider()`.
