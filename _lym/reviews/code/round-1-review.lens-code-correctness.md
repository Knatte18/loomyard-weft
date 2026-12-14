```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

## Cases run

**1. `gateTestCall` regex and `refusedGateCallsWarning` (`internal/boardengine/outsidesteps.go`)**
- **Correct:** a code span `` `lym gate test --tier 2 --host farm ./...` `` gives the words `[--tier 2 --host farm ./...]`. The call is refused and the body warns.
- **Missed warning:** prose with no code span, such as `Run lym gate test --tier 2 ./... three times.`, gives `[--tier 2 ./... three times.]`. `three` and `times.` become targets with no `...`, `namesPackage` is true, and the body stays silent.
- **Missed warning:** a call in a fenced block with a trailing `# compare` comment gives `#` and `compare` as targets, so it stays silent.
- **Missed warning:** a call ending in a `\` line continuation gives `\` as a target, so it stays silent.
- **Missed warning:** a call wrapped across lines yields only its first line's words. A call split right after `test` gives words `[]`, which means the default tier0 and no warning.
- **False warning:** a body that forbids the call, such as ``Never run `lym gate test --tier 2 ./...` ``, still warns. The text is a warning, not a refusal.
- **Correct:**
  - `lym gate test-foo`: `-foo` fails `ParseFlags`, so no warning.
  - nil `refused`: returns "".
  - note, project or done task: returns "".
  - the same call twice in a body: listed twice. Cosmetic.

**2. `RefusesRunAgentCall` (`internal/gatecli/cli.go:217`)**
- **Correct** (each matches what the verb does):
  - `[--tier 2 --host farm ./...]`: true.
  - `[--tier 2 -- ./internal/x]`: true. Words after `--` are cut by `ArgsLenAtDash`.
  - `[--tier=2 ./internal/x]`: false.
  - `[--upto=3]`: true.
  - `[--tier N]`: false, since `ParseFlags` fails.
  - `[--help]`: false, since cobra registers the help flag only when it executes.
  - `[--gate card --card 3]`: false, like the verb.
  - `[--upto=-1]`: false. The verb refuses it for its shape, not for the tmux tier.
  - `[--tier 2 --all]` and `[--tier 2 --card 3]`: true, like the verb's `tmuxTierRefusal`.
  - `[]`: false, default tier0.
- **Correct, wording mismatch:** `[--gate all --tier 2]` returns true. The verb refuses it earlier, in `flagShapeRefusal` (the `--gate` plus `--tier` form). The call is refused either way, but the warning's "way forward" (name a package) does not fix this call.
- **Correct:** a fresh `Command()` on each call means `tierFlagValue` starts empty, with no state carried between calls. The panic branch cannot be reached.

**3. `gateCallRefusal` (`internal/boardcli/gatecall.go`)**
- **Correct:** a config that loads is loaded once through `sync.OnceValues`.
- **Correct, minor:** when the load fails, the error is cached and `logger.Warn` fires again on every judged call. That is once per matching task per write, which is log noise only.
- **Not a finding (could not confirm):** the board loads with `fabricengine.ConfigDirs(location)` of the board writer's worktree. The verb loads with `configDirs(location, true)` of the run's worktree (`internal/gatecli/gateload.go:56`), so a local layer could differ. I could not confirm this changes the scoper or tier 2 command.

**4. `Board.stepsWarning` (`outsidesteps.go`)**
- **Correct:** both warnings empty gives ""; one set gives that line; both set gives two lines joined by a newline.

**5. `addedStepsWarnings` with `warningOf` (`outsidesteps.go`)**
- **Correct:** a new task, a changed body, and an unchanged body that warned before (silent) all behave right.
- **Regression:** a task whose body names a refused gate call and also names cloning a hub, with recipe `hardener`, used to warn as loaded through the gate line only. After a recipe change off `hardener` with the body unchanged:
  - the outside-steps line now appears;
  - but `warningOf(prior) != ""`, so the whole warning is skipped and the new outside-steps line is lost.
  
  Before the diff, that case warned. The doc comment at the same site says a task moved off the hardener recipe "did not warn as loaded". That is now false when the gate line was present.

**6. Callers of the changed signatures**
- **Correct:** `filedStepsWarning` (`raddlefile.go:225`) and `report` (`siblings.go:131`) pass `b.stepsWarning`. With `before` nil, raddle filing warns for every task whose warning is set.

**7. Tests**
- **Correct:** in `TestStepsWarningNamesAGateCallTheGateRefusesARun`, the expected text is a literal and the note row is silent.
- **Correct:** `TestRefusesRunAgentCall` rows match my hand runs above.

## Findings

1. **MEDIUM, design.** `internal/boardengine/outsidesteps.go:22-24` (`gateTestCall`) together with `refusedGateCallsWarning`, around lines 100-104.
   A refused whole-tier call outside a code span stays silent: in prose with words after it, with a trailing shell comment, with a `\` line continuation, or wrapped across lines. The trailing words parse as package targets, and `namesPackage` then clears the call.
   Evidence: the regex `"\\blym\\s+gate\\s+test\\b([^`\\n]*)"`, then `strings.Fields(match[1])`, then `namesPackage` at `internal/gatecli/run.go` (`!strings.Contains(target, "...")`).
   For example, `Run lym gate test --tier 2 ./... three times.` gives the targets `three` and `times.`, and no warning.

2. **MEDIUM, design.** `internal/boardengine/outsidesteps.go`, `addedStepsWarnings` (the line with `if existed &amp;&amp; prior.Body == task.Body &amp;&amp; warningOf(prior) != ""`).
   Joining two warning kinds into one string means a kind that appears newly is suppressed whenever the prior task warned for the other kind.
   For example, a task with a refused gate call and a cloning-a-hub paragraph, moved off the `hardener` recipe with its body unchanged, no longer gets its outside-steps warning. Before the diff it did.
   Evidence: `stepsWarning` joins both lines, and the skip condition compares the whole joined string against "".

3. **LOW, design.** `internal/gatecli/cli.go:217-232` (`RefusesRunAgentCall`).
   It judges only `tmuxTierRefusal`. The verb runs `flagShapeRefusal` first (`internal/gatecli/run.go:56`), so the call `--gate all --tier 2` is reported as a tmux-tier refusal whose way forward (name a package) does not fix it.
   It is refused either way. Only the warning's way forward is wrong.

4. **LOW, design.** `internal/boardengine/outsidesteps.go`, `refusedGateCallsWarning`.
   A body that only forbids or quotes a refused call, such as ``Never run `lym gate test --tier 2 ./...` ``, warns. This is a false positive with no data harm.

5. **NIT, design.** `internal/boardcli/gatecall.go:24-26`.
   When the gate config fails to load, `sync.OnceValues` caches the error and `logger.Warn` repeats on every judged call within one write, once per matching task.

Tool calls: 1. It read `loadGate` (`internal/gatecli/gateload.go`), `ApplySkipEnv` and `gateslot.LoadConfig`, to compare the board's config load with the verb's and to check that `ApplySkipEnv` keeps the new seam. My context did not hold these definitions. I created no throwaway repository.
