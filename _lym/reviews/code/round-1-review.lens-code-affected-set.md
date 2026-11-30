```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what calls, reads, documents or asserts it.

**Per change: the affected set, and whether the diff covers it**

1. **New `--diff` flag** (`internal/gatecli/cli.go`, `run.go`, `scope.go`; `gateslot.DiffFlag` and `DiffCall`)
   - Flag registration, `testRequest.diff`, `flagShapeRefusal`, `gateKeyRefusal`, `withGateScope`: covered.
   - Verb form in `internal/gatecli/doc.go:13` and the scope paragraph at `doc.go:36-41`: covered.
   - The detached runner's call words, `testRequest.words()` (`internal/gatecli/detachfront.go:344-386`), feed `cappedCall` (`detachfront.go:274`), `callKeyDir` and the `detachRequest` sent to the runner (`detachfront.go:907`): **not covered**. `--diff` is never added to the words.
   - The `test` command's Long help (`internal/gatecli/cli.go:83-101`) still says "scope all runs every tier whole" with no mention of `--diff`: **not covered**.
   - `internal/gatecli/doc.go:186` (dotnet section) still says "the gates that run whole, such as `parent-align` and `finalize`, catch those". Line 172 got the "bar a landing gate a `--diff` call narrows" clause; this line did not: **not covered**.
   - The tests in `cli_test.go` and `scopes_integration_test.go`: covered.

2. **Finalize narrows its landing gate** (`internal/landingshed/finalize.go`, `verifygate.go`)
   - `gateAndFix`, `mergeParent` and `newVerifyGate` wiring: covered. Package doc `internal/landingshed/doc.go:78-82`: covered.
   - Batch gate (`newBatchGate`, `overDiff` false), fixer and fix review (they take `fz.gate`, which keeps `overDiff` false): unaffected.
   - The rule background `pattern/PATTERN-gate-slot.md:121-126` (Verified tree, the Finalize bullet) lists the call shapes Finalize runs: the key's call, or the tree-scoped call over the touched trees' targets, "one `lym gate test --wait` call". It does not name the narrowed `--diff` form or when Finalize takes it: **not covered**.
   - `pattern/PATTERN-test-speed.md:155-157` says the whole-repository guards of `cmd/lym` named `parent-align finalize` each "run once at landing over the whole tree". `cmd/lym/crosscompile_test.go:31` carries `//lym:only parent-align finalize` but no `//lym:guard`. Under a narrowed landing it runs only when `cmd/lym` is in the impacted set. `tiertags_test.go`, `fslinkonly_test.go` and `treesitterlink_integration_test.go` are `//lym:guard` tests, and the guard step still runs them: **partly covered**.
   - `docs/overview.md:1452` ("runs the `finalize` gate key") and `docs/dotnet-hub.md:139-142` (Finalize carries Parent-Align's pass, and runs whole again after a fix or a moved parent): still accurate. Covered by not contradicting.
   - The `pattern/PATTERN-test-speed.md:56` key table (`finalize` template scope `all`): still accurate.
   - Rule PATTERN-test-stand-ins, applied to the new test row: **violated** (finding 2).

3. **`verifytree.PassesOnTree`**
   - Doc at `internal/verifytree/doc.go:10`; its one production caller is `newVerifyGate`; test in `verify_integration_test.go`: covered.

4. **Slot-count report and index entry**
   - `docs/research/README.md` index line: covered. No other reader.

5. **Commit messages and departures**
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range, and none is needed.
   - The directive declares no PATTERN changes, so "Declared PATTERN changes landed" has nothing to check.
   - The claim in 01f5e611c that the writer's passes carry under the finalize key's exact-tree reuse matches `green.go:232-246`. The tier fingerprint holds no gate key.

**Findings**

1. **MEDIUM, design.** `internal/gatecli/detachfront.go:344` (`testRequest.words`)
   - `words()` never emits `--diff`, so a capped agent call `lym gate test --gate &lt;all-key&gt; --diff` sends the detached runner words without the flag.
   - The runner then runs the key whole, so the flag is silently ignored.
   - That call also hashes to the same key directory as the whole call (`detachKeyDir`), so it can join a whole run of the same key.
   - Finalize's `--wait` call is in-process and unaffected.
   - Evidence: `detachfront.go:344-386` (no `diff` branch), `detachfront.go:274` and `:907`.
   - Fix: add `if r.diff { words = append(words, "--"+gateslot.DiffFlag) }`, and a test row that runs a capped `--diff` call.

2. **BLOCKING, consistency.** `internal/landingshed/finalize_gate_test.go:690` (new table) and the `treePasses` seam at `internal/landingshed/verifygate.go:52`
   - The test fills `fx.fz.gate.treePasses` with hand-written command lists and a made-up `errors.New("no HEAD")`.
   - That seam is filled in production by `verifytree.HeadTree` and `verifytree.PassesOnTree`, so the fake simulates another module's record content and its error.
   - `pattern/PATTERN-test-stand-ins.md` (sections "A repository module has no stand-in" and the line "An interface the module under test declares does not make its fake the module's own") forbids that.
   - Fix: drive the real verifytree. Write the passes through `verifytree.Verify` in a real worktree, and provoke the read failure through the real state, for example an unreadable record or HEAD. Or move the narrowing decision's test to where the record is real.

3. **LOW, consistency.** `internal/gatecli/cli.go:85`
   - The command's Long help still says "scope all runs every tier whole".
   - Under `--diff` a key of scope all runs the computed form.
   - Fix: add "or the diff scope under --diff".

4. **LOW, consistency.** `internal/gatecli/doc.go:186`
   - "the gates that run whole, such as `parent-align` and `finalize`, catch those" is now stale for a `finalize` landing that `--diff` narrows.
   - The diff qualified the parallel sentence at `doc.go:172` but not this one.
   - Fix: add the same "bar a landing gate a `--diff` call narrows" qualifier.

5. **LOW, consistency.** `pattern/PATTERN-gate-slot.md:121-126`
   - The Verified-tree Finalize bullet names Finalize's call shapes but not the narrowed `--diff` call, nor its condition: an up-to-date merge-in onto a tree another call passed.
   - Fix: add one sentence to that bullet.

6. **LOW, consistency.** `pattern/PATTERN-test-speed.md:157`
   - "Each catches a break, runs once at landing over the whole tree" no longer holds for `cmd/lym/crosscompile_test.go`, which is `//lym:only parent-align finalize` without `//lym:guard`.
   - A narrowed landing runs it only when the change reaches `cmd/lym` through the import graph.
   - Fix: mark the test `//lym:guard` so the guard step runs it, or qualify the sentence.

**Tool calls**

1. Grep of `docs/overview.md`, `contracts` and `pattern` for gate flag lists and for docs saying Finalize runs whole: the manifest held no docs or stencils beyond the pattern files.
2. Retry of that grep with plain `grep`, plus the `finalize` mentions in `PATTERN-test-speed.md` and `dotnet-hub.md`: the first grep's `--include` failed under ugrep.
3. `pattern/PATTERN-test-speed.md:45-70` and `docs/dotnet-hub.md:130-150`: the key table and the dotnet Finalize text were not in context.
4. `pattern/PATTERN-test-stand-ins.md:1-60`: the background was not read, and it was needed to judge the new `treePasses` fake.
