<p align="center">
  <img src="assets/announcer.webp" alt="Claude Announcer: real-time, concise updates for Claude Code." width="100%">
</p>

**Stay informed while Claude Code works.**

Announcer is a lightweight, text-only plugin for [Claude Code](https://claude.com/claude-code) that surfaces meaningful updates without interrupting your workflow.

- Automatic alerts for dependency changes, warnings, errors and their resolution.
- Additional updates on progress, milestones, decisions and omissions on Sonnet.
- Labeled alerts for subagent commands.
- No network requests, telemetry or independent model API calls.

**Version:** [`0.1.0`](https://github.com/Omer-Arzi/claude-announcer/releases/tag/v0.1.0). English only.

## Installation

Requires **Claude Code 2.1.328 or newer** (`claude --version`) and Git.

```sh
claude plugin marketplace add Omer-Arzi/claude-announcer
claude plugin install announcer@announcer
```

Inside Claude Code, the same commands are available with `/plugin` instead of `claude plugin`. No GitHub credentials are needed.

## What it looks like

<img src="assets/categories.png" alt="Announcer rows for all nine categories (progress, deliberation, decision, environment, milestone, warning, error, omission and resolved), followed by an error row from a subagent&#39;s command, whose header names the subagent: Announcer · error · Fix failing test." width="760">

Announcements use a compact, labeled header and a short message. Colors follow your terminal theme; the labels remain readable without color.

| Category | Color | Meaning | Source |
| --- | --- | --- | --- |
| **progress** | ⚪ default text | Meaningful ongoing work | Sonnet |
| **deliberation** | ⚪ default text | A trade-off being considered | Sonnet |
| **decision** | 🔵 blue | A significant unrequested choice | Sonnet |
| **environment** | 🟣 purple | Package installed or removed | Automatic |
| **milestone** | 🟢 green | Meaningful work completed | Sonnet |
| **warning** | 🟡 yellow | Risk or compatibility issue | Automatic + Sonnet |
| **error** | 🔴 red | Failed or abandoned attempt | Automatic + Sonnet |
| **omission** | 🟠 orange | Requested work left incomplete | Sonnet |
| **resolved** | 🟢 green | Earlier issue resolved or changed | Automatic + Sonnet |

## Features & model support

- **All models:** automatic alerts for notable command results. Routine commands and quickly resolved failures generally stay silent; pending reportable errors can also appear when the session ends.
- **Sonnet only (experimental):** the main agent can send contextual reports through the display-only `announce` tool, including decisions, omissions, warnings, and resolutions. Reporting has no fixed interval. Up to 60 contextual reports are accepted per rolling hour; automatic alerts are unaffected.
- **Subagent command alerts (all models):** when a subagent runs a command that triggers an automatic alert, the header includes its short task name. For example, a failed test can appear as `Announcer · error · Run failing tests`, including on Opus and Haiku.
- **Subagent-authored reports:** independent updates from subagents about findings or progress are experimental and disabled in `0.1.0`.
- **Model switching:** Announcer stays silent when you switch models, and automatic alerts remain active. After switching to Sonnet, start a new conversation or run `/compact` if contextual reports do not resume.

## Compatibility

Windows Terminal was tested on Windows 11 with Claude Code 2.1.334 during preparation for this release. Earlier alpha builds were also checked in a macOS VS Code integrated terminal. Linux, WSL, Claude Desktop and the VS Code extension chat panel are unverified.

Older versions may appear to install successfully but fail to load the hooks. Cloud sessions at claude.ai/code do not inherit locally installed plugins.

## Update & uninstall

To update:

```sh
claude plugin marketplace update announcer
claude plugin update announcer@announcer
```

**Quit and restart Claude Code after updating.** `/reload-plugins` alone may leave old instructions or tools cached.

To uninstall:

```sh
claude plugin uninstall announcer@announcer
claude plugin marketplace remove announcer
```

To pin a release, use `claude plugin marketplace add Omer-Arzi/claude-announcer#v0.1.0`. Updates move forward only.

## Known limitations

- **Coverage:** Duplicate suppression and failure detection are heuristic. Occasional repeated or missed alerts are possible. Sonnet's progress reporting is inconsistent, particularly on shorter tasks.
- **Overhead:** Target: at most 4% total effective token overhead, including cold cache and additional tool calls, not a guaranteed runtime cap. Measured announcement overhead was around 0.6–2.8% on small Sonnet tasks; about one in four announcements added a model step. In two of nine longer test scenarios, Claude took 10–20% more steps; causation is unknown.
- **Display:** Announcements are not saved as transcript messages. In the terminal, `Ctrl+O` keeps the formatted notification visible while hiding its own tool call and acknowledgment.
- **Privacy and trust:** Announcer observes execution without blocking or changing commands or permissions. Subagent labels use only task descriptions and agent types. This repository ships the minified bundle; development source is private. The plugin runs locally with Claude Code privileges.

See the [changelog](CHANGELOG.md) for release details.

## License

[MIT](LICENSE)
