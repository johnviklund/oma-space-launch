# Space Launch for Omarchy

See how long until the next SpaceX launch right in your [Omarchy](https://omarchy.org/) desktop bar. Click the countdown to see the launch time in your time zone, the rocket, the mission, and the launch site.

The panel also shows upcoming flights and links to the webcast or launch page. It uses public schedule data and saves a local copy, so opening the panel doesn’t trigger a new request each time.

![Space Launch panel](preview.png)

## Install

```bash
omarchy plugin add https://github.com/johnviklund/oma-space-launch --enable
```

Or add it without `--enable`, review the code, then run
`omarchy plugin enable oma-space-launch --section center`.

## Remove

```bash
omarchy plugin remove oma-space-launch
rm -rf "${XDG_CACHE_HOME:-$HOME/.cache}/oma-space-launch"   # optional: cached launch data
```

## Dependencies

- `curl` 8.4 or newer and `jq` (preinstalled on Omarchy) — used by `scripts/fetch-launches.sh`.
- Python 3 (preinstalled on Omarchy) — bounds existing cache reads before they reach the shell.
- Network access to the public [Launch Library 2](https://thespacedevs.com/llapi) API
  (`ll.thespacedevs.com`), polled at most every 15 minutes and cached under
  `${XDG_CACHE_HOME:-~/.cache}/oma-space-launch/`.

Launch responses are limited to 1 MiB before parsing, and each cached text field has a byte limit.
The final cache is limited to 64 KiB. Existing caches have the same read limit, including after an upgrade.
Oversized caches are ignored and refetched. Rejected API responses leave the previous cache in place.

## How it works

The [fetch script](scripts/fetch-launches.sh) downloads and checks the schedule. [Model.js](Model.js) prepares the data for the interface. See [PRODUCT.md](PRODUCT.md) for countdown behavior and [DESIGN.md](DESIGN.md) for the panel layout and keyboard controls.

## License

[MIT](LICENSE)

## Docs

| Doc | What it's for |
|---|---|
| [`PRODUCT.md`](PRODUCT.md) | What this is, why it exists, and the desired end state |
| [`DESIGN.md`](DESIGN.md) | This plugin's UI additions on top of Omarchy's host styling |
| [`dev/agent-tools/README.md`](dev/agent-tools/README.md) | Optional setup for coding-agent instructions and verification skills |
| [`ROADMAP.md`](ROADMAP.md) | Phased build sequence |
| [`MEMORY.md`](MEMORY.md) | Index of durable patterns learned while building this |
| [`TODO.md`](TODO.md) | Intake scratchpad for not-yet-scoped ideas |
| [`WORKLOG.md`](WORKLOG.md) | Rolling pointer-index of what was built, into git history |

Recent development uses the personal `jflow` skill: `spec` → `build` → `check` → `done`, with
tracked run records under `.jflow/<slug>/`. Earlier `workflow` runs remain under `.workflow/<slug>/`.

## Install and develop

From the repository root, validate and install the plugin as a user-owned development symlink:

```bash
omarchy plugin validate .
ln -sfn "$PWD" ~/.config/omarchy/plugins/oma-space-launch
omarchy-shell shell rescanPlugins
omarchy plugin enable oma-space-launch --section center
```

The bar reloads plugin code from that symlink. Middle-click the pill to force a data refresh.

For isolated verification, use the [verify skill](dev/agent-tools/verify-oma-space-launch/SKILL.md)
and its [feature map](dev/agent-tools/verify-oma-space-launch/features/README.md).
Its `control` CLI runs a separate, invisible shell with stubbed network and browser calls.
`control seed --fixture webcast` loads the webcast fixture; `control seed --status 5` seeds Hold.
The exact, NET, TBD and empty fixtures cover the other panel states.

### Optional coding-agent setup

Plugin installation leaves coding-agent discovery paths empty. All development tooling remains
versioned under [`dev/agent-tools/`](dev/agent-tools/README.md).
Developers who choose to enable repository instructions and skills can run this command before starting their coding agent:

```bash
scripts/setup-agent-tools
```

This creates ignored local `AGENTS.md` and skill pointers for Codex and Claude Code.
It runs no tests or desktop commands. Review the [setup guide](dev/agent-tools/README.md) for details.
