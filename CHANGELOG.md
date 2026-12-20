# Changelog

## 0.1.0

Announcer's first stable release. Requires Claude Code 2.1.328 or newer.

- Automatic command alerts remain available on Sonnet, Opus, and Haiku, including attribution for commands run by subagents.
- Sonnet reports are limited to 60 per rolling hour. Long sessions can resume reporting as earlier reports age out of the window.
- Switching models is silent in Announcer. The main agent's contextual reports remain available on Sonnet.
- Update the plugin, then start a new Claude Code session.

## 0.1.0-alpha.10

Experimental pre-release. Announcer notifications keep their usual layout in the detailed transcript opened with `Ctrl+O`. The `announce` call and its acknowledgement stay hidden, so each notification appears once. Other tools still expand as usual.

## 0.1.0-alpha.9

Experimental pre-release.

- Switching to or from Sonnet uses the standard Announcer warning layout in the terminal. Announcer no longer forces a prompt-cache rewrite when its tool availability changes.
- After switching back to Sonnet, start a new session or run `/compact` if Sonnet reports have not resumed. Automatic alerts remain available across model switches.
- The update also includes the smaller README banner.

## 0.1.0-alpha.8

Experimental. The small symbol before "Announcer" is now `◂))`, made of ordinary characters that fonts on every platform have. What is announced, when, and the reporting instruction are unchanged from alpha.7.

- The symbol in front of each row's header is now `◂))` in the same muted gray, with one space before "Announcer". The previous symbol (a bullhorn) is missing from Apple's fonts, so it showed nothing on iOS, for example in a terminal inside VS Code there.
- The README screenshot shows the new symbol, the nine categories and one row from a subagent's command, whose header names the subagent.
- Announcer now needs Claude Code 2.1.328 or newer and says so in its manifest and README. On older versions it installed and showed as enabled but did not load, so it showed nothing. The README lists what was verified and what was only assumed.
- The new symbol was checked in a real Claude Code session on Windows (read back through a terminal emulator); it has not yet been checked on iOS or macOS.
- An update needs a new Claude Code session; see the README.

## 0.1.0-alpha.7

Experimental. Rows that come from a subagent's commands now say which subagent they belong to. What is announced, when, and the reporting instruction are unchanged from alpha.6.

- When Claude delegates work to a subagent, the rows Announcer shows for that subagent's commands (an install, a deprecation, a failure and its "now succeeds") now carry the subagent's name after the category, for example `Announcer · error · Fix failing test`. Before, they looked exactly like Claude's own and you could not tell whose command it was.
- The name is the short description Claude gave the task, or the agent type if there is none, shortened to 24 characters. A name that holds anything that looks like a secret is not used; the row then says `subagent`. Rows from Claude's own commands look as before.
- To find the name, Announcer reads the session's list of agents once per subagent (only each agent's description and type). It never starts, stops or changes an agent, makes no model call, and sends nothing anywhere.
- Subagents themselves still do not announce on their own; this release only labels the rows shown for their commands.
- Known limitations are listed in the README, including that an update needs a new session.

## 0.1.0-alpha.6

Experimental. Fixes to the rows Announcer shows when a shell command fails or later succeeds, and pictures in the README. The reporting instruction and everything else are unchanged.

- A failed command is named by what it actually ran. Before, in a project where Claude starts every command with `cd <folder> &&`, every failure was labelled with that `cd`, so unrelated commands looked like one command failing and then succeeding.
- A failure row says why when the error output names a reason, for example `npm test` failed (exit 1): 3 tests in the economy module. The reason is shortened and left out if it holds a path or anything that looks like a secret.
- "Now succeeds" appears only when the very same command, with the same flags and arguments, is seen to succeed. A different command in the same project no longer produces a false "now succeeds".
- When one call chains several commands, the row shows what ran, because the exit code does not say which step failed.
- The README now shows what the rows look like, with a legend of the nine categories and their colors.
- Known limitations are listed in the README, including that an update needs a new session.

## 0.1.0-alpha.5

Experimental. Presentation and wording changes; the engine and the rules for what is reported are unchanged.

- The tool's own rows are no longer shown: you see the announcement, not the raw `announce` call, its arguments or its `ok`. Only this tool is affected; every other tool call and Claude's own messages are drawn as before. ctrl+o still shows everything.
- A new look: one compact block per announcement, indented, with the header directly above the message, no blank line inside, a muted bullhorn symbol before the header and the quote bar on every wrapped line. Every category is labelled in the header, progress included.
- Shorter notes: Claude is asked for one short sentence by default (two or three only when needed), leading with the development, without parentheses, file paths or implementation detail. The instruction is slightly shorter than before. In testing, notes averaged 122 characters instead of 168 and none had more than one sentence.
- No change to the 4 percent overhead ceiling. Measured announcement overhead is about 0.6 to 2.8 percent on small Sonnet tasks; in two longer test tasks Claude took more steps with the plugin loaded, which is not established as caused by the plugin (see the README limitations).
- Known limitations are listed in the README, including that an update needs a new session.

## 0.1.0-alpha.4

Experimental. One announcement engine now serves both sources (what Announcer observes and what Claude reports on Sonnet).

- A fact and a report about the same matter become one row; a report that only restates a fact already shown is dropped; nothing is suppressed once something was resolved or corrected, and a pending note is discarded if its matter was resolved before it appeared.
- New report kinds: milestone, warning and error. Reporting instruction revised (v3.1): it asks for a note on what a run of routine steps accomplishes, keeps omissions and warnings apart, names the tool in full, and never lets Claude leave something out of its final answer because it was announced. It is also smaller than before.
- Failures are judged by evidence: verification, build, install, state-changing commands and environment-level errors are reported on the first occurrence, project code once it repeats, and pure inspection or navigation never. Lifecycle and resolution rows are unchanged.
- Overhead ceiling is 4 percent including cold cache and extra tool calls.
- Known limitations are listed in the README.

## 0.1.0-alpha.3

No functional change. README rewritten as the project README (banner, status, install, what to expect, limitations).

## 0.1.0-alpha.2

No functional change. The distribution repository is now `claude-announcer`; install commands in the README use the new name.

## 0.1.0-alpha.1

First alpha.

- Stage A (all models): installs, deprecation and compatibility warnings, failing install/build/test commands and their resolution, with bounded delay and duplicate suppression.
- Unresolved errors are announced when the session ends instead of being lost.
- Stage B (experimental, Sonnet only): display-only `announce` tool for progress, deliberation, decisions and omissions; switched off on Haiku, Opus and other models; follows model switches.
