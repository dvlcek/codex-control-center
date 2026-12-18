# Codex Control Center

**Stay in flow while Codex works.**

A local-first desktop companion for developers using OpenAI Codex. Keep an eye on task progress, context usage, recent activity and output without constantly switching between windows.

[**Get the latest release**](../../releases/latest) · [**Explore the source**](src/) · [**Report an issue**](../../issues) · [**Contribute**](CONTRIBUTING.md)

> Independent community project. Not affiliated with or endorsed by OpenAI.

---

## Built for the way developers actually work

| Stay informed | Stay focused | Stay in control |
| --- | --- | --- |
| Follow task phases, elapsed time, context and rate limits when available. | Use compact mode, always-on-top, tray support and completion notifications. | Copy the latest output or Git diff, send follow-ups and queue the next instruction. |

### Local-first by design

No account, telemetry, cloud backend or uploaded session history. The app reads local Codex session data, typically from `~/.codex`. An optional VS Code bridge provides workspace and file context.

## Install

Download the [latest GitHub release](../../releases/latest). On Windows, choose the Setup executable for a normal installation or the Portable executable to run without installing.

**Note:** Builds are currently unsigned. Windows SmartScreen may show an unknown-publisher warning. macOS and Linux packages depend on release availability.

## Run locally

Requires Node.js 24+, Codex CLI, and Git for Git-related features.

```bash
git clone https://github.com/dvlcek/codex-control-center.git
cd codex-control-center
npm install
npm run verify
npm start
```

Build packages with `npm run dist:win`, `npm run dist:mac` or `npm run dist:linux`. Output is written to `release/`.

## Developer details

- **Desktop runtime:** Electron with isolated, sandboxed renderer and restricted preload IPC.
- **Session monitoring:** local Codex data directory; optional VS Code integration.
- **Workflow:** latest task, activity, output, diffs and follow-up controls.
- **Privacy:** local settings and workspace bridge data; no remote backend.

For implementation details, browse [`src/`](src/) and [`vscode-bridge/`](vscode-bridge/). Security reports: [SECURITY.md](SECURITY.md). Changes: [CHANGELOG.md](CHANGELOG.md).

## Contribute

Issues and focused pull requests are welcome. Include OS, app version, reproduction steps and expected versus actual behavior. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License & trademark

[MIT](LICENSE). OpenAI and Codex are trademarks of their respective owners. This is not an official OpenAI product.
