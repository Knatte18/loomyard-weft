# Card 2 — drift-rig

**Create:**
- `internal/driftengine/capturerig_test.go`

**Edit:**
- `internal/driftengine#newBaselineFixture`
- `internal/driftengine#baselineFixture`
- `internal/driftengine#newCheckFixture`
- `internal/driftengine#checkFixture`
- `internal/driftengine#newExpectFixture`
- `internal/driftengine#expectFixture`
- `internal/driftengine#newJudgeFixture`
- `internal/driftengine#judgeFixture`
- `internal/driftengine#recordTestAsk`
- `internal/driftengine#withKey`
- `internal/driftengine#withKeys`
- `internal/driftengine#templateConfig`
- `internal/driftengine#expectationBaseline`
- `internal/driftengine#newVerifyFixture`
- `internal/driftengine#verifyFixture`
- `internal/driftengine#newRecaptureFixture`
- `internal/driftengine#newSpawnFixture`
- `internal/driftengine#sealDeps`
- `internal/driftengine#writeCaptureTree`
- `internal/driftengine#writeTree`
- `internal/driftengine#writeTestFile`
- `internal/driftengine#writeTestFileAt`
- `internal/driftengine#removeTestFile`
- `internal/driftengine#writeExpectFile`
- `internal/driftengine#readFileString`
- `internal/driftengine#writeFileString`
- `internal/driftengine#seedBaseline`
- `internal/driftengine#seedDriftConfig`
- `internal/driftengine#seedLocalDrift`
- `internal/driftengine#writeQueuedWait`
- `internal/driftengine#writeRunning`
- `internal/driftengine#writeVerdictRecords`
- `internal/driftengine#requireOneRecordsCommit`
- `internal/driftengine#requireRecordsCommits`
- `internal/driftengine#readFile`
- `internal/driftengine#slotFree`
- `internal/driftengine#eventually`
- `internal/driftengine#newCaptureFixture`
- `internal/driftengine#newCompareFixture`
- `internal/driftengine#holdLock`

**Uses:**
- `internal/driftengine#newCommitStore`
- `internal/driftengine#commitStore`

**Intent:**
Make `internal/driftengine`'s rig one file set per tier (D3), ahead of the package's rule, flow and cut cards.

- First, before any card changes the package's tests, run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/driftengine -out .scratch/test-redundancy-test-cut-cli-misc.md` from the repository root, the overview's `## Shared Decisions` command.
  This is the package's before-cut report: cards 4 and 6 delete tests before the cut card runs, so the report is taken here, while every test still stands.
  Its stderr line `redundancy: github.com/Knatte18/loomyard/internal/driftengine (<n> tests)` and its candidate list are the evidence the package's deletions rest on; the file is not committed.
  When the command fails or is refused, the card names the failure in its report, and the package's deletions go by D5's criteria alone.
- `internal/driftengine/commitstore_test.go` becomes the `tier0` rig: it keeps `commitStore` and `newCommitStore`, and takes every per-verb fixture over that store and every tree writer, reader and config seeder the `tier0` files declare, the members listed above from `newBaselineFixture` to `requireRecordsCommits`.
  A fixture type moves with its methods (`baselineFixture`, `checkFixture`, `expectFixture`, `verifyFixture` and `judgeFixture` with `recordTestAsk`), and `sealDeps` with the plain `seedBaseline` of `seal_test.go`.
  The file stays `untagged`: it holds no test function.
- `internal/driftengine/capturerig_test.go` is the rig of the spawning tests, support only and `untagged`.
  It carries the `//go:build !windows` line its two users carry.
  It takes `readFile`, `slotFree`, `eventually`, `newCaptureFixture`, `newCompareFixture` and `holdLock` from `capture_test.go` and `compare_test.go`.
  Its build constraint is the one of every file using its helpers, no narrower (D3).
- A move changes no name and no body, so no caller changes.
  The near-duplicates the exploration found, `writeTree` and `writeCaptureTree`, `writeTestFile`, `writeExpectFile` and `writeFileString`, `readFile` and `readFileString`, `requireOneRecordsCommit` and `requireRecordsCommits`, and `seedLocalDrift` with `reinterpret_test.go`'s `writeLocalDrift`, now sit side by side; card 7 folds each pair into one once its deletions leave their callers.
  `reinterpret_test.go` is the external package `driftengine_test` and cannot reach the rig, so `writeLocalDrift` stays there.
- After the card, `lym quarry glyphs --text internal/driftengine` lists no fixture constructor or tree writer in a `*_test.go` file outside the two rig files, bar `writeLocalDrift`.

Bound: the rig adds no new kind of stand-in; the commit store stays the one store fake (D3).
No test is added or removed, so the `tier0` run time does not change.

**ImpactSummary:** Test-only: about thirty-five helpers move between `internal/driftengine` `_test.go` files, names and bodies unchanged, so no caller or production file changes.
