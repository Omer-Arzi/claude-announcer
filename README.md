<p align="center">
  <img src="assets/announcer.png" alt="Claude Announcer: real-time, concise updates for Claude Code." width="100%">
</p>

A passive, text-only plugin for [Claude Code](https://claude.com/claude-code), built on its function-hooks ("Mods") API. It shows short one-line announcements of notable events (installs, warnings, errors, and on Sonnet decisions and omissions) without changing the session.

**Status:** experimental alpha (`0.1.0-alpha.5`). English only.

- Passive: never rewrites, blocks or delays events
- No extra model calls
- No network or telemetry
- Token overhead is measured and capped at 4 percent, cold cache and extra tool calls included (announcements themselves cost about 0.6 to 2.8 percent on small Sonnet tasks; see the limitations for extra steps)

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

Inside a session: `/plugin marketplace add Omer-Arzi/claude-announcer` and `/plugin install announcer@announcer`. Releases are tagged; to pin one, add `Omer-Arzi/claude-announcer#v0.1.0-alpha.5`. Updates only move forward, so a rollback is published as a new, higher version.

## What to expect

- **Every model:** a muted, labelled row for a package installed, a deprecation or compatibility warning, a failing install, build or test, and a correction when one resolves. An error still unresolved when the session ends is announced then; a failure that is quickly retried stays silent. Routine commands stay silent and what Claude already said is not repeated.
- **Sonnet only (experimental):** Claude may also announce progress, a trade-off, a significant decision or something it leaves out, through a display-only `announce` tool. Haiku, Opus and other models do not get it.

## Limitations

- Only the built bundle is published here; the development source is kept in a separate private repository. This is locally executed code. The bundle is minified, which makes it compact, not secret: minification does not prevent copying or reverse engineering, and it runs with your Claude Code privileges.
- Paraphrases can slip past duplicate detection, so a row may repeat what Claude just said or what a runtime row already showed.
- Claude (Sonnet) reports discoveries, choices and omissions well but rarely announces ordinary progress on tasks of a few minutes; whether it does on long missions is not yet known.
- In some longer test tasks Claude took a few more steps with the plugin loaded than without (about 10 to 20 percent more in two of nine scenarios, none of them caused by an announcement call); whether this is the plugin or chance is not established and is being measured in real use.
- Some announcements cost an extra model step (about 1 in 4 calls on small tasks in testing); this counts against the 4 percent ceiling and is being measured in real use.
- Failure reporting is judged from the kind of command and error, not from consequences: a failed git commit is shown on its first occurrence, next to Claude's own explanation, and a failing project script is shown once it repeats.
- Announcements are drawn by the interface and are not kept in the session transcript.
- After an update, reloading plugins in a running session leaves the session with a mix of old and new: the old instruction text, with the new tool definition once the model is switched. Start a new session (or run /clear) to get everything new. Compaction applies it too (documented, not tested).
- Alpha: expect rough edges.

## License

[MIT](LICENSE)
