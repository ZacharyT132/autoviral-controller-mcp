---
name: iphone-controller
description: Use when the user wants Claude to do something on their real iPhone (open an app, read or fill in a screen, type, post, check something, move photos) through the AutoViral Controller MCP tools (phones, screen, tap, swipe, type, open_app, workflows_*, schedules_*).
---

# Driving an iPhone with the AutoViral Controller

1. `phones` action `list` → pick the phone (or `select` one). If it is not ready, say why (controller unplugged, AVScreenStream not broadcasting).
2. `task` action `begin` with a one-sentence goal.
3. `open_app` by the app's **name** (it goes through Spotlight).
4. Act by element index: `tap`, `type`, `swipe` all return the new screen, so you rarely need `screen` again. Use x/y only when no element matches.
5. Things take a moment: `wait` 1-2 s when a screen is loading.
6. `task` action `end` with `success`. If it worked and the user may repeat it, offer `workflows_write` action `save`, then `schedules_write` to run it on a schedule.

Rules:
- Never buy anything without the user's explicit yes: `purchase` returns a quote or checkout link first; pass its confirm code only after they agree.
- Ask before destructive actions (deleting photos, workflows, schedules).
- Pass `redact: true` to `type` for passwords and codes.
- If a tool answers that a feature needs Controller Plus, give the user the link it returns.
