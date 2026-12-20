<p align="center">
  <img src="assets/announcer.webp" alt="Claude Announcer: real-time, concise updates for Claude Code." width="100%">
</p>

A passive, text-only plugin for [Claude Code](https://claude.com/claude-code), built on its function-hooks ("Mods") API. It shows short one-line announcements of notable events (installs, warnings, errors, and on Sonnet decisions and omissions) without changing the session.

**Status:** experimental alpha (`0.1.0-alpha.10`). English only.

- Passive: never rewrites, blocks or delays events
- No extra model calls
- No network or telemetry
- Token overhead is measured and capped at 4 percent, cold cache and extra tool calls included (announcements themselves cost about 0.6 to 2.8 percent on small Sonnet tasks; see the limitations for extra steps)

## What it looks like

Each announcement is a compact block: a muted header (`◂)) Announcer · <category>`, where `◂))` is a small sound-wave symbol in the same gray), a quote bar and one short sentence in the category's color. The label is always written out, so color is never the only signal.

When the row comes from a command run by a subagent (a task Claude delegated through the Agent tool), the header also names it, for example `◂)) Announcer · error · Fix failing test`: the short description Claude gave the task, or the agent type, shortened to 24 characters (`subagent` when no usable name is known). Rows from Claude's own commands carry no name.

<img src="assets/categories.png" alt="Announcer rows for all nine categories (progress, deliberation, decision, environment, milestone, warning, error, omission and resolved), followed by an error row from a subagent&#39;s command, whose header names the subagent: Announcer · error · Fix failing test." width="760">

| Category | Color | Meaning | Reported by |
| --- | --- | --- | --- |
| **progress** | ⚪ default text | What the work is accomplishing | Claude (Sonnet only) |
| **deliberation** | ⚪ default text | A trade-off Claude is weighing | Claude (Sonnet only) |
| **decision** | 🔵 blue | A significant choice Claude made unasked | Claude (Sonnet only) |
| **environment** | 🟣 purple | A package installed or removed | The plugin, on every model |
| **milestone** | 🟢 green | A meaningful part of the work is done | Claude (Sonnet only) |
| **warning** | 🟡 yellow | A risk or limitation, such as a deprecated or incompatible dependency | The plugin, and Claude on Sonnet |
| **error** | 🔴 red | An attempt that failed or was abandoned | The plugin, and Claude on Sonnet |
| **omission** | 🟠 orange | A requested item that is skipped or left incomplete | Claude (Sonnet only) |
| **resolved** | 🟢 green | An earlier warning or error has changed | The plugin, and Claude on Sonnet |

Colors come from your terminal theme, so the exact shades vary; in a terminal without color the labels still tell the categories apart.

## Requirements

**Claude Code 2.1.328 or newer.** Check with `claude --version`.

| | Versions and platforms |
| --- | --- |
| **Verified** | Windows 11 (x64). 2.1.328 loads the plugin and runs its hooks. 2.1.334 is the version Announcer is developed and tested on. A clean install from this repository works on both. |
| **Verified not to work** | 2.1.327 and older. The plugin installs and shows as enabled, but Claude Code does not load its hooks module (it logs an error in the debug log), so nothing is shown. Seen directly on 2.1.299; the plugin was also rejected by `claude plugin validate` on 2.1.293, 2.1.310, 2.1.321, 2.1.326 and 2.1.327. |
| **Not tested (assumed)** | 2.1.329 to 2.1.333 (they accept the plugin in validation only) and versions newer than 2.1.334. macOS, Linux, WSL, Claude Desktop and the VS Code extension panel: the same requirement is assumed to hold there, but none of them was tested. |

The plugin manifest declares this range. Claude Code 2.1.323 and newer read it: on 2.1.326 the published plugin was refused with `needs Claude Code >=2.1.328, this is 2.1.326` (observed). Installing from a local folder skips that check. Older versions ignore the range (2.1.299 installs the plugin, which then does not load), so check your version yourself.

## Installation

This repository is public: no account or token is needed to install. Claude Code and git must be installed.

```sh
claude plugin marketplace add Omer-Arzi/claude-announcer
claude plugin install announcer@announcer

# update, then QUIT and start Claude Code again (a new session): /reload-plugins is not enough
claude plugin marketplace update announcer
claude plugin update announcer@announcer

# uninstall
claude plugin uninstall announcer@announcer
claude plugin marketplace remove announcer
```

Inside a session: `/plugin marketplace add Omer-Arzi/claude-announcer` and `/plugin install announcer@announcer`. Releases are tagged; to pin one, add `Omer-Arzi/claude-announcer#v0.1.0-alpha.10`. Updates only move forward, so a rollback is published as a new, higher version.

## What to expect

- **Every model:** a muted, labelled row for a package installed, a deprecation or compatibility warning, a failing install, build or test, and a correction when one resolves. An error still unresolved when the session ends is announced then; a failure that is quickly retried stays silent. Routine commands stay silent and what Claude already said is not repeated.
- **Subagents:** the same rows appear for a subagent's own commands, named as described above. Subagents do not announce on their own.
- **Sonnet only (experimental):** Claude may also announce progress, a trade-off, a significant decision or something it leaves out, through a display-only `announce` tool. Only Sonnet can use it. After a switch, the previous tool list can stay visible until compaction or a new conversation.

## Limitations

- Only the built bundle is published here; the development source is kept in a separate private repository. This is locally executed code. The bundle is minified, which makes it compact, not secret: minification does not prevent copying or reverse engineering, and it runs with your Claude Code privileges.
- Paraphrases can slip past duplicate detection, so a row may repeat what Claude just said or what a runtime row already showed.
- Claude (Sonnet) reports discoveries, choices and omissions well but rarely announces ordinary progress on tasks of a few minutes; whether it does on long missions is not yet known.
- In some longer test tasks Claude took a few more steps with the plugin loaded than without (about 10 to 20 percent more in two of nine scenarios, none of them caused by an announcement call); whether this is the plugin or chance is not established and is being measured in real use.
- Some announcements cost an extra model step (about 1 in 4 calls on small tasks in testing); this counts against the 4 percent ceiling and is being measured in real use.
- Failure reporting is judged from the kind of command and error, not from consequences: a failed git commit is shown on its first occurrence, next to Claude's own explanation, and a failing project script is shown once it repeats.
- Announcements are drawn by the interface and are not kept in the session transcript. In the terminal, `Ctrl+O` keeps the formatted announcement visible and hides its tool call and acknowledgement.
- To name a subagent, Announcer reads the session's list of agents once per subagent, only each agent's description and type; it never starts, stops or changes an agent.
- After an update, reloading plugins in a running session leaves the session with a mix of old and new: cached instructions or tools may still reflect the previous version. Start a new session (or run /clear) to get everything new. Compaction applies it too (documented, not tested).
- The model-switch warning is designed for a local Claude Code terminal. The browser at claude.ai/code does not inherit plugins from your local installation.
- Alpha: expect rough edges.

## License

[MIT](LICENSE)
