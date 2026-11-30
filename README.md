# Batty plugins

The Claude Code plugin for [Batty](https://batty.sstools.co), the macOS terminal multiplexer. It adds the `batty-cli` skill, the `batty mcp` server and a SessionStart hook that tells Claude Code which Batty Pane it is running in.

The plugin runs `batty` from your `PATH`. Install the command first: Batty → Settings → Advanced → Command Line and AI Agents → Install CLI.

In Claude Code:

```
/plugin marketplace add brennanMKE/batty-plugins
/plugin install batty@batty-plugins
```

`batty agent install` sets up the same plugin from the app. Use one or the other, not both: both would register the `batty` MCP server and hook twice.

Generated from Batty 1.5.0 by `tools/build-agent-downloads.py`; don't edit by hand.
