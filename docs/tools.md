# Tools

The server exposes 19 tools. Groups that mix read-only and destructive actions are split into `<group>_read` and `<group>_write`, so an MCP client can run reads freely and ask before changes. Every tool carries `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint` annotations.

## Driving the phone

| Tool | What it does |
|---|---|
| `screen` | Read the screen now: its text and icons, each with an index `i` to tap by, plus a screenshot. Uses the AVScreenStream broadcast. |
| `tap` | Tap an element by index, visible text or icon id (x/y only when nothing matches). `hold: true` long-presses. |
| `swipe` | Scroll `up`/`down`/`left`/`right` (optionally inside an element), or swipe between two points. |
| `type` | Type text into the focused field (or tap a field first), clear it, submit with return, or press a key. `redact: true` keeps secrets out of replies. |
| `open_app` | Open an app by its name. |
| `wait` | Wait a number of seconds, then return the screen. |

`tap`, `swipe`, `type`, `open_app` and `wait` return the updated screen, so you rarely need `screen` again.

## Grouped tools (pass `action`)

### `phones` — Phones

| action | kind | does |
|---|---|---|
| `list` | read | every controller iPhone, whether it is ready, and its id |
| `info` | read | model, iOS, screen size |
| `select` | write | make one phone the default for the calls that follow (force=true takes it even while an AutoViral run uses it) |
| `wake` | write | light a sleeping screen |

### `controller` — Controller

| action | kind | does |
|---|---|---|
| `status` | read | the controller's USB link to the phone, uptime, memory |
| `calibration` | read | the stored cursor calibration (pass scale_x/scale_y… to set them by hand; owner only) |
| `calibrate` | write | fix where taps land, automatically: taps empty home-screen wallpaper, sees where the pointer landed, sets the scale and checks it; 15-30 s; the old calibration comes back if the check misses; apply=false only measures; owner only |

### `camera_roll` — Camera roll (Controller Plus)

| action | kind | does |
|---|---|---|
| `list` | read | newest first |
| `download` | read | one asset (preview=true: a small JPEG) |
| `upload` | write | put a file in the camera roll |
| `from_computer` | write | a file on the user's computer: returns a command to run there, which prints an avmedia: reference for upload |
| `delete` | destructive | these asset ids |
| `clear` | destructive | everything uploaded; everything=true deletes EVERY photo and video on the phone |

### `purchase` — Buy Controller Plus or more controllers / redeem a code

| action | kind | does |
|---|---|---|
| `buy` | write | Controller Plus for one phone: without confirm it returns a quote — ask the user, and only on their yes call again with its confirm code (and pay) |
| `controllers` | write | more AutoViral Controllers (the hardware, one per iPhone, one-time payment): without quantity the price by quantity and stock; with quantity plus the kit split (lightning = iPhone 14 and older, usbc = iPhone 15 and newer, adding up to quantity) a checkout link for the user to open, enter shipping and pay |
| `redeem` | write | a promo or gift code |

### `task` — Begin / end a task

| action | kind | does |
|---|---|---|
| `begin` | write | before each distinct goal, in one sentence |
| `end` | write | when it is done or you gave up; a successful task can be saved as a workflow |

### `workflows` — Workflows

| action | kind | does |
|---|---|---|
| `list` | read | every workflow |
| `get` | read | its inputs and rules |
| `runs` | read | its recent runs |
| `run_status` | read | one run |
| `save` | write | the last successful task becomes a workflow (uploads and typed text become inputs: media_1, text_1 …) |
| `run` | write | on a phone, with inputs |
| `improve` | write | run it with you as the fallback: what you do on a screen it does not know becomes rules |
| `stop` | write | cancel a run |
| `update` | write | name, goal, description, aiFallback, learning, inputDefaults / inputLabels / inputsEveryRun |
| `duplicate` | write | a copy (name) |
| `delete` | destructive | remove it |
| `add_rule` | write | when words are on screen, do tool (tap / long_press / text_input / wait / press_key) on text or at x,y (fractions 0-1) |
| `update_rule` | write | change a rule by its key (get shows them) |
| `delete_rule` | destructive | remove a rule |
| `shared_rules` | write | include (true) or take out (false) a shared rule set |

### `schedules` — Schedules

| action | kind | does |
|---|---|---|
| `list` | read | every schedule (workflow narrows it) |
| `runs` | read | its recent runs |
| `create` | write | once (runAt) / daily / weekly (atTime, weekdays 0=Sun) / interval (everyMinutes), with inputs |
| `create_many` | write | up to 200 runs, each item its own inputs (e.g. 100 posts), from startAt every everyMinutes |
| `update` | write | change it; enabled=false pauses |
| `duplicate` | write | a copy |
| `delete` | destructive | remove it |

### `media_library` — Media library

| action | kind | does |
|---|---|---|
| `list` | read | every file |
| `upload` | write | from a url or contentBase64 → an avmedia: reference |
| `delete` | destructive | one file |

### `assist` — Help stuck runs

| action | kind | does |
|---|---|---|
| `watch` | write | wait for a running or scheduled run stuck on a screen its rules do not know |
| `step` | write | act on that run's phone (tool: tap / long_press / swipe / scroll / text_input / press_key / open_app / wait, args: that action's arguments) — it becomes rules — or tool="finish" with success and reason |

Groups with both read and destructive actions appear as `<group>_read` (the read actions) and `<group>_write` (the rest): `camera_roll`, `workflows`, `schedules`, `media_library`.
