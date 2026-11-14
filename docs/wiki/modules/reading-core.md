# Module: `reading_core.py`

[`reading_core.py`](../../../reading_core.py) has all Gmail logic of Reading. The CLI, the page API and the `@newsletter:` reference call it. It uses the Python standard library and Hermes helpers only.

## Constants

| Name | Value | Meaning |
|---|---|---|
| `PLUGIN_ID` | `"reading"` | Plugin id. Also the name of the data directory and the config key. |
| `API` | `https://gmail.googleapis.com/gmail/v1/users/me` | Base URL of every Gmail call. |
| `CLIENT_ID_ENV` | `READING_GOOGLE_CLIENT_ID` | Env variable of the Google client id. |
| `CLIENT_SECRET_ENV` | `READING_GOOGLE_CLIENT_SECRET` | Env variable of the Google client secret. |
| `SIGN_IN` | `hermes auth add reading:google` | The sign-in command shown to the user. |
| `FILTER_CHUNK` | `20` | Senders in one Gmail filter. |
| `SCAN_MAX` | `500` | Maximum inbox messages that `scan()` reads. |
| `TEXT_MAX` | `40_000` | Maximum characters of newsletter text that `message_text()` returns. |
| `PLATFORMS` | tuple of 20 domain fragments | Newsletter platforms. A sender on one of them is suggested by the scan. |
| `NOT_CONNECTED` | string | Error text when Gmail is not connected. |

## Errors

`GmailError(message, code="")` is a `RuntimeError`. `code` is `"not_signed_in"` when Hermes has no grant or Gmail returns 401. For an `AuthError` from Hermes, `code` is the code of that error, or `"auth"`.

## Settings and files

| Function | Returns |
|---|---|
| `schema_defaults()` | The `default` of each key in `config_schema` of `plugin.yaml`. |
| `settings()` | The defaults, overlaid with `plugins.entries.reading.settings` from the Hermes config. Empty values do not overwrite. |
| `setting(name, fallback=None)` | One setting, or `fallback` when it is empty. |
| `label_name()` | The `label_name` setting, default `Reading`. |
| `data_dir()` | `HERMES_HOME/reading`. Creates the directory. Outside Hermes, it uses `$HERMES_HOME` or `~/.hermes`. |
| `senders_path()`, `state_path()` | `senders.json` and `state.json` in `data_dir()`. |

## Gmail access

| Function | Description |
|---|---|
| `client_configured()` | `True` when `READING_GOOGLE_CLIENT_ID` has a value for this profile. Reads it with `agent.secret_scope.get_secret`. |
| `_call(method, path, params=None, body=None)` | Sends one Gmail request through `credentialed_provider_request("google", ...)` with a 30 s timeout. Raises `GmailError` on a missing sign-in, an auth error, status 401 or any status of 300 or more. Returns the JSON body, or `{}`. |
| `label_id(create=False)` | Id of the label `label_name()`. With `create=True`, creates a missing label. Caches the id. |
| `account_email()` | Email address of the Gmail account. Cached. |
| `gmail_link(msg_id)` | Gmail web URL of a message for this account. |

## Parsing (pure functions)

These functions make no network calls. The tests in [`tests/test_core.py`](../../../tests/test_core.py) cover most of them.

