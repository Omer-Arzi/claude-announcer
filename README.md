# Announcer (alpha 0.1.0-alpha.1)

Short, passive notes about what Claude Code is doing: installs, warnings, errors and, on Sonnet, decisions and omissions Claude chooses to report. Text only. It observes; it never changes what Claude does, never asks for permission, and sends nothing anywhere.

## Install

This repository is private: Claude Code needs git access to it (for example `gh auth login`).

```
claude plugin marketplace add Omer-Arzi/announcer-release
claude plugin install announcer@announcer
```

In a session: `/plugin marketplace add Omer-Arzi/announcer-release` then `/plugin install announcer@announcer`.

## Update, uninstall

```
claude plugin marketplace update announcer
claude plugin update announcer@announcer
claude plugin uninstall announcer@announcer
claude plugin marketplace remove announcer
```

Restart Claude Code after installing or updating. To go back to an earlier build, see the repository tags; the maintainers re-release the earlier build under a higher version, because updates only move forward.

## What to expect

- **Every model:** a muted, labelled row for notable events: a package installed, a deprecation or compatibility warning, a failing install, build or test, and a correction when one resolves. Routine commands stay silent, and what Claude already said is not repeated.
- **Sonnet only (experimental):** Claude may also announce progress, a trade-off, a significant decision or something it leaves out, through a display-only `announce` tool. On other models this part is switched off.
- Measured overhead of the experimental part: about 0.6 to 2.9 percent of a session's usage.
- English only for now.

## Limitations

- This is locally executed code. The bundle is minified, which makes it compact, not secret: minification does not prevent copying or reverse engineering, and it runs with your Claude Code privileges.
- Paraphrases can slip past duplicate detection, so a row may repeat what Claude just said.
- A failure that is still unresolved when a session ends is announced at the end; a failure that is quickly retried stays silent.
- Alpha: expect rough edges. Report them to the maintainers.

MIT licensed (see `LICENSE`).
