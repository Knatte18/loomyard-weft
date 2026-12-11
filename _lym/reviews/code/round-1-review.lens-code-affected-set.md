```yaml
lens: code-affected-set
outcome: reported
```

**Task:** review the code-affected-set lens. That means everything outside the diff's lines that calls, reads, asserts or describes the behaviour the diff changes.

**Affected set, per change**

1. **`Await` retries a failed poll up to `pollFailureLimit` and ignores the deadline while polls fail** (`internal/gatefixer/await.go:104-126`).
   - Production callers:
     - `rowWrap.wait` (`internal/gatefixer/rowgate.go:332-349`): covered. Its doc says a fixer whose engine or events can no longer be read never blocks the visit. That still holds, because the visit is now ended by the failure limit.
     - `weaverengine.awaitFixer` (`internal/weaverengine/run.go:906-917`): covered. It still returns the error.
     - `gatecli.awaitFixer` (`internal/gatecli/detachfixer.go:52-67`): see finding F1 below. It is reached from `settleLiveFixer` and `fixAndRerun`.
     - `websterengine.awaitFixerStrand` (`internal/websterengine/verifyfixer.go:134-145`), through `FixVerifyAwait` and `FixPlanAwait`, called from `internal/webstercli/fixverify.go:187` and `fixplan.go:151`: see F1, which covers the `--wait` budget.
   - Interface doc `gatefixer.Fixer.Await` (`internal/gatefixer/fixer.go:15`): it says only "blocks up to wait". That is now inexact by up to four ticks. It belongs to the same gap as F1.
   - Package doc `internal/gatefixer/doc.go:34-35`: updated in the diff. Covered.
   - Slice constants that state how long one wait blocks: `awaitSlice` (`internal/gatefixer/rowgate.go:18`), `fixerWaitSlice` (`internal/weaverengine/run.go:49`) and `fixerWaitSlice` (`internal/gatecli/detachfixer.go:34`). These are F1.
   - Tests that drive the real `Await` into a poll error: only the new `pollFailureRows`. The `errorRows` in `await_test.go:354-377` fail before the loop, so they are unaffected. Covered.
   - Tests of the callers use fakes and never reach the real loop: `fakeFixer` (`rowgate_test.go:60`), `run_fixture_test.go:487`, `fakeCardFixer` (`cardfixer_test.go:136`). Unaffected.
   - `TestFixVerifyAwait` (`internal/websterengine/verifyfixer_test.go:304`) has no error row and runs on `recoverFakeClock`. Unaffected, and no test sleeps on a real clock.
   - Docs: no doc under `docs/` or `pattern/`, and no stencil, describes `Await`'s error path. Searched; none found.
   - PATTERN rules:
     - `PATTERN-daemon-wakeups`: `Await` is a bounded wait with the 1s `pollTick` floor, and the new sleep reuses `pollTick`. Compliant.
     - `PATTERN-test-speed`: the new rows sit in the existing tier-0 `TestAwait`. Compliant.
     - No declared PATTERN changes, so nothing is owed under "Declared PATTERN changes landed".
   - Commit message: it has no `Pattern-Departure:` trailer and none is needed. The `Root-Cause:` trailer names the defect the diff removes: the loop returned the first `classify` error with no retry.

2. **A new `logger.Warn` line for each failed poll.** It is read only by the log. Nothing asserts it.

3. **Two new paragraphs in `doc.go`.** Nothing else reads them.

**Findings**

- **F1 — LOW, consistency.** Location: `internal/gatecli/detachfixer.go:34`, and the same wording at `internal/gatefixer/rowgate.go:18`, `internal/weaverengine/run.go:49` and `internal/gatefixer/fixer.go:15`.
  - The comments on the wait slices and on the `Fixer.Await` interface still say one wait blocks for the slice, or "up to wait". During failing polls, `Await` now runs past the slice by up to `pollFailureLimit-1` ticks.
  - The detached runner's `fixerWaitSlice` doc says it is how long one wait blocks "before the runner reads its context again". A cancelled context, from a passed lease or a signal, is now noticed up to about 4s later instead of 1s.
  - `lym webster fix-verify --wait` likewise documents that the wait returns once `--wait` elapses (`internal/webstercli/fixverify.go:100`, `:221`), and that can now be exceeded by the same margin.
  - Evidence: `internal/gatefixer/await.go:112-119` (the `continue` skips the deadline check); `internal/gatecli/detachfixer.go:34`, `:52-60`; `internal/gatefixer/rowgate.go:18`; `internal/weaverengine/run.go:49`; `internal/gatefixer/fixer.go:15`; `internal/webstercli/fixverify.go:100`, `:221`.
  - Fix: name the possible overrun in the `Fixer.Await` interface doc, which states the contract once, or bound the retry by the deadline plus a stated margin.

Outside my lens, for the handler: `_lym/landing/summary.md` lists the callers as "the row-gate wrap, the verify fixers of the implementers, and the detached gate fixer". That does not clearly cover webster's `fix-plan` path. It also says `**Blast radius:** gatefixer`, while the behaviour change reaches `gatecli`, `weaverengine` and `webstercli`.

**Tool calls**

1. grep over `docs`, `pattern`, `PATTERN.md` and the stencil `.md` files for descriptions of `Await`'s error: the manifest held no docs search.
2. grep of the package docs and `fixer.go` for the `Await` contract: the manifest lacked the `Fixer` interface doc and the other packages' docs.
3. grep of `docs/overview.md` for wording about cold-fixer poll failure: needed to follow up on the hit in call 2.
4. grep of `internal/webstercli/fixverify.go` for the `--wait` source and help text, and of the slice constants' docs: the manifest held only the `waitBudget` lines.

I created no throwaway repositories.
