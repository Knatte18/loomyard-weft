```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism through one concrete case and checked the end state against the decision's purpose.

**List**

- D1, case: the battencli catch-up classification of a fetch failure. The call site maps the real fabric error to a package kind, a row decides, and a kept flow proves the mapping. Purpose met.
- D2, case: battenshed `seamchild_linux_test.go` (`tier1`) needs the helper type in `seamchild_test.go`, which moves to `rig_test.go`. That file holds no test, so the one-tier-per-file rule holds. Purpose met.
- D2/D3, case: battencli's `tier0` `TestBattenRun_RefusesWhileAPauseCoversTheSlug` built on `newFakeReceiver`. Purpose not met (F2).
- D3, case: dobbyengine's stall chain flow over `passHarness`. Purpose met.
- D4, case: `stallchain_test.go` imports no exec, gitkit or hubforge, so it can move to `tier0`. Purpose met. I did not establish why it was put in `tier1`.
- D5, case: catchupflow's empty-object table, which calls `copyRegistered` once per row. Purpose met for the copies made, but the D10 measure misreads it (F3).
- D6, case: a narrow notice-wording test goes under the wording clause. Purpose met.
- D7, case: `TestBattenDriverDeps` keeps its assertions while `newFakeReceiver` moves to the `tier0` rig. Purpose met.
- D8, case: the preamble outcome update for the deleted fakes. Purpose met.
- D9, case: a re-exec start that takes a lock released during its wait, and a re-exec whose record is rewritten during the wait. Purpose not met (F1). The injected-clock claim is also broken (F4).
- D10, case: the hub-copy count for catchupflow before and after D5. Purpose not met (F3).

**Findings**

F1. BLOCKING, design, `_lym/discussion/decision-record.md` D9.
D9 deletes every lock subtest that sleeps or holds a real lock, and the loop flow then keeps only the fresh-start and re-exec refusals. That drops the only tests of three rules, against the Goal's "No rule is left untested":
- a re-exec waits for and takes a lock its predecessor releases during the wait (`a re-exec takes a lock released after the probe grace and owes nothing`);
- a re-exec whose record another dobby rewrites during the wait posts no notice;
- a pid record with no ticks reads as a re-exec, owes a full pass and gains this process's ticks.

Proving that a lock is taken after a release during the wait needs a release while `Run` waits, so it cannot be a refusal-only flow step.
Evidence: `internal/dobbyengine/loop_test.go:439-460` (the 500 ms sleep before the rewrite), `:462-479` and `:517-532` (`releaseLoopLockAfterProbeGrace`), `:722-742` (`loopLockHoldTime` sleep); `internal/dobbyengine/loop.go:402-412` (the refusal and `postRefusedReexec` path).
Fix: keep these cases as loop-flow steps that release the lock or rewrite the record on a channel signal, under a short injected wait, rather than deleting them.

F2. MEDIUM, design, decision-record D2, D3 and D1 (battencli candidates).
battencli's `tier0` rule tests that build a whole wired `battenCLI` through `newFakeReceiver` have no home:
- D3 keeps only pure table tests and the D7 guards in `tier0`.
- D2's `tier0` rig holds the receiver fake "and nothing else".
- D1's battencli candidates name only beam fork and land, catch-up, and dobby slot, drive and park.
- D5 adds no flow steps.

Run against these decisions, the pause-cover refusal, the pre-drive check, continue-pass and resume-parked, the pre-step refusal kinds and the window reopen each get deleted with no row or flow holding their rule. Moving them into `tier1` flows would raise the git calls D5 wants lowered.
Evidence: `internal/battencli/pausehold_test.go:35`, `predrive_test.go:54`, `continue_pass_test.go:34,182`, `step_test.go:76`, `reopen_window_test.go:100`; `newFakeReceiver` at `internal/battencli/run_test.go:64`.
Fix: name these rules as D1 candidates, or state which flow takes each.

F3. MEDIUM, design, decision-record D10 (hub-copy figure) and acceptance criterion D5.
The hub-copy figure counts calls of the rig's copy helpers in the source. It does not count copies made at run time:
- Today catchupflow's empty-object table makes one copy per row from a single `copyRegistered` call site, so it counts as 1.
- D5 replaces it with "one hub case per kind mapping", which adds a call site per kind. The source count rises while the copies made fall.
- A shared copy hoisted out of a row loop leaves the count unchanged.

So the criterion "the count of hub copies … falls" can fail on a correct cut, or pass on one that makes more copies.
Evidence: `internal/battencli/catchupflow_integration_test.go:409-443` (the `copyRegistered(t, &threePairHub)` call inside the row loop).
Fix: count copies made per run, for example with a counter in `copyHub` and `copyRegistered` logged per test, or drop the figure and rely on `git_calls`.

F4. LOW, consistency, decision-record D9.
"drives both the fresh-start and the re-exec refusal with short waits and the package's injected clock" does not hold. The lock wait goes through `lock.AcquireWriteLockWithin(path, wait)` on wall time, and `Deps.Now` does not reach it, so the injected clock has no effect on either wait. Only a short wait value shortens the test.
Evidence: `internal/dobbyengine/loop.go:392-402`; `internal/lock/lock.go:41-45`.
Fix: drop "and the package's injected clock", or name what it drives.

**Tool calls**

1. grep of `oslock.AcquireWriteWithin`: to see whether the lock wait polls on wall time. The path was wrong and it returned nothing.
2. Read of `internal/dobbyengine/loop.go:402-446`: the refusal and notice path after the lock wait, which the manifest showed only up to line 404.
3. `git log -S` on the two dobbyengine `tier1` files, plus catchupflow lines 409-470: why they are `tier1`, and where the per-row copy sits.
4. grep of the `func Test` lines in battencli's `tier0` receiver-fake files: which rules those tests prove, which the manifest did not list.
5. `git show 1cf49012a` grep: the reason for the stall chain's `tier1`. Inconclusive.

I created no throwaway repository.
