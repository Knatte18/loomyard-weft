```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the bounds, guarantees and claims about existing code in the decision record and support log (bound-breaker lens).

**Findings**

1. **MEDIUM. D8 and support log turn 1: "the tests' git calls come from template builds and from the writes of the verbs under test" has no measurement behind it.**
   - The record never split git calls by subcommand. Costkit gives one total per binary, and the filtered runs give one total per family. Neither tells reads from writes.
   - Counterexample: the fabricengine verbs that the loomcli flows drive call `gitrepo` methods that are pinned to git: `Config`, `Worktrees`, `Status`, `ForEachRef`, `HasUncommittedChanges` and their kin. They do this in `add.go`, `addadopt.go`, `pull.go`, `cleanup.go`, `pushclassified.go`, `hostmerge.go`, `hostrecords.go`, `recordslayout.go`, `snapshotuncommitted.go`, `worktreelist.go` and `codetipsettle.go`. `landingshed/finalize_pr.go` and `landingshed/prreview.go` do the same.
   - So git-process reads do run beneath the verbs, outside the snapshot reader. The claim "worktree and config reads run inside fabric's snapshot reader, in process" holds only for the snapshot reader's own fields.
   - Fix: weaken the sentence to what the code shows. loomcli's own reads are go-git or history walks. The reads beneath it sit in fabricengine, which this task leaves out of scope. Don't attribute the count to writes.

2. **LOW. D8 calls `gitrepo.Repo.HasCommit` a history walk; it is not.**
   - `HasCommit` runs `cat-file -e <rev>^{commit}`. That is a lookup of whether an object exists, not a walk, and its cost does not grow with history.
   - The boundary rule's "walk grows with history" reason does not cover it. It stays git under the "git's own judgment" bullet, because the revision can be any rev.
   - Fix: give the right reason.

3. **MEDIUM. D1 says "B to F share no file". C and B can share `internal/landingshed` test files.**
   - D3 has B add tier0 rows to `internal/landingshed` for queue rules that only a deleted subtest asserts.
   - D4 has C drop local-landing steps that assert a `landingshed` rule. Through Scope's "Tier0 rows in … `internal/landingshed`", C may need rows there too.
   - Counterexample: both tasks add rows to the same `landingshed` table-driven test file, and they run in parallel.
   - Fix: give `landingshed` rows to B alone and make C depend on B, or name the landingshed files each task owns.

4. **MEDIUM. D9 says seams reachable only through unexported code are "covered by the verb flow that wires it". There may be no tier1 verb flow that reaches them.**
   - The `wiringfamily_*` and `readsfamily_*` tests drive seam closures that `wiring.go` builds for the shed driver.
   - Counterexample: the cobra verb that reaches those seams is `lym loom drive` or `lym loom start` with a driver. Today that runs only in the tier2 driver tests, with tmux and a stub provider.
   - Moving the seam steps behind the verb either pushes them to tier2, which breaks D10's tier2 bar, or drops them. The study names "the read from real paths" as what those tests need a hub for.
   - D10's arithmetic assumes the steps stay at tier1 and shrink.
   - Fix: state the bound. Name the exported entry, such as the deps constructors the shed calls, or accept that such seams go untested, and say which.

5. **MEDIUM. D2: the cause of the leftover pusher is guessed.**
   - The leftover process ran in a `…DriftRecap…/container/warp-bare-LYMHUB/_bolt (deleted)` directory.
   - `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` shows that the fixture wait already kills a pusher at once.
   - Counterexample: a pusher that a verb starts detached after, or during, the fixture's wait escapes an "end the pusher before the wait" step. It was a race seen in one solo run, while the same tests pass inside the whole-package run.
   - D2's fix, and its acceptance check of one green solo run, don't pin the cause. One passing run proves nothing about a race.
   - Fix: record that the cause is unknown, and make the acceptance check a repeated run, or a check that no pusher outlives the test.

6. **LOW. D2's rationale is a non sequitur.**
   - "families sum to 21,309 against 19,376 … so the builds dominate a family run": an overlap of 1,933 shows that shared templates are counted twice. It does not show that builds dominate.
   - Fix: cite the study's 6,133 of 16,334 for template builds.

7. **LOW. D11 compares two different counters.**
   - "grew from 15,587 to 19,376 since 3e7486a84": 15,587 is a traced testtiming count of started git processes at a different base. 19,376 is costkit's `git_calls`.
   - Fix: say the counters differ, or cite costkit figures only.

8. **LOW. D10 assumes tier2 counts include the tier1 tests.**
   - The tier2 bar of 12,700 rests on that assumption. It is consistent with today's figures (19,376 + 2,643 ≈ 21,703), but the record never states it.
   - Fix: add the one sentence.

**Claims attacked and held**

- D10's processes and git bars are consistent with today's gaps between processes and git calls: 5 at tier1, 43 at tier2.
- The measurement command reaches the changed path. Each run printed a fresh `lym test cost:` line, and the `internal/gatecli/only.go` comment indicates that a call with a filter after `--` takes no reuse. So the filtered runs are not carried.
- "No test slept at tier1" holds: every tier1 cost line shows `sleep_seconds` 0.
- The D1 ordering, with A before B to F, holds for the template registration files.
- `export_test.go` and `builderbudget_test.go` being changed only by A and G holds, since the tests are in-package and the cap is an upper bound.
- The PATTERN rule text is 276 characters, under the 280 cap.

**Tool calls**

- Grepped fabricengine, landingshed, runpusher and boardengine for git-bound `gitrepo` reads, because the context covered only loomcli's own call sites, not the engines beneath the verbs.
- Grepped gatecli for carry and filter handling, because the context did not show whether a filtered gate run can be carried and skip the measurement.
