# Module: `reading_cli.py`

[`reading_cli.py`](../../../reading_cli.py) is the `hermes reading` command. [`__init__.py`](plugin-entry.md) registers it with `setup_fn=setup` and `handler_fn=run`. All Gmail work goes to [`reading_core`](reading-core.md).

## Functions

| Function | Description |
|---|---|
| `setup(parser)` | Adds the subcommands to the argparse parser. The selected subcommand is in `args.reading_cmd`. |
| `run(args)` | Runs one subcommand. Returns `0` on success, `1` on a `GmailError` (message on stderr), `2` when no subcommand is given (prints the examples). |
| `import_label(label)` | Moves all mail of another label (name or id) into the Reading label, adds its senders, and runs `sync()`. |
| `parse_since(text)` | Converts `<number><m|h|d|w>` to seconds. Exits with a message on other input. |
| `_read_client(path)` | Reads `client_id` and `client_secret` from a Google client JSON (`installed`, `web` or top level). Exits when the id does not end with `.apps.googleusercontent.com`. |
| `_hermes(*args)` | Runs the `hermes` executable with the given arguments. Removes env variables that start with `HERMES_YOLO` or `HERMES_ACP_AUTO_APPROVE`. |
| `_connect(client_file, no_browser)` | Saves the client with `hermes config set`, then runs `hermes auth add reading:google`. Prints the client steps and exits when no client is set. |

## Subcommands

| Subcommand | Arguments | Calls | Output |
|---|---|---|---|
| `setup` | `--client FILE`, `--no-browser` | `_connect()` when not connected or `--client` is given. Then `scan()` when the list is empty. | Text |
| `status` | `--json` | `status()` | Text or JSON |
| `scan` | `--days N`, `--add suggested\|all`, `--json` | `scan()`, then `add_senders()` with `--add` | Text or JSON |
| `senders` | `--json` | `load_senders()` | One address per line, or JSON |
| `add` | `EMAIL...` | `add_senders()` | JSON |
| `remove` | `EMAIL...`, `--restore` | `remove_senders()` | JSON |
| `sync` | `--dry-run` | `sync()` | JSON |
| `import-label` | `LABEL` | `import_label()` | JSON |
| `list` | `--since`, `--json` | `list_messages()` | `MM-DD HH:MM  id  from  subject` lines, or JSON |
| `export` | `--since` (default `24h`), `--limit` (default `30`) | `list_messages()`, then `message_text()` with 6 threads | A count line, then Markdown texts separated by `---` |
| `unsubscribe` | `ID`, `--trash` | `unsubscribe()` | JSON |

`export` does not mark messages as read, because `message_text()` has no side effects.

## Dependencies

- **Used by:** [`__init__.py`](plugin-entry.md).
- **Uses:** [`reading_core`](reading-core.md), the `hermes` executable (for `config set` and `auth add`).

The full command reference for users is in [docs/reference.md](../../reference.md#commands).
