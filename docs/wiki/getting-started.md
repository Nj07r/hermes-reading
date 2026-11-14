# Getting started

In this tutorial, we will get a working copy of Reading and run its tests. Then we will make the core parse an unsubscribe header and validate the plugin. We do not need a Google account for this. We use the Python of the Hermes install.

## Before we start

We need these items:

- Hermes Agent, installed in `~/.hermes/hermes-agent`, with the `hermes` command on the `PATH`.
- `git`.

## Get the code

1. Open a terminal in an empty directory.
2. Clone the repository:

   ```bash
   git clone https://github.com/Nj07r/hermes-reading
   ```

   The output is:

   ```text
   Cloning into 'hermes-reading'...
   ```

3. Go into the new directory:

   ```bash
   cd hermes-reading
   ```

4. List the files:

   ```bash
   ls
   ```

   The output is:

   ```text
   LICENSE
   README.md
   __init__.py
   after-install.md
   dashboard
   desktop
   docs
   page.html
   plugin.yaml
   reading_cli.py
   reading_core.py
   skills
   tests
   ```

   Notice `reading_core.py`. All the Gmail logic is in this one file.

## Run the tests

1. Run the test suite with the Python of Hermes:

   ```bash
   PYTHONPATH=~/.hermes/hermes-agent ~/.hermes/hermes-agent/venv/bin/python -m unittest discover -s tests
   ```

   The output is:

   ```text
   ...........................
   ----------------------------------------------------------------------
   Ran 27 tests in 0.218s

   OK
   ```

   The time changes from run to run. The tests use a fake Gmail, so they send no network requests. `PYTHONPATH` lets one test import the Hermes OAuth checks.

## Parse a header

The core has pure functions that need no Gmail. We give one of them an unsubscribe header, like the header that a newsletter sends.

1. Parse a `List-Unsubscribe` header with one-click support:

   ```bash
   ~/.hermes/hermes-agent/venv/bin/python -c 'import reading_core as c; print(c.parse_unsubscribe("<mailto:leave@example.com>, <https://example.com/u/42>", "List-Unsubscribe=One-Click"))'
   ```

   The output is:

   ```text
   {'https': 'https://example.com/u/42', 'mailto': 'mailto:leave@example.com', 'one_click': True, 'available': True}
   ```

   Notice `one_click`. Reading uses the `https` address for a one-click POST because the second argument allows it.

2. Split a `From` header:

   ```bash
   ~/.hermes/hermes-agent/venv/bin/python -c 'import reading_core as c; print(c.split_from("\"Example News\" <News@Example.com>"))'
   ```

   The output is:

   ```text
   ('Example News', 'news@example.com')
   ```

   The address is now in lower case. The sender list stores addresses in this form.

## Validate the plugin

1. Run the Hermes plugin validator on the directory:

   ```bash
   hermes plugins validate .
   ```

   The validator prints one line with a `✓` for each check, for example the manifest, the `oauth` block and the entry files. The last line is:

   ```text
   Validation passed.
   ```

## What we did

We have a copy of Reading that passes its 27 tests and the Hermes validator. We used the core without Gmail to parse two email headers.

## Next steps

- [Architecture](architecture.md): how the parts work together, and why.
- [Module map](README.md#module-map): one reference page for each part of the code.
- [How to add a page call](how-to/add-a-page-call.md).
- The [main README](../../README.md#install) has the install and Gmail setup for daily use.
