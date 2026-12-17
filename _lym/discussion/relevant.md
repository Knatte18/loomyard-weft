# Relevant files

- `internal/loomcli/builderbudget_test.go` `TestLoomcliTests_StayWithinTheBuilderCallCap` — the builder call-site cap G lowers
- `internal/loomcli/runshub_helper_test.go` — the runs hub template registrations task A keeps as a shape
- `internal/loomcli/smoke_helpers_test.go` — the driver hub templates of the tier2 tests
- `internal/loomcli/finalize_queue_integration_test.go` — the queue hub template and the run-alone flow task B cuts
- `internal/loomcli/landingdeps.go` — landing seams reading refs through go-git and ancestry through git
- `internal/loomcli/finalizeguard.go` — goto guard refusals that move into loomcore
- `internal/loomcli/settledguard.go` — settled guard refusals that move into loomcore
- `internal/loomcore/doc.go` — the core's contract: plain facts in, result out, no I/O
- `internal/gitrepo/ancestry.go` `IsAncestor`, `MergeBase`, `CommitsNotIn` — which ancestry reads run git and which go-git
- `cmd/lym/gitrepoboundary_test.go` — the pinned list of git-bound gitrepo methods
- `cmd/lym/filelength_test.go` — the file-length ratchet entries of loomcli's long files
- `pattern/PATTERN-fabric-core.md` — the fabric restructure model the loom core follows
- `pattern/PATTERN-leaf-packages.md` — loomcore's import rule
- `pattern/PATTERN-test-stand-ins.md` — no recording or replay of git or a hub
- `pattern/PATTERN-gitrepo-client-boundary.md` — why history walks stay git processes
- `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` — per-test git counts and which loomcli cases landingshed already holds
