```yaml
lens: fix-code-consistency
outcome: reported
```

Checked: whether the fix agrees with its sibling callers, docs and tests, rerunning the set searches for the review's findings.

Findings whose set I left unchecked: none. F2 is decision-class and excluded. F3 and F4 have no set premise beyond callers that compile and the gate runs.

- **LOW** — the set F8 covered (`WriteReport.StepsWarning`, `internal/boardengine/siblings.go`). Sibling doc comments for the same warning still describe it as steps only:
  - `internal/boardengine/siblings.go:172-175`: "StepsWarning is set when the write leaves a task whose body names steps a run's session is refused, and the task is new, its body changed or it did not warn before; it names those steps as the operator's or the hub orch's." This now omits the gate-call line and its "name the package or one test" way forward. After F3 it also needs "did not warn of that kind before".
  - `internal/boardengine/board.go:726-727` (the promote result's `StepsWarning`): "set when the promote made an entry a task whose body names steps a run's session is refused; it names those steps as the operator's or the hub orch's."
  - `internal/boardengine/board.go:738` (the promote method's doc): "It also warns when the new task's body names a step a run's session is refused, such as cloning a hub." It says nothing of a refused gate call.

The other sets agree:
- **F1:** the other production writers of task bodies outside the board CLI (`beamcli/deps.go:318`, `loomcli/drivewiring.go:206` and `retrocli/cli.go:167`, all `UpsertTask`) get no write report, so no warning could surface there. The board server gets the seam from the board CLI.
- **F5 and F6:** `plugins/ly/skills/board/SKILL.md` is the only Markdown file that matched the warning search.
- **F9:** no reference to the removed `gatecall.go` or `gateCallRefusal` remains outside the run's records.

Tool calls (4), all for things my context lacked:
- Grep for production writers of task bodies: callers outside the files shown.
- Grep for docs describing the steps warning: repo-wide doc sites not shown.
- Grep for references to the moved judge and `docs/*.md` mentions: repo-wide references not shown.
- Grep of the sibling doc comments in `board.go`, `siblings.go`, `recordupsert.go` and `config.go`: those line ranges were not shown.

No throwaway repositories created.
