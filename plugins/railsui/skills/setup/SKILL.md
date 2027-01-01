---
name: setup
description: Set up Rails UI for coding agents in this app: the MCP server, AGENTS.md, rules and the build-a-screen skill.
disable-model-invocation: true
---

Set up this app's Rails UI for coding agents.

1. Check this folder is the Rails app: it has `Gemfile.lock` and `bin/rails`. If not, ask
   where the app is.
2. Check `Gemfile.lock` has a `railsui (VERSION)` line (Pro is the same gem, from a `remote:`
   ending in `railsui_pro.git`). If not, say so and stop.
3. The MCP server needs Rails UI 3.11 or newer (Pro 3.13). If the version is older, say to
   run `bundle update railsui` and `bin/rails g railsui:update`, which sets the server up,
   and stop.
4. If `Gemfile.lock` has no `mcp` gem, say you will add it to the Gemfile, then run
   `bundle add mcp --group development`.
5. Run `bin/rails g railsui:ai`. It writes `AGENTS.md`, the Cursor and Claude Code rules, the
   build-a-screen skill and the MCP server in `.mcp.json` and `.cursor/mcp.json`, and adds
   `@AGENTS.md` to `CLAUDE.md`.
6. List the files it changed, and say to restart Claude Code so it loads the server. Claude
   Code asks once whether to trust the project's MCP server.
