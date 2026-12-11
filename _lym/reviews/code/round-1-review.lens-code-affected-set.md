```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not**

1. **`unrecordedStopError` envelope error text** (`loop.go:710-713`, used at `loop.go:313` and `loopwait.go:689`)
   - Tests: the two new subtests (`loop_test.go:1073-1074`, `loopwait_test.go:872-874`) assert it. A grep finds no other test asserting the old warn-only text. Covered.
   - Readers: `sheddriver/driverules.go:89-145` `parseDriveStop` copies `error` into `Stop.Error`, but `decideDrive` (`driverules.go:283-345`) never reads `Error`. The prompt driver's stencil `contracts/stencils/shed/shed-template-driver.md:75-76` says to read `transient` "and never match error text". Neither reader can see the new text, so it does not become a hard stop for either driver. Not covered (F1).
   - Rule document `contracts/specs/refusal-spec.md:24` and `pattern/PATTERN-refusal-way-forward.md:6` want one trailing `way forward:` clause. The new message ends with the embedded inner way forward. Not covered (F2).
2. **Cleared `transient`, in the envelope and in `stopDetail`** (`loop.go:315-318`)
   - Readers: `parseDriveStop` (`driverules.go:96,128`), `lymClassOf` (`driverules.go:385-391`), `networkFailure` (`driverules.go:353`), `binaryEligible` (`driverules.go:256`), `arbiterstop.go:108`, and the stencil (`shed-template-driver.md:76,85`).
   - All of them now see the stop as not transient. That is consistent, but they then fall through to the kind and policy rules (F1).
   - The `stdoutErrEnvelope` key fill (`loopenvelope.go:127`) and `step.go:226` expect the key present, and `""` keeps it present. Covered.
3. **Interrupted record carrying the wrapped text** (`loop.go:329`, `loopwait.go:736`)
   - Readers of the `&lt;trace&gt;.json` record: the `error` field is free text and the kind stays `interrupted`. No reader parses the text. Covered.
4. **`doc.go`, function comments, summary**
   - `doc.go:43-44,112`, `loop.go:208-209`, `loopwait.go:666`, `unrecordedStopError`'s comment and `summary.md:12` all say the error "opens with the write's error".
   - It opens with `shedverbs: could not record the failed stop of run …, so status file … does not record it:` and only then the write's error. Not covered (F3).
5. **Sibling site with the same defect left as it was:** `ReportLoopArmError` (`loopenvelope.go:229-237`) still logs a failed `WriteFailedStop` as Warn only. The package doc lines the diff edits now describe a hard stop for the loop's failure stops. Not covered (F4).
6. **Commit message, PATTERN declarations, departures**
   - The `Root-Cause` trailer names the dropped error at both sites, which the diff touches. Covered.
   - The claim "neither the loop nor its driver re-steps it by class" is literally true, but the driver re-steps by kind and policy (see F1).
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and no declared PATTERN changes.

**Findings**

- **F1 — BLOCKING, design.** `internal/shedverbs/loop.go:311-318` and `internal/shedverbs/loopwait.go:686-690`. The "hard stop" exists only in error text, which both envelope readers ignore, so the drivers still re-launch a fresh loop on a status file that reads running.
  - The Go driver's `decideDrive` re-steps a `kind: interrupted` stop under `interrupt_policy: reinvoke` (`sheddriver/driverules.go:337`). Every loom row except Weave is reinvoke (`loomshed/interruptpolicy.go:17,31-35`), and `loopExitStop` still fills `InterruptPolicy` (`loopwait.go:702-704`).
  - A `kind: producer` error goes to the tackler (`driverules.go:341`).
  - The prompt driver's stencil (`contracts/stencils/shed/shed-template-driver.md:75-78,88-92`) forbids matching error text and sends `producer`/`interrupted` to a fork that may re-launch.
  - Nothing a reader acts on changed: `kind`, `loop.stop`, `hand_back` and `interrupt_policy` are as before. A hand-back signal such as `loop.hand_back`, which `driverules.go:297` and the stencil (`:104-105`) honour, or an equivalent, is needed.
- **F2 — MEDIUM, consistency.** `internal/shedverbs/loop.go:711`. The message's last `way forward:` clause is the embedded stop's own ("…then re-run lym shed step run-1 --until-stop", `loopwait_test.go:874`). That contradicts the new clause ("report … before any re-run"). `contracts/specs/refusal-spec.md:24` defines one trailing clause, so a reader taking the trailing clause re-runs. Strip the inner stop's way forward, or put the new clause last.
- **F3 — LOW, consistency.** `internal/shedverbs/doc.go:43`, `loop.go:208`, `loop.go:708`, `loopwait.go:666`, `_lym/landing/summary.md:12`. "opens with the write's error" is false: the text opens with `shedverbs: could not record the failed stop of run %s, so status file %s does not record it:` (`loop.go:711`).
- **F4 — MEDIUM, design.** `internal/shedverbs/loopenvelope.go:235-236`. `ReportLoopArmError` still drops a failed `WriteFailedStop` into a Warn and writes the loop envelope as if the stop were recorded (`loopenvelope.go:248-257`). That is the same unrecorded-stop failure on a third path of the loop. Scope is the scope lens's call; this lens notes it as a member of the affected set the diff leaves wrong.

**Tool calls**
1. grep over `internal`/`contracts` for old and new failed-stop texts: to find tests and docs asserting the changed message, which my context lacked.
2. grep over `contracts`/`plugins` for until-stop stencils and the way-forward/transient wording: to find stencil readers of the envelope.
3. Read `contracts/stencils/shed/shed-template-driver.md:55-124`: the prompt driver's contract for error and interrupted envelopes, not in my context.

I created no throwaway repositories.
