# Moomoo OpenD + Skills Setup

Official Moomoo AI Agent skills, vendored from
[`MoomooOpen/moomoo-agent-hub`](https://github.com/MoomooOpen/moomoo-agent-hub)
(commit `5e3572d`) into `.claude/skills/`, per the one-click install flow in the
[AI Integration guide](https://openapi.moomoo.com/moomoo-api-doc/en/intro/ai.html).

## What's installed

| Component | Location | Status |
|---|---|---|
| `install-moomoo-opend` skill | `.claude/skills/install-moomoo-opend/` | Installed |
| `moomooapi` skill | `.claude/skills/moomooapi/` | Installed |
| Python SDK `moomoo-api` | pip | Installed (see below) |
| Moomoo OpenD gateway | local desktop app | **Must be installed on your own machine** |

Both skills load automatically in Claude Code sessions opened on this repo.

## Python SDK

```bash
pip3 install --upgrade moomoo-api
pip3 install backtrader matplotlib pandas numpy
echo "0.1.1" > ~/.moomoo_skill_version   # version stamp read by moomooapi/scripts/common.py
```

Verified working with `moomoo-api 10.10.7008`.

Note: on Debian/Ubuntu the system `pip3` can fail to build the wheel with
`AttributeError: install_layout` — that is the distro-patched `setuptools`, not
the package. Install into a virtualenv instead:

```bash
python3 -m venv .venv && .venv/bin/pip install --upgrade pip setuptools wheel
.venv/bin/pip install moomoo-api backtrader matplotlib pandas numpy
```

## OpenD gateway — install locally

OpenD is a **local GUI gateway**: it runs on your own desktop, you log into it
interactively, and the SDK connects to it over `127.0.0.1:11111`. It cannot be
installed in a headless remote container, so run this on your own machine.

Easiest path — in Claude Code on your machine, just say:

```
/install-moomoo-opend
```

The skill detects your OS, downloads the right build, installs the GUI version,
and upgrades the SDK. Or download manually from
<https://www.moomoo.com/download/OpenAPI>.

Direct download links (latest build per platform):

| Platform | Link |
|---|---|
| Windows | `https://www.moomoo.com/download/fetch-lasted-link?name=opend-windows` |
| macOS | `https://www.moomoo.com/download/fetch-lasted-link?name=opend-macos` |
| CentOS | `https://www.moomoo.com/download/fetch-lasted-link?name=opend-centos` |
| Ubuntu | `https://www.moomoo.com/download/fetch-lasted-link?name=opend-ubuntu` |

After installing:

1. Launch the **GUI** build (`moomoo_OpenD`, with the underscore) — not the
   command-line `MoomooOpenD` binary.
2. Log in with your moomoo ID / email / phone. First login requires completing
   the risk questionnaire and user agreement.
3. Confirm the listen address is `127.0.0.1` and the API port is `11111`.
4. Keep OpenD running while using the API.

API access also requires enabling OpenAPI permissions in the moomoo app — see
the [permission guide](https://openapi.futunn.com/futu-api-doc/intro/authority.html).

## Verify the connection

```python
from moomoo import *

quote_ctx = OpenQuoteContext(host='127.0.0.1', port=11111, ai_type=1)
ret, data = quote_ctx.get_global_state()
print('OK' if ret == RET_OK else 'FAILED', data)
quote_ctx.close()
```

## Trading safety

The skills default to **paper trading** (`FUTU_TRD_ENV=SIMULATE`). Live trading
must be unlocked **manually in the OpenD GUI** — the skills refuse to call
`unlock_trade` from the SDK by design. Leave that restriction in place.

## Configuration

`moomooapi` reads these environment variables (all optional):

| Variable | Default |
|---|---|
| `FUTU_OPEND_HOST` | `127.0.0.1` |
| `FUTU_OPEND_PORT` | `11111` |
| `FUTU_TRD_ENV` | `SIMULATE` |
| `FUTU_DEFAULT_MARKET` | `NONE` |
| `FUTU_SECURITY_FIRM` | unset |
