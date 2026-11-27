# AutoViral Controller MCP

**Let your AI use a real iPhone.** The [AutoViral Controller](https://avirality.com/controller/) plugs into an iPhone's charging port. This MCP server lets Claude, ChatGPT, Cursor, VS Code, n8n or any MCP client see that iPhone's screen and tap, swipe, type and open apps on it, then save what worked as a workflow you can run again or schedule.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=autoviral-controller&config=eyJ1cmwiOiJodHRwczovL2F2aXJhbGl0eS5jb20vYXBpL21jcC9jb250cm9sbGVyIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_MCP-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=autoviral-controller&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//avirality.com/api/mcp/controller%22%7D)

| | |
|---|---|
| **Endpoint** | `https://avirality.com/api/mcp/controller` |
| **Transport** | Streamable HTTP (remote, hosted, nothing to run locally) |
| **Auth** | OAuth 2.1: your AI app asks you to sign in to AutoViral and allow it. API keys also work, for n8n and scripts. |
| **Registry name** | `com.avirality/controller` |
| **Website** | https://avirality.com/controller/ |

This repository holds the public connection details, install configs, a Claude Code plugin and examples. The server itself is hosted by AutoViral; there is no code to build or run.

## What you need

1. **An AutoViral Controller** for each iPhone: [buy one at avirality.com/controller](https://avirality.com/controller/) ($150, volume pricing from 5+).
2. **The AVScreenStream app** on the iPhone (free on the App Store). It shares the screen with your dashboard so the AI can read it.
3. **An AutoViral account.** You sign in the first time your AI app connects; no key to copy.

## Install

Add the URL `https://avirality.com/api/mcp/controller` in your AI app. The first time it connects, a browser opens: sign in to AutoViral and press **Allow**. You can disconnect any app later in the dashboard under **Settings → Developer → Connected apps**.

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → **Add custom connector**, URL `https://avirality.com/api/mcp/controller`, then **Connect**.

### Claude Code

```bash
claude mcp add --transport http autoviral-controller https://avirality.com/api/mcp/controller
```

Then run `/mcp`, pick `autoviral-controller` and choose **Authenticate**.

Or install the plugin from this repo (adds the server plus an "iPhone controller" skill):

```bash
claude plugin marketplace add ZacharyT132/autoviral-controller-mcp
claude plugin install autoviral-controller@autoviral
```

### ChatGPT

Settings → Apps & Connectors → Advanced → turn on **Developer mode**, then create a connector with the URL above and OAuth authentication.

### Cursor

Click **Add to Cursor** above, or put [`configs/cursor.json`](configs/cursor.json) in `~/.cursor/mcp.json`.

### VS Code

Click **Install in VS Code** above, or copy [`configs/vscode.json`](configs/vscode.json) into `.vscode/mcp.json`.

### Gemini CLI

```bash
gemini extensions install https://github.com/ZacharyT132/autoviral-controller-mcp
```

### Windsurf, Cline and other clients

Any client that speaks streamable HTTP with OAuth: URL `https://avirality.com/api/mcp/controller` ([`configs/windsurf.json`](configs/windsurf.json)). Clients that only run local (stdio) servers can use [`configs/stdio-proxy.json`](configs/stdio-proxy.json), which signs in through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote).

### n8n, scripts and servers (API key)

Automations have nobody to press Allow, so they use an API key instead: dashboard → **Settings → Developer → Use an API key instead**. Send it as `Authorization: Bearer YOUR_API_KEY` (or `X-API-Key`). n8n setup: [`docs/n8n.md`](docs/n8n.md). Key-based configs for each client: [`configs/api-key/`](configs/api-key/).

## Tools

19 tools, grouped by what they act on. Read-only and destructive actions are split so clients can ask before anything changes. Full list: [`docs/tools.md`](docs/tools.md).

| Tool | What it does |
|---|---|
| `phones` | List your iPhones, phone info, pick the default phone, wake the screen |
| `screen` | Read the screen: text and icons with an index to tap, plus a screenshot |
| `tap` | Tap (or long press) an element, text or point |
| `swipe` | Swipe or scroll in a direction |
| `type` | Type text into a field, or press a key |
| `open_app` | Open an app by name |
| `wait` | Wait for the screen to settle |
| `controller` | The controller's link status and cursor calibration |
| `camera_roll_read` / `camera_roll_write` | List, download, upload and delete photos and videos (Controller Plus) |
| `task` | Begin and end a task, so a successful one can be saved |
| `workflows_read` / `workflows_write` | Saved workflows: list, inspect, run, improve, edit rules |
| `schedules_read` / `schedules_write` | Run workflows once, daily, weekly or on an interval |
| `media_library_read` / `media_library_write` | Files your workflows use |
| `assist` | Help a scheduled run that is stuck on an unfamiliar screen |
| `purchase` | Quotes and checkout links for Controller Plus or more controllers; always asks you first |

## Example prompts

- "Open Notes on my iPhone and write today's shopping list: eggs, coffee, oat milk."
- "Check my iPhone's calendar for tomorrow and read me the first three events."
- "Upload `hero.jpg` to my iPhone's camera roll, then open Photos to confirm it's there."
- "Save what you just did as a workflow called *Morning notes* and run it every weekday at 8:00."

More in [`examples/prompts.md`](examples/prompts.md).

## Pricing

- **Controller:** $150 one-time per iPhone (less at 5+, 10+, 25+, 50+).
- **Controller Plus:** $20/month per iPhone, adds camera-roll upload, download and delete. Screen, taps, typing, workflows and schedules are included with every controller.

## Safety

- The AI acts only on iPhones connected to **your** account, after **you** sign in and allow it.
- Destructive tools are annotated (`destructiveHint`) so your client can ask before running them.
- `purchase` never charges without your explicit yes: it returns a quote or a checkout link first.
- Disconnect an app, or revoke an API key, any time in Settings → Developer.

## Links

- Product: https://avirality.com/controller/
- Docs: https://avirality.com/docs/mcp/
- Privacy: https://avirality.com/legal/privacy/
- Terms: https://avirality.com/legal/terms/

## License

The contents of this repository (docs, configs, examples) are MIT licensed. The hosted AutoViral service is proprietary and covered by the [Terms](https://avirality.com/legal/terms/).
