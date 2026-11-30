# Bound the dropped-entry check's walk of the records history

`record-history-check-cpu` · Task · enhancement, loom

Depends on: [`split-loomcli-tests`](design-split-loomcli-tests.md)

The check that a decision record dropped no entry (`recordHistory`, `internal/loomcli/projectrecord.go`) walks the records branch's history in-process through go-git, twice.
`lym loom validate-discussion` took 37.6 s of wall and 44.6 CPU-s on 13 156 commits; the discussion rows, Darn-Write's guard and `lym loom decision add` run the same check.

Fix idea: bound both walks at the run's first records commit, or ask `git` (`git log -- <path>` took 0.14 s).

Evidence: `docs/research/hub-services-cpu-profile.md`.
