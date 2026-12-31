---
name: add
description: Add a Rails UI page or component example to this Rails app, with its partials, images and Stimulus controllers.
argument-hint: <page-or-example> [--to app/views/path.html.erb]
disable-model-invocation: true
---

Add `$ARGUMENTS` from the app's Rails UI kit to this app.

1. Check `Gemfile.lock` has `railsui` or `railsui_pro`. If not, say so and stop: suggest
   `bundle add railsui` and `bin/rails railsui:install`.
2. If no name was given, list the kit's pages with `railsui_search` (or
   `bin/rails railsui:list pages`) and ask which one.
3. Get the plan without changing anything: the `railsui_plan_add` tool, or
   `bin/rails g railsui:add NAME --pretend` (add `--to PATH` if one was given).
4. Show the plan: the files it will copy, the files it will change and any conflicts. Ask
   before going on. Never overwrite a file unless the person says to.
5. Add it with the `railsui_add` tool, or `bin/rails g railsui:add NAME` with the same
   options.
6. Say where the new page is, and which route or layout it uses. Offer to wire it to the
   app's own records and routes next.
