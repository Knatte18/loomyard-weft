# Run the whole-repository guards in the writer's gate keys

`writer-gate-runs-guards` · Task · enhancement, gate, darn, landing

Depends on: [`finalize-narrow-tiers`](design-finalize-narrow-tiers.md)

From `docs/research/run-time-savings-study.md`, rank 1.

In the week of 2026-12-05 to 2026-12-11, 79 of 334 landed darn runs had Finalize tier 2 failures only in `cmd/lym` and `internal/pattern`, and 99 had one there.
The most frequent: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (67 runs), `TestCLIForm_EveryCommand` (21), `TestOverview_RealFilePassesCheck` (15).
The repository-wide guards carry `//lym:only parent-align finalize` (for example `cmd/lym/filelength_test.go:106`), and the `darn-write` and `code-burler-fix` keys run scope `own`, so neither package runs before Finalize unless the diff changes it.
Each such failure costs a landing fixer session (median 359 s), a fix review and a second whole-tree call (median 181 s), about 9.5 minutes.

Change: let the `darn-write` and `code-burler-fix` keys run the `cmd/lym` and `internal/pattern` guard tests whatever the diff: name both keys in the guards' `//lym:only` markers, and have those keys' guard steps reach the two packages under scope `own`.
The guards cost about 9 s a call at 2.75 writer-key calls a run; net saving about 1.8 minutes a run.
Size: small.
