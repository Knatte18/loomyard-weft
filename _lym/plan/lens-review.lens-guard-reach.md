```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: for each guard, refusal or branch the cards add or move, I checked whether its state can occur from a real entry point and whether the guarded site recurs unguarded.

1. **MEDIUM** — Card 5 (verify-gate-rules), the hang branch of `ChooseAfterVerifyRun`: this branch cannot be reached without breaking the read order D1 requires.
   - `ChooseAfterVerifyRun(run VerifyRunFacts, rerun, firstBudget)` takes a `hung` fact that "`classifyHang` read its log". The card names no step that asks for the log read.
   - Today the log is read only after status, timeout, unjudged and budget-only have all failed to decide (`internal/websterengine/verifygate.go:595-617`, and again at `:624-658`).
   - So either the closure reads the log before every choice, including on a pass, which is a read D1 forbids, or the hung branch is never reached.
   - The fix: make `hung` unset until read, and have the choice answer "read the log" as the step due. That is the shape cards 2, 3 and 4 already use.

2. **BLOCKING** (outside my lens, noted because it breaks the build) — Card 3 (merge-rules), the `headRefusal` alias: the card's claim that "every literal keeps compiling" is false.
   - The card makes `headRefusal` a type alias of `webstercore.HeadWording`.
   - Today's literals use unexported field names: `headRefusal{resetStep: ..., rerun: ..., redoMerge: ...}` at `internal/websterengine/gitwrap.go:121`, `internal/websterengine/auditledger.go:86`, and the zero value at `internal/websterengine/verifygate.go:372`.
   - A struct declared in `webstercore` can only be built from another package through exported fields. So either the fields get exported names and every literal changes, or the alias fails to compile. The card lists neither the field renames nor the literal sites.

3. **LOW** — Card 9 (cli-reset-rules), the tented arm of `ChooseResetMode`: this arm can never be reached.
   - The card has the `reset` verb's `RunE` ask `tenting.InCodeStore` first, as today, and route to `resetTented` (`internal/webstercli/reset.go:90-93`).
   - `websterCLI.reset` then switches on `ChooseResetMode`, but it is only entered when the store test was false. So the tented mode never occurs at that call site; the tented arm and its row hold a state the entry point has already ruled out.

4. **LOW** — Card 10 (cli-outcome-rules), the nil-batcher refusal: the card prescribes it as a choice with a row, but production wiring always sets a batcher.
   - `ChooseValidateScope` answers "the nil-batcher refusal" for a loaded state with no batcher wired.
   - Both wirings set `c.batcher` from `batcher.Named`, or fail before setting it (`internal/webstercli/wiring.go:144`, `:257`, `:329`, `:385`). Only a hand-built `websterCLI` in a test can reach the branch.
   - Per the rubric's prescribed-refusal rule, it should be a fail-loud wiring guard with no reaching row, not a core choice.

5. **LOW** — Card 2 (reset-rules), the live-strand step of `RefuseResetRecordedTarget`: the facts lack whether a reed is wired, so the core can ask for a read the engine cannot make.
   - Today the liveness read runs only when `deps.Reed != nil` (`internal/websterengine/reset.go:381`).
   - The core asks for that read on a report-head reset of a recovery batch with a strand guid, whenever liveness is unread. With `Reed` nil, as in the CLI's paths that leave `c.reed` unset, the engine has nothing to answer with.
   - The card must either add a "reed wired" fact or state that a nil `Reed` answers "not live". Otherwise the asked-for read can be reached in a state where no read exists.

Further tool calls:
- One grep of `internal/webstercli/wiring.go` for where `c.batcher` is set, to judge whether card 10's nil-batcher branch can be reached; my context held only `validate.go`.
- In the same call, a grep of `internal/websterengine/rebaseline.go` for the begun-card checks, to check card 8's `JudgeBegunCard` order; it matched, so it raised no finding.
