# Rails UI plugins for Claude Code

```text
/plugin marketplace add getrailsui/claude-plugins
/plugin install railsui@railsui
```

## railsui

- **A skill** that Claude uses on UI work in a Rails app with Rails UI: it starts from the
  closest app kit page, uses the kit's classes and form builder, and leaves the files Rails
  UI updates alone. In a project without Rails UI it answers questions about it from
  railsui.com.
- **`/railsui:add NAME`** adds a kit page or component example to the app, with its
  partials, images and Stimulus controllers. It shows the plan first and never overwrites
  without asking.
- **`/railsui:theme`** shows the app's kit, colours, fonts and classes.
- **`/railsui:setup`** sets up an app installed before Rails UI had an MCP server.
- **The railsui.com MCP server** (`https://railsui.com/mcp`): the kits, docs search and
  recent releases. Read-only, no account.

The tools that read and add your kit's source run inside the app, from the gem:
`bin/rails railsui:mcp`. `rails railsui:install` adds them to `.mcp.json` (Rails UI 3.11 and
Pro 3.13 or newer), so everyone on the team gets them; this plugin doesn't start a second copy.

`/railsui:add`, `/railsui:setup` and the in-app tools need Rails UI 3.11 or newer (Pro 3.13).
The railsui.com tools work anywhere.

Cursor and Codex: see https://railsui.com/ai.

MIT licence.
