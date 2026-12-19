# Relevant files

- `internal/reedengine/doc.go` — cites the three contract tests that D5 keeps, and the wire behaviours they pin
- `internal/reedengine/lock.go` `Outside`, `NewOver` — the seam a recorded tmux enters the engine through
- `internal/testkit/tmuxrec/tmuxrec.go` — the recorded tmux stand-in and its replay and contract tiers
- `cmd/lym/tiersleep_test.go` — exempts `barpush_test.go` by path
- `cmd/lym/cwdmutation_test.go` — lists `cli_integration_test.go` in an allowlist and a watch line
- `pattern/PATTERN-test-speed.md` — tier, purity, baseline and cost-report rules the cut must obey
- `pattern/PATTERN-test-isolation.md` — tmux key registration, PackageServer use and the hubforge rules for the rigs
- `pattern/PATTERN-test-stand-ins.md` — the rule on fakeTmux as a standing fake and tmuxrec as the recorded stand-in
- `pattern/PATTERN-reed-panes.md` — the paste and interrupt rules whose pinning tests live outside reed
- `docs/research/no-fake-other-modules.md` — notes reed's tmux seam and that a real reed is tier2
