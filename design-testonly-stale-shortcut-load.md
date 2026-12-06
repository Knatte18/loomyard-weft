# Stale allowlist entry internal/shortcutcli.Load in the test-only-code test

`testonly-stale-shortcut-load` · Task · bug, shortcut, gate · running · Friction-Reflect

## Seen (tidy, 2026-12-06)

`lym gate test --gate upkeep` fails in guard tier1:

```
github.com/Knatte18/loomyard/cmd/lym TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
  cmd/lym/testonlycode_linux_test.go:100: stale allowlist entry "internal/shortcutcli.Load" matched nothing; remove it
```

Likely cause: `area-boot-on-lyt` (b3486264d) changed `shortcutcli.Mount` to take a predicate, so `Load` is now reached from a main or is gone.
The fix is to remove the entry from the allowlist in `cmd/lym/testonlycode_linux_test.go`.
