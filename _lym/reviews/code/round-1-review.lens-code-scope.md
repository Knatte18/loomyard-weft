```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the board entry, lens code-scope.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entry.

| Goal point | Built by |
|---|---|
| G1: land after `cut-landing-pr-config` | Nothing to build. Its commit 3633f5605 is an ancestor of HEAD, and it removed `recordingEnds = "session-ends"` from `internal/landingshed`. |
| G2: check that no test outside the package plays the recording | The commit message states the check, and it holds. A repository search for `session-ends` finds only one row in a research `.tsv`, which names an old task slug. The callers outside the package name only `session-start-stop` or `session-not-started`. |
| G3: remove the scenario | C1 |
| G4: remove the recording | C2 |
| G5: remove helpers only that scenario uses, such as `endProcess`, `wait` and `paneEndPolls` | C3, C4 |
| G6: keep them if a test is planned that needs a pane whose process ends by itself | Condition not met. The board holds no such entry: only T4 itself matches `session-ends`, `tmuxrec`, `ends by itself` and `process ends`. The docs search in the inherited context shows no such plan either. |

**Changes**

| Change | Traces to |
|---|---|
| C1: the `session-ends` entry of `scenarios` removed (`scenarios_test.go`) | G3 |
| C2: `testdata/session-ends.json` deleted | G4 |
| C3: `paneEndPolls`, `paneEndPoll`, the `endProcess` and `wait` fields, the `endProcess` closure, and the `time` and `proc` imports removed | G5. `paneEndPoll` is not named there, but only that scenario's `wait` used it. |
| C4: the `world` type removed, with `*tmuxrec.Session` passed to `reading`, `listedStrands` and `scenario.run`, and both test callers updated | Forced by C3. With both fields gone, `world` wraps one field, so the type is left without a purpose. |
| C5: the `Replay` and `RealTmux` subtests for `session-ends` go | Forced by C1, since both tests range over `scenarios`. The commit's `Loosened-Check:` trailer names both. |

No change is without a trace, and no goal point is left unbuilt.

**Findings:** none.

**Tool calls**
1. `lym board find` for five phrases: the earlier board listing matched only titles and briefs, so entry bodies had not been searched for a planned test (G6).
2. `git merge-base --is-ancestor` and `git show` on 3633f5605: the context did not show that the prerequisite had landed or that it removed the last outside use (G1, G2).

No throwaway repository was created.
