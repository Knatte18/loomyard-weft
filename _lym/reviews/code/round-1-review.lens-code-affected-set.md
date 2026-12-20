```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, checking what the diff's changes force outside the lines it touches.

**Per change: what it affects, and whether it is covered**

1. **A run with a standing pre-verify now leads a batch while others wait** (`leadFacts.othersWait`, `mayLead`, `leadsBatch`, `othersQueued`):
   - Covered: `leadsBatch` doc, `doc.go:73`, `doc.go:79-81`, `doc.go:94`, `finalize_preverify.go:171` log text, the `TestLeadDecision_RunLeadsABatchOnlyWhenNothingBarsIt` row.
   - Not covered:
     - `finalize.go:231`, `finalize.go:235` (`Run`/Finalize doc)
     - `finalize.go:395` (gather-skip comment)
     - `finalize.go:531` (`landUnderLock` doc)
     - `pattern/PATTERN-landing.md:20`
     - `docs/overview.md:1961`
2. **The chain gate now reruns under the gate mark, a new verdict `batchGateNoFailingRun`, and `judgeBatchGate` takes three parameters:**
   - Covered: its only callers are `leadBatch` and `bisectBatch`, both updated; its test is updated; the new `doc.go` paragraph at 118-123.
   - Not covered:
     - `doc.go:92-93` ("marks … the first gate it runs after each take")
     - `pattern/PATTERN-landing.md:40-44` (Late arrival: first gate only)
     - `pattern/PATTERN-landing.md:45-50` (Bisection: every failure is bisected and the culprit gets `failed`, with no no-failing-run exception)
     - `docs/overview.md:1959-1960` ("That holds for the holder's first gate after each take")
3. **New `HaltNoFailingRun`, which is transient:**
   - Readers: `sheddriver/landingrerun.go` through `TransientLandingHalt`, wired at `loomcli/drivewiring.go:402` and `battencli/drive.go:403`.
   - Covered by the function value; `stopclass` and the docs list no halt kinds, so nothing else is stale.
   - Covered: `doc.go:211`, `handback.go` doc, `TestGateHaltKind`.
4. **Code moved to `finalize_batchgate.go`:** the new file has a file header. Covered.
5. **Commit messages:** one commit, with a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailers. No declared PATTERN changes, so nothing to check against declarations.

**Findings**

- **MEDIUM**, consistency, `internal/landingshed/finalize.go:231`, `:235`, `:395`, `:531`
  - Summary: the comments still say a run whose pre-verify stands "leads none" or "leads no batch". The diff makes such a run lead while another live run waits, and the reason the comment at `:395` gives for skipping the gather wait is now false.
  - Evidence: `finalize.go:231` "since it leads none while that pass stands"; `:235` "leads no batch, gates nothing and lands"; `:395` "A pass whose pre-verify stands leads no batch, so it waits for none."; `:531` "A run whose pre-verify still stands leads none." Against `finalize_batch.go:117` `(!f.preVerifyStands || f.othersWait)`.
- **MEDIUM**, consistency, `pattern/PATTERN-landing.md:20`
  - Summary: the background of `PATTERN-landing` still says a run whose pre-verify passed "leads no batch and lands alone on that pass". The diff changes this rule and does not update the background.
  - Evidence: `pattern/PATTERN-landing.md:20`; `finalize_batch.go:117`.
- **MEDIUM**, consistency, `pattern/PATTERN-landing.md:40-50`
  - Summary: "Late arrival" says the mark covers the first gate after each take, and "Bisection" says every failure is bisected and the culprit gets `failed`. The diff reruns the chain under the mark (`fz.join.watch = batch`) and halts with `HaltNoFailingRun` without a bisection or an outcome. Neither section says so.
  - Evidence: `PATTERN-landing.md:40` "A leader marks the first gate it runs after each take of its batch"; `:45` "A failure is bisected"; `:50` "The culprit gets the outcome `failed`"; `finalize_batch.go:458-472`.
- **MEDIUM**, consistency, `internal/landingshed/doc.go:92-93`
  - Summary: the package doc still says the leader marks only "the first gate it runs after each take of its batch". The paragraph the diff adds at `doc.go:121` says the reruns run under the mark too, so the package doc contradicts itself.
  - Evidence: `doc.go:92` (diff context lines 32-34), new `doc.go:121`; `finalize_batch.go:460`.
- **MEDIUM**, consistency, `docs/overview.md:1959-1961`
  - Summary: the overview says the late-join stop holds only for the holder's first gate after each take, and that a pre-verified run "leads no batch, runs no gate and lands alone". Both are stale after the diff.
  - Evidence: `docs/overview.md:1960`, `:1961`; `finalize_batch.go:117`, `:460`.

I created no throwaway repository.

Tool calls:
1. Grep for "leads none" / "leads no batch" wording and for files holding halt kinds: the manifest had no docs, pattern files or other comment sites.
2. Read the spans at `finalize.go:226-238`, `:390-398`, `:526-533`, `PATTERN-landing.md:12-30` and `overview.md:1955-1966`, plus a grep for transient-kind lists: these are the stale sites the grep found, which the manifest did not hold.
3. Grep for bisection and halt-kind mentions in `pattern/` and `docs/`: to check whether the background describes the bisection rule the diff changes.
4. Read `PATTERN-landing.md:40-56`: the Late arrival and Bisection sections, which the manifest did not hold.
