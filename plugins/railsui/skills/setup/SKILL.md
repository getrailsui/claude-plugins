---
name: setup
description: Set up Rails UI for coding agents in this app: the MCP server, AGENTS.md, rules and the build-a-screen skill.
disable-model-invocation: true
---

Set up this app's Rails UI for coding agents.

1. Check `Gemfile.lock` has `railsui` or `railsui_pro`. If not, say so and stop.
2. If `Gemfile.lock` has no `mcp` gem, run `bundle add mcp --group development`.
3. Run `bin/rails g railsui:ai`. It writes `AGENTS.md`, the Cursor and Claude Code rules, the
   build-a-screen skill and the MCP server in `.mcp.json` and `.cursor/mcp.json`.
   Before Rails UI 3.11 (Pro 3.13) it doesn't write the MCP files: if `.mcp.json` has no
   `railsui` server afterwards, say that updating the gem adds it.
4. List the files it changed, and say to restart Claude Code so it loads the server. Claude
   Code asks once whether to trust the project's MCP server.
