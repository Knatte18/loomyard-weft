```yaml
lens: code-scope
outcome: reported
```

Task: review this diff through the code-scope lens, tracing each change to the goal points of the board entry. The record has no `Added after Discussion` entries.

**Decisions** (goal points of the board entry's `## Goal`):

- **G1.** Check at entry scoping for whole-tree tmux-tier calls asked of a run agent.
- **G2.** Refuse or reroute those calls there.

**Changes, and what each traces to:**

- **C1.** `gatecli.RefusesRunAgentCall` (`internal/gatecli/cli.go:213-233`), plus the file-header line in `cli.go` and the line at `internal/gatecli/doc.go:204`. These are the judge of a call by the gate's own rule. Traces to G1.
- **C2.** The boardengine seam and warning:
  - `Config.GateCallRefused` and the `Board.gateCallRefused` field;
  - `gateTestCall`, `refusedGateCallsWarning` and `Board.stepsWarning`;
  - the new `warningOf` parameter of `addedStepsWarnings`;
  - the callers moved to `b.stepsWarning` in `raddlefile.go:225` and `siblings.go:131`;
  - the `WriteReport.StepsWarning` doc and the `outsidesteps.go` header.

  These are the check at a board write, plus a reroute that is only a message. Traces to G1, and to G2 in part.
- **C3.** The boardcli wiring: `gatecall.go` `gateCallRefusal`, `cli.go:191`, and `doc.go:62-63`. This supplies the judge to the board CLI and the serve paths. Traces to G1.
- **C4.** `TestRefusesRunAgentCall` and `TestStepsWarningNamesAGateCallTheGateRefusesARun`. Forced by C1 and C2.
- **C5.** The dropped blank line in `internal/boardcli/cli.go:181`. Forced by C3 through the file-length ratchet entry of 1527 lines.

No change is unrequested scope.

**Which changes build each decision:**

- **G1:** C1, C2 and C3, for the `lym board` writes and `lym board serve`. No change builds it for the raddle filing path; see F1.
- **G2:** only C2's warning text. Nothing refuses or reroutes the call; the write lands unchanged. See F2.

**Findings:**

1. **F1. BLOCKING, class `scope`.**
   - **Location:** `internal/boardengine/raddlefile.go:225`. The fix site is the hub board that loomcli opens.
   - **Summary:** The raddle filing path, where a Sketch's tasks are filed as its scoping step, never judges gate calls. The diff routes `filedStepsWarning` through `b.stepsWarning`, but that board comes from `loomcli` `openHubBoard` → `boardengine.OpenHub` → `HubConfig` → `New(cfg)`, which never sets `GateCallRefused`. So `refusedGateCallsWarning` returns "" on its `refused == nil` guard.
   - **Also affected:** retrocli `openBoard` (`internal/retrocli/cli.go:251-276`) builds its board without the seam, so the writes made through that board stay silent as well.
   - **Contradicted claim:** the change description says the warning applies to "the tasks a split files" (`_lym/landing/summary.md:12`). That holds only for `lym board`, not for the Raddle-File row.
   - **Evidence:**
     - `internal/loomcli/raddlewiring.go:102-108` (`openHubBoard`) and `:238-258` (the File seam);
     - `internal/boardengine/config.go:311-317` (`OpenHub`);
     - `internal/boardengine/outsidesteps.go:105` (the nil guard);
     - `internal/retrocli/cli.go:251-276`.
2. **F2. MEDIUM, class `decision`.**
   - **Location:** `internal/boardengine/outsidesteps.go:89-114` (`refusedGateCallsWarning`).
   - **Summary:** The goal asks to "refuse or reroute" such calls at scoping. The diff only warns: the task is filed with the refused call unchanged, and nothing reroutes it to the operator, the orch or a package-scoped form.
   - **Why it is a `decision`:** the change description's reason for a warning rather than a refusal (`summary.md:22-23`) is the writer's own claim, not a ruling. Whether a warning counts as "reroute" is for the parent to rule, so the fixer should defer this finding to the parent.
   - **Evidence:**
     - the goal, `_lym/discussion/decision-record.md:12`;
     - `outsidesteps.go:105-113`;
     - `summary.md:22-23`.

**Tool calls:** none. My context already held every file I needed.

**Throwaway repositories:** none created.
