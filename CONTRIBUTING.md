# Contributing

Pull requests are welcome. Please read the scope first: it saves both of us
from a large change that cannot be merged.

## Scope

- **Official API only.** Tools call the documented
  [Smart Home API](https://yandex.ru/dev/dialogs/smart-home/doc/en/concepts/platform-protocol)
  at `api.iot.yandex.net`.
- **Smart-home OAuth token only.** The server holds one credential: an OAuth
  token with the `iot:view` and `iot:control` scopes. It does not ask for a
  password, session cookies, an x-token or any other credential that opens the
  whole Yandex account, and it does not sign in as another application.

Why: anyone who installs this package to switch a light trusts every release
with their token. A token limited to the smart home keeps the cost of a bad
release small. Undocumented endpoints also change without notice.

Features that need the web API behind yandex.ru/iot (editing scenarios,
alarms, rooms and similar) belong in a separate package. If you publish one,
open an issue and it can be linked from the README.

If you are unsure whether an idea fits, open an issue before writing the code.

## Development

```bash
uv sync
uv run pytest
uv run --only-group lint ruff check .
```

CI runs the tests on Python 3.10 and 3.14 against mcp 1.x, mcp 2.x, the lowest
declared dependency versions and the newest releases, and audits the
dependencies and workflows. Tests must not call the network: mock the API with
`respx`, as the existing tests do.

Tools that change state should be annotated as such, and report a failure when
Yandex does not confirm the action.
