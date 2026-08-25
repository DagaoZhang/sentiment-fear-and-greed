# moomoo OpenD + Moomoo API Skills — Setup

Setup performed by following the official one-click flow documented at
<https://openapi.moomoo.com/moomoo-api-doc/intro/ai.html>, whose install logic lives in the
official skills repo [`MoomooOpen/moomoo-agent-hub`](https://github.com/MoomooOpen/moomoo-agent-hub)
(skill `install-moomoo-opend`, v0.1.1).

## What the one-click flow does

Sending this prompt to your AI assistant runs the whole installation:

```
Please follow the Moomoo API Skills Quick Start guide to install Skills and OpenD.
Documentation: https://openapi.moomoo.com/moomoo-api-doc/file/moomoo-openapi-skills-CN.html
```

The agent then performs six steps:

1. Detect OS (`uname -s`) and, on Linux, the distro.
2. Detect any locally installed OpenD and compare against the latest online version.
3. Download the **GUI** OpenD build for the platform and run its installer.
4. Verify the extracted installer matches the expected version.
5. Detect/upgrade the Python SDK (`moomoo-api`) and write the stamp file `~/.moomoo_skill_version`.
6. Install the common backtesting/analysis dependencies.

## Status in this repository

| Step | Status |
| --- | --- |
| Skills installed (`install-moomoo-opend`, `moomooapi`) | Done — see [`.claude/skills/`](../.claude/skills) |
| Python SDK `moomoo-api` | Done — 10.10.7008 |
| Common deps (backtrader, matplotlib, pandas, numpy) | Done |
| Skill version stamp `~/.moomoo_skill_version` | Done — `0.1.1` |
| **OpenD gateway binary** | **Not installed — must be done on your local machine (see below)** |

The skills are committed under `.claude/skills/` so they load automatically for anyone working in
this repository, and they were also installed globally per the official flow. `moomooapi/scripts/`
contains the ready-made Python scripts for quotes, K-lines, options, trading, and subscriptions.

## Why OpenD is not installed here

OpenD is the local gateway that the SDK talks to over TCP (`127.0.0.1:11111`). It cannot be
installed in this environment for two independent reasons:

1. **Network policy.** All moomoo download hosts are blocked by this session's egress proxy
   (HTTP 403 on CONNECT): `www.moomoo.com`, `www.futunn.com`, `softwaredownload.moomoo.com`,
   and the docs host `openapi.moomoo.com`.
2. **No GUI.** The skill mandates the GUI build (`moomoo_OpenD`) and forbids running the
   command-line build. OpenD requires an interactive login plus a first-time risk-assessment
   questionnaire, neither of which is possible in a headless container.

OpenD is also intentionally a *local* gateway holding your broker credentials, so a shared
ephemeral container is the wrong place for it regardless.

## Finishing the setup on your own machine

Run this in Claude Code from a checkout of this repository — the `install-moomoo-opend` skill
is already present and will drive the whole thing:

```
/install-moomoo-opend
```

Optionally pass a download directory: `/install-moomoo-opend -path ~/Downloads`
(defaults to the Desktop).

Manual equivalent, if you prefer:

1. Download the GUI OpenD for your platform from <https://www.moomoo.com/download/OpenAPI>.
2. Install and launch it, then log in with your moomoo ID / email / phone.
3. Complete the risk-assessment questionnaire and agreement on first login
   (see the [permission guide](https://openapi.futunn.com/futu-api-doc/intro/authority.html)).
4. Confirm the listen address is `127.0.0.1` and the API port is `11111`.
5. Install the SDK: `pip3 install --upgrade moomoo-api`

Linux desktops may need `apt install libxss1` (Ubuntu) or `yum install libXScrnSaver` (CentOS).

### Verify

```python
from moomoo import *

quote_ctx = OpenQuoteContext(host='127.0.0.1', port=11111, ai_type=1)
ret, data = quote_ctx.get_global_state()
print('OpenD connection successful!' if ret == RET_OK else f'Connection failed: {data}')
quote_ctx.close()
```

Or simply ask your assistant: *"Help me check the real-time quote for Apple."*

## Safety notes

- **Trade unlocking must be done manually in the OpenD GUI.** The skill refuses SDK
  `unlock_trade` calls, and that restriction should not be worked around.
- The `moomooapi` skill defaults to **paper trading** (`TrdEnv.SIMULATE`); live trading requires
  an explicit request.
- Credentials belong in environment variables (`FUTU_LOGIN_ACCOUNT`, `FUTU_LOGIN_PWD`,
  `FUTU_OPEND_HOST`, `FUTU_OPEND_PORT`, `FUTU_TRD_ENV`), never in committed files.

## Notes on this environment's install

- The `moomoo-api` sdist initially failed to build against Debian/Ubuntu's patched setuptools
  (`AttributeError: install_layout`). Upgrading setuptools first fixes it:
  `pip3 install --upgrade --ignore-installed setuptools wheel`.
- The skill notes `moomoo-api` requires `protobuf==3.*`; version 10.10.7008 installed and
  imported cleanly against protobuf 7.36.0 here.

## Licensing

The vendored skills come from the official moomoo/Futu Agent Hub (MIT). Their terms are kept
alongside them in `.claude/skills/LEGAL_MooMoo_api_en.md` and `LEGAL_MooMoo_api_cn.md`.
