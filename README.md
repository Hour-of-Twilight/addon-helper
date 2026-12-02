# Hour of Twilight addons

Helps your AI app make World of Warcraft 3.3.5a addons work on the
[Hour of Twilight](https://houroftwilight.net/) server. Setup, help and FAQ:
**https://addons.houroftwilight.net/**

This repository is a plugin marketplace with one plugin, `hour-of-twilight-addons`. The plugin starts the
helper (a local MCP server) with [uv](https://docs.astral.sh/uv/), which must be installed; the setup command
on the website installs it. The helper updates itself each time your app starts it.

| App | Install |
|---|---|
| Claude Desktop | Customize > Plugins > Add > Add marketplace: `Hour-of-Twilight/addon-helper`, then install **Hour of Twilight addons**. Use it in a Code or Cowork session. |
| Claude Code | `claude plugin marketplace add Hour-of-Twilight/addon-helper`, then `claude plugin install hour-of-twilight-addons@hour-of-twilight` |
| Antigravity | `agy plugin install https://github.com/Hour-of-Twilight/addon-helper` |
| Codex | `codex plugin marketplace add Hour-of-Twilight/addon-helper`, then enable it in `/plugins` |

In Claude, the plugin's settings let you choose your HoT game folder and where working copies are kept. In any
app you can also just tell the AI where your game is; it remembers that.

**Experimental:** so far only tested in Claude. Problems in any app: please report them on our
[Discord](https://discord.houroftwilight.net/).

This repository is a mirror; the source lives in the HoT team's `hot-addon-mcp` repository (`plugin/`).
