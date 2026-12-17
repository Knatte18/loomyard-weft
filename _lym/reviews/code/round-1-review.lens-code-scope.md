```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it. The record has no `Added after Discussion` entry and no rulings, and no commit carries a `Pattern-Departure:` trailer.

## Changes → decision

| # | Change | Traces to |
|---|---|---|
| C1 | `internal/testcost`: the cost line and its parser | D1, D3 |
| C2 | `internal/testkit/costkit`, and its start and report in `tmuxkit.Main` | D1, D2, D3 |
| C3 | `CountProcess` / `CountTmuxServer` calls in `tmuxkit` and `lymbin` | D1, D2 |
| C4 | go-json counter reads the cost line; `packageTime.cost` | D1, D3 |
| C5 | `gateslot/baseline.go`: record, read, fold-down | D5 |
| C6 | `RaiseBaselines`, `lym gate baseline raise`, the 14-day lapse | D9; the lapse is a safeguard of it |
| C7 | `ratchet.go`, `checkBudget` split, cost findings in `runEnd.budget` | D6, D7 |
| C8 | `gate.package_count_margin`, `gate.package_cpu_factor`, guard category, validation | D6 |
| C9 | Hard-coded per-count floors and the one-second CPU floor | Not asked for (finding 5) |
| C10 | Run record fields `package_costs`, `cost_findings`, `cost_notices` | D5, D10 |
| C11 | `package_costs` in `lym gate report` | D10 |
| C12 | Two sentences cut from the report help (`10850f111`) | Commit says forced by C11 and a byte cap (finding 6) |
| C13 | Budget renderers moved from `runlog.go` to `budgetrecord.go`; file-length entry dropped | Forced by C10: a ratcheted file may only shrink |
| C14 | Budget line's way forward reworded for both kinds of finding | Forced by C7 |
| C15 | `daemonwakeups_test.go` entry | Forced by C2's sampler |
| C16 | `PATTERN.md`, two `pattern/` files, `docs/overview.md`, package docs | Forced by C1–C11 |
| C17 | Tests in `gatecli`, `gateslot` and `costkit` | D11; the `costkit` test is forced by C2 |

## Decisions → changes

| Decision (board entry goal point) | Built by |
|---|---|
| D1 Count processes, git calls, tmux servers, and sleeps and waits on a deadline or poll | C1–C4, **in part** (findings 2, 3) |
| D2 Counting lives in `internal/testkit`, so every test counts through it | C2, C3, **in part** (finding 2) |
| D3 CPU time of the binary and the processes it starts, per machine | C1, C2, C4, C5; only for children it waited for |
| D4 Wall time stays recorded | Unchanged |
| D5 Baseline per package from the tier run records, follows down, never rises by itself | C5, **in part** (finding 1) |
| D6 A gate call fails on a touched rise; an untouched one gets a notice | C7, C8, **in part** (finding 1) |
| D7 No baseline: `package_budget_sec` alone | C7 |
| D8 `package_budget_sec` stays; the exemption goes once the ratchet holds every package | Budget kept. Exemption kept, which the entry's "once" allows |
| D9 A rise only through a stated step the run records | C6, **in part** (finding 4) |
| D10 Report shows baseline, latest counts and CPU time | C11 |
| D11 Tests: a count rise, and a CPU rise on one machine and not another | C17 |

## Findings

1. **BLOCKING, design. `internal/gatecli/ratchet.go:68` (`records`), `:88` (lookup by `run.number`).**
   - **Summary:** in this hub, most gate calls have no baseline to be judged against, so "a gate call fails when a package the change touches rises" holds at `finalize` and `adopt` only.
   - **Cause:** only a `finalize` run writes baselines, and they are keyed by the tier that ran.
   - **Evidence:**
     - The hub's `gate.yaml` sets `finalize: {tiers: [0, 1, 2, 4]}`, and tier2 has `covers: [0, 1]`.
     - `dropCovered` (`internal/gatecli/tiers.go:460`) therefore drops tiers 0 and 1. The run records I read show `finalize` under tiers 2 and 4 only.
     - `card`, `batch`, `webster`, `webster-fix`, `darn-write` and `code-burler-fix` run tiers 0 or 1, where no baseline is ever set.
   - **Effect:** the writer first learns of a rise at landing. The entry asks for baselines "from the tier run records", which cover every tier.

2. **MEDIUM, scope. `internal/testkit/costkit/costkit.go:11-12`.**
   - **Summary:** the "processes started" count leaves out every non-git process that a test or the code under test starts itself.
   - **Evidence:** the kit's own doc says such a process "goes uncounted". `CountProcess` is called only in `tmuxkit` and `lymbin`. The parent's search found 210 `exec.Command` lines in test files after filtering out git and tmux ones.
   - **Effect:** a package can add such processes with no rise in any count. No added entry records this departure; only `summary.md` states it.

3. **MEDIUM, scope. `internal/testkit/costkit/costkit.go:13-14`.**
   - **Summary:** waits on a deadline or poll are not measured, though the entry names them beside sleeps.
   - **Evidence:** the sampler matches only goroutines in `[sleep` state (`costkit.go:57`). Its doc says a timer wait inside a select or channel receive "goes uncounted". Test files hold 226 lines with `time.After`, `NewTimer` or `context.WithTimeout`. Not all of those wait, but they are the uncounted form.
   - **Effect:** a poll written with `time.Sleep` is counted and one on a ticker is not. No added entry records the departure.

4. **MEDIUM, scope. `internal/gateslot/baseline.go:100-105` (`entry.Raise = nil`), `internal/gatecli/baselineraise.go:78`.**
   - **Summary:** the stated rise is not kept, so it does not meet "a stated step the run records, never silently".
   - **Evidence:** `RaiseBaselines` writes the slug and reason to the baseline record alone. The raising task's passing `finalize` run then clears them. `RunRecord` gains no raise field, and `lym gate report` reads the raise only from the baseline record.
   - **Effect:** once the rise takes effect, nothing in those records says who raised the baseline or why.

5. **LOW, decision. `internal/gatecli/ratchet.go:28-33`, `:40`.**
   - **Summary:** the hard-coded floors add an allowance the entry does not ask for. It sets one margin per count and one CPU factor.
   - **Evidence:** a baseline of 1 tmux server allows 2. A CPU baseline of 0.5 s allows 1.5 s, three times the baseline against a factor of 1.5.
   - **Note:** the floors have a stated noise reason and are documented in `template.yaml`. The parent should confirm them, or they should become config.

6. **LOW, scope. `internal/gatecli/report.go:44-52`, commit `10850f111`.**
   - **Summary:** the change removes the help text for `partly_carried` and `farm_first_runs`, two report keys this task does not touch.
   - **Evidence:** `report.go:344-345` still prints both keys. Their explanation now stands only in `doc.go:914-915` and a code comment at `report.go:228`, which a reader of `--help` does not see.
   - **Note:** the commit gives a byte cap as the cause. My search did not find the test that sets it, so I could not confirm it. If it holds, shortening the new `package_costs` line or other sentences would keep both descriptions.

## Tool calls

1. One Bash call with three searches: the remaining descriptions of the two trimmed report keys, the help byte cap, and the timer waits in test files. My context held the trim commit but not where else the keys are described, nor a count of timer waits.

I created no throwaway repository.
