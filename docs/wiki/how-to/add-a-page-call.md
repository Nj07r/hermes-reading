# How to add a page call

This guide shows how to add a new call that `page.html` can send to the backend. You need a development copy of Reading. See [Getting started](../getting-started.md).

The backend has no route per call. `/call/<name>` runs `reading_core.api_<name>(arg, body)`. See [the dashboard module](../modules/dashboard.md) for the route rules.

## Steps

1. In [`reading_core.py`](../../../reading_core.py), add a function named `api_<name>`. Use lower-case letters and `_` only, because the Desktop bridge refuses other names.

   ```python
   def api_ping(_arg="", body=None) -> dict:
       return {"ok": True, "echo": _arg}
   ```

   - `_arg` is the `id` query parameter, a string.
   - `body` is the parsed JSON body of a POST, or `None`. Use `_body(body)` to get a dict.
   - Return a dict that can be serialized as JSON. Include `"ok": True`.
   - To report an error, raise an exception, for example `GmailError`. The route returns status 502 with the message.

2. If the call changes mail, senders or settings, add its name to `CHANGES` in [`dashboard/plugin_api.py`](../../../dashboard/plugin_api.py). The route then refuses GET for it.

3. If you changed `plugin_api.py`, restart the gateway. A change to `reading_core.py` alone needs no restart, because the route reloads the module on each call.

4. In [`page.html`](../../../page.html), send the call with `api()`:

   ```js
   const r = await api("ping", "hi");
   ```

   For a call in `CHANGES`, give the method and the body: `api("name", id, "POST", { ... })`. `api()` throws when the result has `ok: false`.

5. If the call has a pure part, add a test to [`tests/test_core.py`](../../../tests/test_core.py).

## Check the call

You can call the route without a browser. Run this from the repository root:

```bash
~/.hermes/hermes-agent/venv/bin/python - <<'EOF'
import sys; sys.path.insert(0, "dashboard")
import plugin_api
from fastapi import FastAPI
from fastapi.testclient import TestClient
app = FastAPI(); app.include_router(plugin_api.router, prefix="/api/plugins/reading")
c = TestClient(app)
print(c.get("/api/plugins/reading/call/ping?id=hi", headers={"X-Reading": "1"}).json())
print(c.get("/api/plugins/reading/call/ping?id=hi").status_code, c.get("/api/plugins/reading/call/ping?id=hi").json())
EOF
```

With the `api_ping` example, the output is:

```text
{'ok': True, 'echo': 'hi'}
403 {'ok': False, 'error': 'missing X-Reading header'}
```

The second line shows that a call without the `X-Reading` header is refused.

## If something goes wrong

| Result | Cause |
|---|---|
| 404 `no such call: <name>` | The function name is not `api_<name>`, or the name is not a Python identifier. |
| 403 `<name> needs POST` | The name is in `CHANGES` and the request uses GET. |
| 400 `body is not JSON` | The POST body is not valid JSON. |
| 502 with a message | The function raised an exception. Read the message. |
| `Reading: bad call` in Desktop | The name has characters other than `a` to `z` and `_`. |
