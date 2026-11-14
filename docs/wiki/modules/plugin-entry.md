# Module: plugin entry (`__init__.py`, `plugin.yaml`)

[`__init__.py`](../../../__init__.py) is the Python entry point that Hermes loads. [`plugin.yaml`](../../../plugin.yaml) is the manifest. Together they make the agent half of Reading.

## `register(ctx)`

Hermes calls `register(ctx)` once. It does these registrations:

| Call | Registers |
|---|---|
| `ctx.register_cli_command(name="reading", setup_fn=setup, handler_fn=run, ...)` | The `hermes reading` command from [`reading_cli.py`](reading-cli.md). |
| `ctx.register_context_reference(_make_provider())` | The `@newsletter:` reference. If the Hermes version has no context references, the exception is ignored. |
| `ctx.register_skill(name, path)` | Each `skills/<name>/SKILL.md`. The repo has one skill, [`skills/reading`](../../../skills/reading/SKILL.md). |

The module adds its own directory to `sys.path`, so `import reading_core` works.

## `NewsletterReference`

`_make_provider()` returns an instance of `NewsletterReference`, a subclass of `agent.context_references.ContextReferenceProvider`. The class is defined inside the function, because the Hermes import works only at registration time.

| Member | Value or behaviour |
|---|---|
| `prefix` | `"newsletter"` |
| `description` | `"A newsletter from Reading"` |
| `autocomplete(query, limit=10)` | Gets the 100 newest messages with `list_messages(100)` in a thread. Keeps messages whose subject or sender contains the query. Returns `ContextCompletionItem(text=id, display=subject[:80], meta=from)`. Returns `[]` on any error. |
| `expand(target)` | Returns `message_text(target)` in a thread. Returns `None` when the target is not alphanumeric. |

## `plugin.yaml`

| Key | Value |
|---|---|
| `name`, `version` | `reading`, `1.0.0` |
| `requires_hermes` | `>=0.23.1` |
| `kind` | `standalone` |
| `requires_env` | `READING_GOOGLE_CLIENT_ID`, `READING_GOOGLE_CLIENT_SECRET` (secret) |
| `oauth` | One client, id `google`. Scopes `gmail.modify` and `gmail.settings.basic`. Host `gmail.googleapis.com`. `access_type: offline`, `prompt: consent`. |
| `config_schema` | `label_name` (`Reading`), `scan_days` (`30`), `list_limit` (`300`), `mark_read` (`true`) |

[`after-install.md`](../../../after-install.md) is the text that Hermes shows after the install.

## Dependencies

- **Uses:** [`reading_cli`](reading-cli.md), [`reading_core`](reading-core.md), `agent.context_references` from Hermes.
