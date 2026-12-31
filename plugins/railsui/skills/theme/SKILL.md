---
name: theme
description: Show this app's Rails UI kit, colours, fonts and component classes.
disable-model-invocation: true
---

Show the Rails UI theme of this app.

Use the `railsui_theme` tool. If it isn't available, read `config/railsui.yml` for the kit
name and `app/assets/stylesheets/railsui/theme.css` for the tokens, and run
`bin/rails railsui:list classes`.

Give the kit, the primary and secondary colours, the fonts and the main component classes,
briefly. If the app has no Rails UI, say so, and offer the kits from `railsui_kits`.