| Function | Description |
|---|---|
| `split_from(value)` | Splits a `From` header into `(name, lower-case address)`. |
| `tidy(text)` | Removes invisible preheader characters and folds white space. |
| `parse_unsubscribe(header, post="")` | Parses `List-Unsubscribe` (RFC 2369) and `List-Unsubscribe-Post` (RFC 8058). Returns `https`, `mailto`, `one_click`, `available`. |
| `web_url(body_html)` | The "view in browser" link of an email, or a Substack post URL, or `None`. |
| `clean_url(url)` | Unwraps click-tracker URLs of the form `/CL0/https:%2F%2F...`. Removes the query of `open.substack.com` URLs. |
| `plain(body_html)` | Text of the HTML without tags, styles or scripts. |
| `html_to_text(body_html)` | Text for Hermes: paragraphs kept, list items as `- `, links as `[text](url)`. |
| `opens_with(body_html, subject)` | `True` when the first 500 characters of the text contain a subject longer than 12 characters. |
| `minutes(body_html)` | Reading time at 230 words per minute, minimum 1. |
| `normalize(addresses)` | Lower-case, valid, sorted, unique addresses. Accepts `Name <addr>` forms. |
| `chunks(seq, n)`, `from_query(chunk)` | Splits a list into groups of `n`. Makes the Gmail query `from:(a OR b ...)`. |
| `group_candidates(metas, skip)` | Groups scanned headers by sender. See [Scan](#scan). |

## Messages

| Function | Description |
|---|---|
| `list_messages(limit=None)` | Metadata of the newest messages in the label, newest first. Default limit is the `list_limit` setting. Fetches with 8 threads. Returns `[]` when the label does not exist. |
| `get_message(msg_id, mark_read=True)` | Metadata plus `html`, `gmail`, `web`, `minutes`, `dup`, `unsubscribe`. Removes `UNREAD` when the `mark_read` setting is on. |
| `message_text(msg_id)` | The message as Markdown with a header block (subject, from, date, web version, Gmail link). Cut at `TEXT_MAX`. Does not mark the message as read. |
| `trash(msg_id)`, `untrash(msg_id)` | Moves the message to the Gmail Trash, or back. |
| `sender_counts()` | Messages per sender address in the label. |

`_full(msg_id)` gets the `full` format. If the message has no HTML part, the plain text goes into a `<pre>` block with links. Inline `cid:` images become `data:` URLs.

## Senders and filters

| Function | Description |
|---|---|
| `load_senders()` | The sorted list in `senders.json`, or `[]`. |
| `save_senders(senders)` | Writes the normalized list. Returns it. |
| `sync(dry_run=False)` | Makes Gmail match `senders.json`. See below. |
| `add_senders(addresses)` | Adds senders, then runs `sync()`. Raises `GmailError` when no address is valid. Returns `added` plus the sync report. |
| `remove_senders(addresses, restore=False)` | Removes senders, then runs `sync()`. With `restore`, moves their mail in the label back to the inbox and returns `restored`. |
| `all_ids(q)` | Ids of up to 100,000 messages for a Gmail query. |

`sync()` does these steps:

1. It computes a SHA-256 digest of the sender list and the label id.
2. If the digest is not the one in `state.json`, it deletes the filters listed there. A 404 is not an error. Then it creates one filter per 20 senders. Each filter adds the label and removes `INBOX`, `SPAM` and `IMPORTANT`.
3. For each chunk of senders, it moves the mail that matches `in:inbox` into the label, in batches of 1,000.

The report has `senders`, `label`, `filters_created`, `filters_deleted` and `moved`. With `dry_run`, it has `would_move` and a `filters` text, and it changes nothing.

## Scan

`scan(days=None, limit=SCAN_MAX)` reads the headers of inbox messages from the last `days` days (default: the `scan_days` setting) with 10 threads. `group_candidates()` keeps only messages with `List-Unsubscribe` or `List-Id`. It skips routed senders and the account address. Each candidate has `email`, `name`, `count`, `last_subject`, `last_ts`, `list_id`, `platform` and `suggest`. `suggest` is `True` when the sender is on a platform in `PLATFORMS`, or has `List-Id` and 2 or more messages.

## Unsubscribe

`unsubscribe(msg_id, trash_existing=False)` reads the unsubscribe headers of one message and tries these methods in order:

| Method | Condition | Action |
|---|---|---|
| `one-click` | The message has an `https` URL and `List-Unsubscribe=One-Click`, and the POST succeeds. | POST `List-Unsubscribe=One-Click` to the URL. |
| `email` | The message has a `mailto:` target. | Sends an email from the account through Gmail. |
| `link` | The message has an `https` URL only. | Returns `url` for the user to open. |

If no method applies, it raises `GmailError`. After that, it removes the sender from the list and runs `sync()`. With `trash_existing`, it trashes the sender's mail in the label and returns `trashed`.

`public_https(url)` is `True` only for an `https` URL whose host resolves to global, non-multicast addresses. `_one_click()` checks it before the POST. `_PublicRedirects` checks it again on each redirect.

## Status

`status()` returns `ok`, `client`, `connected`, `label`, `senders`, `account`, `sign_in`, `ready` and, for errors other than `not_signed_in`, `error`. `ready` is `True` when Gmail is connected and the list has one or more senders.

## Page API functions

Each `api_<name>(arg, body)` function is one page call. [`dashboard/plugin_api.py`](../../../dashboard/plugin_api.py) dispatches `/call/<name>` to it. See [the API reference](../api.md).

## Caches

`_C` is the module object `sys.modules["_reading_cache"]`. It has `meta` (message id to metadata), `label_id`, `label_name` and `email`. `importlib.reload(reading_core)` does not replace it. `trash()`, `sync()` (after a move), `remove_senders(restore=True)` and `unsubscribe(trash_existing=True)` remove entries from `meta`.

## Dependencies

- **Used by:** [`reading_cli.py`](reading-cli.md), [`__init__.py`](plugin-entry.md), [`dashboard/plugin_api.py`](dashboard.md).
- **Uses:** `hermes_cli.plugin_provider_requests`, `hermes_cli.auth_constants`, `hermes_cli.config`, `hermes_constants`, `agent.secret_scope`, `yaml` (all from Hermes). Standard library for the rest.
