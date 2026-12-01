# gatecli tests exceed the 4 GB gate memory cap

`gatecli-tier1-memory-cap` · Note · bug, gate

## Seen (2026-12-01)

The memory guard killed `internal/gatecli`'s test binary in hub gate runs of seven worktrees today, at 13s or so into tier1 or tier2, with no test failed:
farm-tier-run 9626 MB and 5009 MB, fabric-core-records-guards 4980, farm-chooser 4889, farm-runner-namespaces 4488, dobby-tick-judges-all-runs 4285, claude-numbered-accounts 4195; the cap was `gate.memory_quit_mb` 4096.
Run alone, `lym gate test --tier 2 ./internal/gatecli` passes in about 50s.
The orch raised `gate.memory_quit_mb` to 6144 in the hub's `gate.yaml` the same day to unblock landings.

## Idea

Find what in `internal/gatecli`'s tests holds that much memory (farm rigs, built binaries, parallel subtests), and cut it or split the package so its tiers stay under 4096 MB; then lower the cap again.
