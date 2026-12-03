```yaml
lens: code-affected-set
outcome: reported
```

Task: own the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **New exported `lymbin.RunWithEnvSplit`** (`internal/testkit/lymbin/lymbin.go:175`).
   - Callers: `internal/loomcli/smoke_recordseedresume_test.go:105` and `internal/testkit/lymbin/lymbin_integration_test.go:211`. Covered.
   - The package doc's exemption bound ("the built `lym` run under group kill", `lymbin.go:5`) also covers the new runner. Covered.
   - `PATTERN-test-only-code`: the function lives in a testkit package. Covered.
   - `PATTERN-test-isolation` (`pattern/PATTERN-test-isolation.md:189-197`) exempts lymbin from the `os/exec` ban and changes nothing for it. Covered.
   - No doc, stencil or PATTERN text names the runners. Covered.
2. **`runUntilDone` now goes through `runInto`, which replaces `CombinedOutput`** (`lymbin.go:189-224`).
   - Callers: `RunWithEnv`/`Run`, and through them every repo caller listed in the manifest (driftcli, orchcli, loomcli, boardcli, shedverbs, gatecli, reedcli, `cmd/lym`). They see the same combined string, exit code and error shape.
   - `TestRun_KillsTheGroupOnTimeout` (`lymbin_integration_linux_test.go:34`) still asserts `ErrTimeout` and -1 on `runUntilDone`.
   - `TestRun_TimesOutNamingTheTimeout` (`lymbin_unix_integration_test.go:29-31`) still asserts "after 200ms" through `Run`.
   - The `runUntilDone` doc stays accurate. Covered.
3. **The echo helper role now writes a log line to stderr** (`lymbin_integration_test.go:36-40`).
   - Its only user is the renamed environment test (`:196`), which asserts the new output. Covered.
4. **`TestRun_PassesTheEnvironment` renamed to `...AndCapturesOutput`.**
   - The only other reference is `docs/research/speed/redundancy-candidates-survey-2026-11-16/data/redundant/internal_testkit_lymbin.json`, a dated measurement snapshot that the prose rule exempts. Covered.
   - The changed assertions require the log line as well, so they are tighter than before, and no `Loosened-Check:` is needed. Covered.
5. **`runVerb` in the Record-Seed smoke test now returns stdout and stderr apart.**
   - The closure is local to the test and every use in the file is updated. Covered.
   - `decodeEnvelope` (`renumber_test.go:161`) is unchanged. Covered.
6. **Commit messages and departures.**
   - The `Root-Cause:` trailer on e688b5f13 names the defect the diff removes, decoding combined output as one envelope. The archived verify-6.log confirms it: a WARN line precedes the JSON. Covered.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed or present.
   - The directive declares no PATTERN changes, and the diff changes no stencil.
7. **The change description's claim about peers** ("No other test in `internal/loomcli` decodes an envelope from a real `lym` subprocess's combined output").
   - This claim is not borne out; see Finding 1.

**Findings**

1. **Severity LOW, class consistency.**
   - Location: `_lym/landing/summary.md:27`.
   - Summary: the claim that no other loomcli test decodes an envelope from a real `lym` subprocess's combined output is false.
   - Evidence: `internal/loomcli/smoke_prebootstrap_integration_test.go:44` and `:56` run `lym loom run` through `runLoomCLIWithEnvNoFatal`, which returns combined output (`smoke_helpers_test.go:61-63`, via `lymbin.RunWithEnv`). The test then `json.Unmarshal`s the whole trimmed output as one envelope. `:132` and `:144` do the same for `loom status` and `loom pause`.
   - Those paths are refusals on a never-bootstrapped pair, which spawn no pane, so no code change is forced.
   - Fix: reword the claim to say the other whole-output decoders cover refusals that log no warning, or drop it.

Tool calls:
- grep of docs, yaml and json for the renamed test and the runner names, plus of `pattern/` and docs for lymbin mentions: the manifest held no rule or doc search.
- grep of the lymbin lines in `PATTERN-test-isolation`, `PATTERN-test-speed` and PATTERN.md, plus a read of `TestRun_TimesOutNamingTheTimeout`: the manifest lacked that test, which asserts the timeout error text.

I created no throwaway repository.
