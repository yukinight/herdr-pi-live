# herdr-pi-live

A small [Pi](https://pi.dev) extension for [Herdr App and Herdr TUI](https://herdr.dev)
that keeps the terminal status at `working` while Pi’s **background subagents**
or workflows are still running.

[Pi package gallery](https://pi.dev/packages/herdr-pi-live)

## The problem

Herdr recognizes pi through its own integration (`herdr-agent-state.ts`, Herdr
integration v9). That integration derives the pane status from the root pi
session only:

- `agent_start` → `working`
- `agent_settled` → `idle`

Background subagents started through `@tintinweb/pi-subagents` are separate
agent runs inside the same pi process. The spawning tool call returns
immediately, the turn settles, and the pane is reported as `idle` while those
agents keep working. In Herdr App, Pi’s native reporter likewise marks the root
turn as `done` while its background work can continue.

Herdr's own agent guide documents the same limitation for
other agents: *"can be idle while background tasks or subagents keep running,
so a settled-state wait is not proof those jobs have finished"*.

Consequences: a misleading sidebar/badge, `herdr agent wait <pane-id> --until idle`
returning early, completion notifications firing too soon, and a pane that looks
free while it is not.

## What it does

It reports `working` while the root session, a background subagent, or a workflow
is active. When `herdr:blocked` signals an approval is pending, it reports
`blocked` with the approval label. After all work settles, Herdr TUI receives
`idle` and Herdr App shows Pi’s native status, such as `done`.

## Install

Requirements:

- Herdr App with its bundled herdr-core (`hc`), or Herdr TUI 0.9.x with its Pi
  integration installed (`herdr integration install pi`).
- An interactive Pi session inside Herdr. For Herdr App, use Pi with OSC 7501
  support (Pi 1.1 or newer). The extension detects the terminal automatically.
- `@tintinweb/pi-subagents` provides `subagents:*` events for background work.

From npm:

```bash
pi install npm:herdr-pi-live
```

From git:

```bash
pi install git:github.com/yukinight/herdr-pi-live
```

Manual — copy `herdr-live.ts` into pi's global extension directory and restart
pi (or `/reload`):

| Platform | Path |
| --- | --- |
| Windows | `%USERPROFILE%\.pi\agent\extensions\herdr-live.ts` |
| macOS / Linux | `~/.pi/agent/extensions/herdr-live.ts` |

The file name does not matter to pi's extension discovery, but it must not
replace Herdr's own `herdr-agent-state.ts` — that one is rewritten by
`herdr update` and `herdr integration install pi`, so this extension lives
*beside* it.

## How it works

- Two id sets: agents (`subagents:started` / `completed` / `failed`) and
  workflows (`subagents:workflow_started` / `workflow_settled`).
- `subagents:created` is deliberately ignored: it is re-announced for resumed or
  already finished agents, so counting it would leave ids that never complete.
- In Herdr App, the extension combines background work with Pi’s native
  OSC 7501 status before it reaches the terminal. Native dialogs still show as
  `blocked`, and Pi’s native outcome returns when background work finishes.
- In Herdr TUI, session and state reports share an increasing sequence for
  `herdr:pi`. Once the extension reports, its sequence supersedes the built-in
  integration and it continues reporting every state transition.
- On Herdr TUI session start, the extension sends the path or ID before
  reporting state so Herdr can associate updates with the right session after
  `/new` or `/resume`.
- After a pane has switched pi sessions (`/new`, `/resume`), Herdr 0.9.5 stops
  ordering `herdr:pi` reports by `seq`, so the built-in integration's `idle` on
  turn settle can land after ours. When background work is still running, the
  extension reports again 2.5s after the turn settles.

## Verify

```bash
# Herdr App / herdr-core
hc get <terminal-id>

# Herdr TUI
herdr api snapshot

# Or block until the pane is really idle
herdr agent wait <pane-id> --until idle
```

Watch the terminal after the root turn settles. In Herdr App, `status.state`
stays `working` until the last background agent or workflow finishes. In Herdr
TUI, `agent_status` stays `working` and then returns to `idle`. Run `npm test`
for the lifecycle regression tests.

## Limitations

- Agents that started before this extension was loaded are unknown, so their
  completion events are ignored. Reload while no background agent is running.
- Agents held in pi-subagents' queue (`maxConcurrent`) count once they start.
  The pane can briefly show `idle` between queued agents.
- On Herdr TUI, the extension survives `herdr update`.

## Uninstall

```bash
pi remove npm:herdr-pi-live   # or git:github.com/yukinight/herdr-pi-live
```

or delete `herdr-live.ts` from the extension directory and restart pi.

## License

MIT
