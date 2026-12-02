```yaml
lens: code-correctness
outcome: reported
```

Task: correctness review (code-correctness lens) of the functions and branches the diff adds or changes.

**Cases run, per function or branch**
- `tmuxTierRefusal` (run.go:474). Go hub, tier2 `go test {test_targets}`, run agent, `--tier 2`, no target: refused (correct in-process). Tier2 undeclared: "" and planning refuses (correct). Dotnet hub: "" (correct). Go hub whose tier2 command takes no targets: "" (correct). **Capped run-agent call** (strand set, no `--wait`): the refusal is never reached. **Wrong**, see F1.
- `cappedCall` (detachfront.go:259), which now runs without the tmux check. Run agent `--tier 2` with no package: it is capped and handed to the detached runner. **Wrong**, see F1.
- `filterArgument` (tiers.go:467). No caller filter: the tier filter, ANDed with the terms (correct). Caller filter: the caller filter replaces the tier filter and is ANDed with the terms (correct). Terms over budget: the caller filters stand alone (correct). Tier filter empty and no caller filter: no filter (correct).
- `keptLines.add` and `appendKept` (counters.go). At 80 lines, `dropped` is 0. At 81, `dropped` is 1. The status and `# ` lines are dropped before counting. Correct.
- go-json package fail (counters.go:378). `own` holds 80 lines, `build` holds 5 lines plus 2 dropped. The result is 80 lines with `dropped` = 2+5 = 7. Correct.
- vstest `observeFailure`: a section heading is not counted, and the 81st line increments `dropped`. `Failures` clones the slice, so a later append does not change the snapshot's length. Correct.
- TRX `add`: 0 lines gives kept 0 and dropped 0; 100 lines gives 80 kept and 20 dropped. `nonEmptyLines` for `runMessages` is unchanged in behaviour. Correct.
- `renderFailureReport`:
  - With a total of exactly 80 lines, every failure is shown whole and no cut happens.
  - At 81, every failure is shortened. A shortened report that is still over 80 gets a cut line.
  - The test's worked case gives 52 lines and "13 more", which matches the code.
  - Correct.
- `reportLines(shortened)`: a failure with 8 kept lines and `dropped` &gt; 0 cannot happen, since `dropped` is only set past 80 kept lines. A lint failure (one line, no log) gets no hidden line. Correct.
- `hiddenLinesLine`: both the empty-log branch and the log branch are correct.
- `testTrees` and `started`: the binary is excluded from `started`, and descendants at any depth are included. `binary.RSS + Σstarted = held`. Correct.
- `treeSplit`:
  - With no descendants it gives the "started no process" clause.
  - An empty `Path` is grouped as "an executable that could not be read".
  - At most 3 names are shown, sorted by held descending and then by name.
  - Correct, apart from rounding (F2).
- `processCount`: 1 gives the singular form and n gives the plural. Correct.
- `kills`, slice-pressure path: the reason is unchanged, and `memoryGuardLine`'s `slicePressure` branch is unchanged. Correct.

**Findings**

F1. Severity BLOCKING, class `design`. Location: `internal/gatecli/run.go:80` and `internal/gatecli/detachfront.go:259`.
- **Summary:** for a capped call, the go-hub tmux-tier refusal no longer fires. That covers every run-agent call made without `--wait`, which is the case the refusal exists for.
- **Evidence:**
  - Before the diff, the check sat in `flagShapeRefusal`. `cappedCall` calls that function first (detachfront.go:259), so a refused call stayed in-process and was refused.
  - Now `flagShapeRefusal` returns "", so the call is capped whenever a strand is set (`frontDecision`, detachfront.go:286-288).
  - The detached runner is launched with `agentname.StrandNameEnv` stripped (detachfront.go:172). It re-parses the words through the cobra tree, where `runAgent` is `os.Getenv(agentname.StrandNameEnv) != ""` (cli.go:126), so it reads false there.
  - `tmuxTierRefusal` then returns "" (run.go:475), and the call starts every tmux test of its scope.
  - `TestTmuxTierRefusal` calls the helper directly, so it does not catch this.
- **Fix direction:** make the capped decision see the refusal. For example, load the config in `cappedCall`, or carry `runAgent` into the detached request. Either way, a capped go-hub call must still refuse.

F2. Severity NIT, class `design`. Location: `internal/gaterun/memoryguard.go:282`.
- **Summary:** the split's MB figures are truncated separately (`binary.RSS&gt;&gt;20` and `startedHeld&gt;&gt;20`), so they can add up to 1 MB less than the "held N MB" total. For example, 0.6 MB + 0.6 MB is printed as 0 + 0 against a total of 1.
- **Evidence:** memoryguard.go:205-206 and :282-283.

Tool calls:
1. grep for `runAgent` and `StrandNameEnv` in gatecli. The manifest did not include where `runAgent` is set or how the runner's environment is built.
2. `sed` of detachfront.go:150-180 and :278-300, plus a grep for `cappedCall`. I needed the runner's environment stripping and the capped condition.
3. grep for `runDetached` and `sed` of cli.go:115-135. I needed to confirm that the runner rebuilds `runAgent` from the environment.

No throwaway repositories were created.
