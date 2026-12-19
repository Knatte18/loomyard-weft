```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what reads, calls or asserts it and checked whether the diff left any of it wrong.

**Affected set per change**

1. **`shedverbs.ResumeStopFailure` and `interruptedCauseText`** (`internal/shedverbs/loopenvelope.go:119-129`)
   - Writers of the matched text: both callers of `interruptedError`, the loop's own stop (`loop.go:329`) and the gone-loop stop `loopExitStop` (`loopwait.go:733`). Both now render through `interruptedCauseText`, so the rendered output is unchanged. Covered.
   - Tests: `loopwait_test.go:521,549` assert a positive and a negative match. Covered.
   - Wiring: `battencli/wire.go:1278`. Covered.
   - Contract doc `contracts/specs/loom-status-spec.md:166-171`, the `resume_stop` section: not updated (F1).
   - LLM driver stencils `contracts/stencils/shed/shed-template-driver.md` and `shed-template-driver-guide.md`: they name `deliberate_stop` only. The diff did not change the envelope keys, so they are not made wrong. Covered.
2. **`InnerRunDeps.ResumeStop`** (`deps.go:321-323`)
   - The nil-off line in `NewInnerRun`'s doc (`innerrun.go:242`), the production wiring (`wire.go:1276-1278`) and the test harness (`innerrun_halted_test.go:487`). Covered.
3. **New memory-record key `resume_restep`** (`innerrun_memory.go:53-54,116-121,155,186`)
   - Readers are `applyMemory` and `HaltQuiet` (`innerrun_haltquiet.go:84`). Both read through `internal/state`.
   - An unknown key is tolerated (`PATTERN-tolerant-records`). Covered.
4. **`HaltQuiet` reads false while a resume re-step is owed and due**
   - Caller `battencli/dobbyreads.go:553-557`, `childHaltQuiet`: doc updated.
   - The `RunView.ChildHaltQuiet` doc (`dobbyengine/passes.go:73-77`) and the dobby's package doc (`dobbyengine/doc.go:94`): updated.
   - The consumers `dobbyengine/passes.go:228,317` read only the boolean. `passes_test.go:70-71` sets it directly and is not affected.
   - `HaltQuiet`'s own table test has new rows. Covered.
5. **`reviveDeadDriver` and `driverRevival` move into `innerrun_haltquiet.go`**
   - Callers `haltedStep` and `awaitingStep` are in the same package. The file header is updated (`innerrun_haltquiet.go:1-2`). Covered.
   - Ratchet (`PATTERN-file-length`): the entry is lowered to 1225 (`cmd/lym/filelength_test.go:30`), and `wc -l` reads `innerrun.go` at 1225, so it matches.
   - `innerrun_haltquiet.go` is 167 lines.
   - `dobbyengine/doc.go` is 1000 lines. That is at the cap, which `filelength_test.go:77,131` allows (`lines &gt; fileLengthCap`). Covered.
6. **Halted arm's documented contract**, "never spawns or resumes a halted child, bar …"
   - The package doc (`battenshed/doc.go:66-95`), the `NewInnerRun` arm list (`innerrun.go:399`) and the `haltedStep` doc (`innerrun.go:906-909`) are all updated.
   - A search of `contracts/` and `docs/` outside `docs/research/` found no other text describing the halted arm, the binary re-step or `HaltQuiet`. Covered.
7. **Repository rules**
   - `PATTERN-sole-parsers` lists no shed status format among its parsed formats, so a substring read of `status.Error` breaks no listed sole parser.
   - `PATTERN-test-only-code`: the new helpers `resumeRestepOwed` and `interruptedCauseText` are reached from production code. Covered.
8. **Commit messages and departures** (`git log` over the range: `aa780ede`, `ce43b618`)
   - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
   - No assertion is loosened: the `loopwait_test.go` edits add conditions.
   - The fix commit's subject matches its change.
   - There is nothing to judge here.
9. **Declared PATTERN changes**: the directive declares none, and the diff edits neither `PATTERN.md` nor `pattern/`. Nothing to land.

**Findings**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `contracts/specs/loom-status-spec.md:166-171`, which the diff leaves untouched.
  - Summary: The `resume_stop` contract still says only the Go driver re-steps such a run, which reads as the whole consumer set. It does not say that the failed status's `error` carries the clause `interrupted (loop-ended-by-lym-for-resume)`, which batten now reads and acts on. That clause has become a read contract with no spec. A rewording of `interruptedError` would silently switch off batten's re-step, and nothing but a battenshed-harness string constant would notice.
  - Evidence: `loom-status-spec.md:171` reads "The run is still written failed, and the Go driver re-steps it."; `loopenvelope.go:127-129` (`ResumeStopFailure` matching on `status.Error`); `innerrun_halted_test.go:668` (a hand-copied error literal, not one produced by `shedverbs`).
  - Fix: in the spec's `resume_stop` section, state that the failed status's `error` carries that cause clause, and that batten's Run-Shed row re-steps a failed child it marks.

Outside this lens, for the handler: the llm driver stencil gives no `resume_stop` rule, and that driver parks with its strand still live. That bears on the design question of whether `driverAtWork` ever lets the re-step spawn for an llm-driven child.

**Tool calls**
1. Grepped docs and stencils for the binary-re-step and resume-stop wording, listed `HaltQuiet`/`ChildHaltQuiet` readers, and read the file-length cap logic. My context had no docs search, no dobbyengine callers and no cap comparison.
2. Read the `resume_stop` lines of `loom-status-spec.md` and grepped `contracts/` and `docs/` for halted-arm text. The first search had named that spec without its content.
3. Read the `loom-status-spec.md` sections and searched for batten re-step docs. I needed the exact contract text.
4. Grepped for stop-cause stencils and the `PATTERN-sole-parsers` format list. Needed for the repository-rules check.
5. Read the llm driver stencils' stop rules. I had to check whether they describe a behaviour the diff changes.

I created no throwaway repositories.
