```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, output, record shape or behaviour the diff changes, I looked for what else reads or describes it and whether the diff leaves any of it wrong.

**Per change: what reads it, and whether it is covered**

- **`runpusher.Run` now returns `(declined string, err error)`.** Callers: `loomcli/pusher.go` (updated) and `parentpush_integration_test.go` (two sites, updated). Its doc in `runpusher/doc.go` is updated. Covered.
- **`Deps.Conditions` now returns a reason string, and `PauseCovers` is renamed `PauseHolds`.** Readers: `run.go`, `run_test.go`, `newdeps_conditions_integration_test.go`, `loomcli/pusher_test.go`. All updated; my grep finds no leftover `pauseCovers` / `PauseCovers` in non-test Go or md files. Covered.
- **Starter `pauseCovers` becomes `pause`, and `readPause` returns `pauseState`.** `start.go`, `start_test.go` and `seams_test.go` are updated. Covered.
- **A run pause no longer holds a pair's pusher; only a hub pause, a Bolt hold or a recorded check stop does.**
  - Described correctly in: `runpusher/doc.go`, the `Start` and `NewDeps` docs, the pusher verb Long text, `loomcli/doc.go` and `pattern/PATTERN-owner-machine.md`.
  - `fabricengine/spawn.go:91` ("the pusher judges its own pause") is still accurate.
  - Dobby starts (`battencli/dobbyreads.go:484`) and the commit and resume starts (`loomcli/wiring.go:231`, `battencli/commitstatus.go:174`, `battencli/arm.go:826`) go through `Start` and pick up the new rule. Covered.
  - The resume docs in `tendercli/cli.go:281` and `tenderengine/doc.go:41-42` still say "a lift also spawns what a pause held back: the background pusher of each pair". After the change, a run pause holds back a pair's pusher only after a check stop. The spawn on lift is still right, so the wording is only loose. Not raised (NIT at most).
- **The pusher's pre-push check now runs under a run pause (`newPusherPrePushCheck`), and `pause` skips a run already covered.** The commit path (`newPrePushCheck`) still skips under a pause, and its doc says so. `prepush_skip_integration_test.go` is updated. The `prePushCheck.skip` field comment (prepush.go:38, "or a pause covers the run") and the `skipsCheck` doc now describe only the commit's check, not the pusher's. Minor; see finding 2.
- **`pushledger.Entry` gains `declined`, `check_stop` and `last_failure`, all `omitempty`.**
  - Readers: the summary (`pushsummary.go`, updated) and the start and run writers.
  - Older binaries decode JSON tolerantly, so an older binary ignores the new keys. It drops them on a rewrite, which loses only the advisory reason.
  - `pushledger` has no doc file to update. Covered.
- **The summary's owed lines change from "owed Nm" to "owed since &lt;time&gt; (Nm)", and its closing sentence is now conditional.**
  - Only the dobby's notice and its test read this text (my grep for "retries by itself" and "owed …m" finds only `pushsummary.go` and `dobbyengine/doc.go`, both updated).
  - No stencil or contract quotes the line. Covered.
- **The pusher verb prints a `declined` field.** The only test that reads it is `pusher_integration_test.go` (updated); the only other consumer is the human reading the output. Covered.
- **New shell-guard row `amend`.**
  - Covered in: `claudeengine` settings test and golden (every input, exactly one entry, Prepare's deny counts, notice sentence) and the `rows_integration_test` deny and allow rows.
  - `codexengine` renders rows generically (my grep found no row name hard-coded outside `shellguard` and `claudeengine`).
  - No stencil, spec or contract tells an agent to run `git commit --amend`. The only `--amend` text near it is `--amends-plan`, which the word-end anchor and the required `git … commit` prefix keep the pattern from matching. So PATTERN-refusal-way-forward is met.
  - The shellguard doc enumerates no rows. Covered.
- **The heredoc patterns move to `heredoc.go`, and `rows.go`'s ratchet drops 1039 → 1003.** `wc -l internal/shellguard/rows.go` gives 1003, so the `filelength_test.go` entry matches, and the ratchet was tightened, not loosened. Covered.
- **PATTERN changes.**
  - `pattern/PATTERN-owner-machine.md` background is updated; its one-line `PATTERN.md` entry ("a loom pusher reconciles first") still holds.
  - The directive declares no PATTERN changes, so there is nothing to land.
  - No other `pattern/` background file describes a run pause stopping the pusher (my grep found none).
- **Commit messages.**
  - d45655d carries `Root-Cause:` naming the pause-read defect, which the diff fixes in `readPause` and `pairHeld`.
  - f923ba4's "ratchet drops to 1003" matches the file.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers are needed.
  - 7528c76 and 8df7dc4 are subject-only, which is fine.

**Findings**

1. **LOW, consistency** — `internal/tendercli/cli.go:281` and `internal/tenderengine/doc.go:41-42`. The resume help and doc still say a lift spawns "what a pause held back: the background pusher of each pair the lifted entries covered". Since the change, a run pause holds back that pusher only after its pre-push check stopped it, so the reason they give is out of date (the spawn itself is still right). Evidence: `tendercli/cli.go:281-284`; `tenderengine/doc.go:41-42`; the new rule in `runpusher/doc.go:17-20`.
2. **NIT, consistency** — `internal/loomcli/prepush.go:38` (`prePushCheck.skip` field comment) and the `skipsCheck` doc at prepush.go:111-114. Both say the check is skipped when "a pause covers the run". The pusher's check, built by `newPusherPrePushCheck`, now never skips on a pause, so the field doc covers only the commit's check. Evidence: prepush.go:38, :61-63, :111-114.

No other member of the affected set is left wrong.

**Tool calls**

1. grep for docs still saying a run pause stops the pusher: the manifest had no repo-wide search for that wording.
2. grep for other pusher and pause descriptions, and for consumers of the summary's wording: to find readers outside the diff.
3. `fabricengine/spawn.go` gate comment, stencils on pause and push, the engine list: to check for describing text and for codex row rendering.
4. grep for `--amend` in stencils, specs and code: to check the deny refuses no step an instruction names (PATTERN-refusal-way-forward).
5. `wc` of `rows.go`, `tenderengine/doc.go` lift text, `pushledger` doc: to check the ratchet figure and the remaining pause and pusher doc.

I created no throwaway repositories.
