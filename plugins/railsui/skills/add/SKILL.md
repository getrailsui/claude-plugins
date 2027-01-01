---
name: add
description: Add a Rails UI page or component example to this Rails app, with its partials, images and Stimulus controllers.
argument-hint: <page-or-example> [--to app/views/path.html.erb]
disable-model-invocation: true
---

Add `$ARGUMENTS` from the app's Rails UI kit to this app.

1. Check `Gemfile.lock` has a `railsui (VERSION)` line. Free and Pro are both the `railsui`
   gem; Pro comes from a `remote:` ending in `railsui_pro.git`. If there is none, say so and
   stop: the free gem installs with `bundle add railsui` and `bin/rails railsui:install`, and
   Pro from GitHub after purchase (https://railsui.com/pricing).
   Adding needs Rails UI 3.11 or newer (Pro 3.13). If the version is older, say to run
   `bundle update railsui` and `bin/rails g railsui:update`, and stop.
2. If no name was given, list the kit's pages with `railsui_search` (or
   `bin/rails railsui:list pages`) and ask which one.
3. Get the plan without changing anything: the `railsui_plan_add` tool, or
   `bin/rails g railsui:add NAME --pretend` (add `--to PATH` if one was given).
4. Show the plan: the files it will copy, the files it will change and any conflicts. Ask
   before going on. Never overwrite a file unless the person says to.
5. Add it with the `railsui_add` tool, or `bin/rails g railsui:add NAME` with the same
   options. Only if the person agreed to replace the conflicting files, pass
   `overwrite: true` to the tool or `--overwrite` to the generator (not `--force`, which it
   ignores).
6. Say where the new page is, and which route or layout it uses. Offer to wire it to the
   app's own records and routes next.
