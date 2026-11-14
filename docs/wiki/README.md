# Reading code wiki

Reading is a Hermes plugin for newsletters. It moves the newsletters that a user picks out of the Gmail inbox into one Gmail label, with native Gmail filters. It shows that label in a reader page, in Hermes Desktop and in any browser. Hermes can read each newsletter through the `@newsletter:` reference and the `hermes reading export` command.

This wiki describes the code. For the product, see the [main README](../../README.md), [About Reading](../about-reading.md) and the [user reference](../reference.md).

## Key concepts

- **Routed sender**: an address in `HERMES_HOME/reading/senders.json`. Gmail filters move its mail into the label.
- **Label**: the Gmail label for newsletters. The default name is `Reading`.
- **Sync**: the step that makes the Gmail filters match the sender list and moves inbox mail of routed senders.
- **Scan**: a read of recent inbox headers that finds mailing-list senders and suggests the newsletters.
- **Page call**: one function `api_<name>` in the core, called at `/api/plugins/reading/call/<name>`.
- **Bridge**: the `postMessage` protocol between the reader page and the Desktop pane.

## Entry points

| File | Runs when |
|---|---|
| [`__init__.py`](../../__init__.py) | Hermes loads the plugin. `register(ctx)` adds the command, the reference and the skill. |
| [`reading_cli.py`](../../reading_cli.py) | A user or a cron job runs `hermes reading ...`. |
| [`dashboard/plugin_api.py`](../../dashboard/plugin_api.py) | The gateway serves `/api/plugins/reading/`. |
| [`desktop/plugin.js`](../../desktop/plugin.js) | Hermes Desktop loads the plugin and the user opens **Reading**. |
| [`page.html`](../../page.html) | The reader page opens, in Desktop or in a browser. |

## Architecture

All Gmail access is in `reading_core.py`. The CLI, the context reference and the page backend call it. Every Gmail request goes through Hermes's `credentialed_provider_request`, so Reading never holds a token. [Architecture](architecture.md) explains the parts and the design decisions, with the system diagram.

## Module map

| Module | Purpose |
|---|---|
| [`reading_core.py`](modules/reading-core.md) | Gmail access, sender list, filters, scan, messages, unsubscribe, page call functions. |
| [`reading_cli.py`](modules/reading-cli.md) | The `hermes reading` subcommands. |
| [`__init__.py` and `plugin.yaml`](modules/plugin-entry.md) | Plugin registration, the `@newsletter:` reference, the manifest. |
| [`dashboard/`](modules/dashboard.md) | The page backend, the web launcher and the web app manifest. |
| [`desktop/plugin.js`](modules/desktop.md) | The Desktop route, sidebar row and message bridge. |
| [`page.html`](modules/reader-page.md) | The reader page: list, carousel, email frames, keys, setup. |

[`skills/reading/SKILL.md`](../../skills/reading/SKILL.md) is a skill for the agent, not code. [`tests/test_core.py`](../../tests/test_core.py) has the unit tests.

## Reference

- [API reference](api.md): the page calls and the Desktop bridge messages.
- [Data shapes](diagrams/class-diagram.md): the dicts that the core returns, and the classes.
- [Sequence diagrams](diagrams/sequences.md): open an email, add senders, ask Hermes, unsubscribe.

## Tutorial and guides

- [Getting started](getting-started.md): clone the repository, run the tests and validate the plugin.
- [How to add a page call](how-to/add-a-page-call.md).

Rendered images of the system diagram and the sequence diagrams are in [`img/`](img/).
