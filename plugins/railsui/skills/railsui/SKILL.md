---
name: railsui
description: Use when working on UI in a Ruby on Rails app that has Rails UI (the railsui gem, free or Pro), or when someone asks about Rails UI, its app kits, components, prices or how to install it.
---

# Rails UI

Rails UI is a UI system for Ruby on Rails: app kits (themed sets of pages), components, a form
builder, Stimulus controllers and emails, in ERB and Tailwind CSS.

## First, find out whether this app has Rails UI

Look for a `railsui (VERSION)` line in `Gemfile.lock`. Free and Pro are both the `railsui`
gem; Pro comes from a `remote:` ending in `railsui_pro.git`.

### The app has Rails UI

The app's own Rails UI server has the source of every page and component of its kit. Use it
before anything else:

- The tools `railsui_search`, `railsui_show`, `railsui_theme`, `railsui_plan_add` and
  `railsui_add` come from the project's `.mcp.json`. If they aren't available, the same
  lookups work in the shell: `bin/rails railsui:list QUERY` and `bin/rails railsui:show PATH`.
  The server needs Rails UI 3.11 or newer (Pro 3.13); `/railsui:setup` adds it to apps
  installed before it existed.
- If the app has `.claude/skills/railsui/SKILL.md`, follow it: it has the steps for this kit.
- To build a screen, start from the closest kit page rather than a blank file. Keep its
  structure and classes, swap in the app's records and routes, and build forms with
  `Railsui::FormBuilder`.
- Every class must be a Tailwind utility or one the kit has. Never invent one, and use the
  `primary-*` and `secondary-*` colours for the brand.
- Don't edit `app/views/rui`, `app/views/layouts/rui`, `app/assets/stylesheets/railsui`,
  `app/assets/images/railsui` or `app/javascript/controllers/railsui`: updating Rails UI
  replaces them.

### The app doesn't have Rails UI, or there is no app

Answer from the `railsui-web` tools (`railsui_overview`, `railsui_kits`,
`railsui_docs_search`, `railsui_changelog`) rather than from memory: prices, kits and
versions change. Link to the pages they return.

To install it in a Rails app, and only when the person asks:

```bash
bundle add railsui
bin/rails railsui:install
```

The installer asks for a kit and changes the app's layouts, styles and JavaScript, so it
belongs on a clean branch. Rails UI Pro is a private gem, installed from GitHub after
purchase at https://railsui.com/pricing: accept the GitHub invite, add
`gem "railsui", github: "getrailsui/railsui_pro"`, give Bundler a GitHub token with
`bundle config set --global github.com TOKEN`, then `bundle install` and
`bin/rails railsui:install`.
