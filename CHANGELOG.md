# Changelog

## 0.1.0-alpha.3

No functional change. README rewritten as the project README (banner, status, install, what to expect, limitations).

## 0.1.0-alpha.2

No functional change. The distribution repository is now `claude-announcer`; install commands in the README use the new name.

## 0.1.0-alpha.1

First alpha.

- Stage A (all models): installs, deprecation and compatibility warnings, failing install/build/test commands and their resolution, with bounded delay and duplicate suppression.
- Unresolved errors are announced when the session ends instead of being lost.
- Stage B (experimental, Sonnet only): display-only `announce` tool for progress, deliberation, decisions and omissions; switched off on Haiku, Opus and other models; follows model switches.
