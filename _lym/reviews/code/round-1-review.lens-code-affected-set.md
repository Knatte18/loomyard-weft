```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what calls, reads or describes it, and whether the diff keeps that set right.

**Per change, the set found**

- **`ComputeDigest` takes a new `importantOnly` argument.** Its one production caller is `internal/reportcli/digest.go:108`, and the diff updates it. The test in `digest_test.go` is updated. Covered.
- **The digest JSON gains `deliveries`, and the convergence JSON gains `orch_settles`.** The diff updates the envelope maps in `reportcli/cli.go` and `digest.go`, `reportcli/doc.go`, the envelope-key test in `weeks_test.go` and the report section of `docs/overview.md`. Covered.
- **The report flush's event text now names ids.** `dobbyengine/reportflush.go` writes it through `hubevents.ReportFlushWhat`. `reportengine/digest.go` reads it through `ReportFlushIDs`, and `reportflush_test.go` asserts it. No other reader of the old text exists. Covered.
- **An append now commits `digest.md` beside the record.** `hubevents/doc.go`, `record.go` and `docs/overview.md` are updated. The PATTERN background `pattern/PATTERN-hub-events.md:34` still says the append "commits the record file alone". Not covered (F2).
- **The replayer now claims `digest.md`.** No other replayer claims it: the board's `FabricReplay.Claims` takes only `README.md` and `project-*.md` at the root (`boardengine/replay.go:52-106`). Because every path of a new append's commit is claimed, the commit still replays by entry (`fabricengine/replay.go` `readCommits`). Covered.
- **`agentname` gains three roles** (`RoleArbiter`, `RoleTackler`, `RolePiecer`). They are used only in `importance.go`. Covered.
- **Notes gain the `triage_skip` field and `TriageSkipKey`.** Covered by the upsert keys, the upsert help in `boardcli/cli.go`, `boardcli/doc.go`, `boardengine/doc.go`, the replay field table and its test, `BriefTask`, `ListTasksBrief`, the `--text` render, `beamcli/dobbytriage.go` and `NoteView`. The only `NoteView` literal is `beamcli/dobbytriage.go:71`, which the diff sets. Covered.
- **The set of covered notes changes at `full`** (bug, enhancement and feature notes come in, and a flagged note stays out). `dobbyengine/doc.go`, `triage.go` and the triage section of `docs/overview.md` are updated. Three texts still say the old rule: the orch's triage stencil (`contracts/orchrole/role-triage.md:5` and `:18`), `contracts/orchrole/orch-role.md:42` and `README.md:68`. Not covered (F1).
- **D10's "whoever assesses a note at `full`, the orch … may set the flag", and "the orch … reads D8's digest".** No stencil wording tells the orch to set `triage_skip` with a reason, or to read `digest.md` or `lym report digest --important`. Neither `role-triage.md` nor `orch-role.md` has it. Not covered (F3).
- **Labels:** `boardengine` exports `LabelBug`, `LabelEnhancement` and `LabelFeature`, and `reportengine/landings.go` now aliases them. Covered.
- **`HaltChaseMin` in report options:** the CLI help and `reportcli/doc.go` are updated. Covered.
- **File-length ratchet:** the entry for `store.go` is lowered in `cmd/lym/filelength_test.go`. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit trailers:** the only trailer in the range is `Loosened-Check` on 3b0b07c1c. It names the test and a measured cause (each of the two commits saw 2 reads, one of them the settle records), and the check still counts status-file reads. No `Pattern-Departure` trailer is present.

**Findings**

- **F1 — MEDIUM, consistency.** Location: `contracts/orchrole/role-triage.md:5`.
  - The triage stencil still says a `[dobby triage]` line lists only notes "holding a type label `beam.triage_types` names".
  - At `full`, the diff now also covers bug, enhancement and feature notes, and leaves out a note whose `triage_skip` holds a reason (`internal/dobbyengine/triage.go:598-604`).
  - `role-triage.md:18` ("Its type label is the one `beam.triage_types` names") is stale in the same way. So are `contracts/orchrole/orch-role.md:42` and `README.md:68`, which call `beam.triage_types` "the type labels triage covers" with no `full` exception.
- **F2 — MEDIUM, consistency.** Location: `pattern/PATTERN-hub-events.md:34`.
  - The background says "An append holds the board's write lock and commits the record file alone before it releases the lock".
  - The diff now commits `digest.md` with the record (`internal/hubevents/record.go` `commit`, `CommitPathsHeld(commitMessage, []string{FileRel, DigestFileRel})`).
  - The background's Replay section also leaves out that the replayer claims and renders `digest.md` (`internal/hubevents/replayer.go` `Claims` and `Apply`).
  - `hubevents/doc.go` and `docs/overview.md` were updated, but this rule document was not.
- **F3 — MEDIUM, scope.** Location: `contracts/orchrole/role-triage.md`, the "A line stamped `full`" section.
  - D10 and the operator's added entry say that whoever assesses a note at `full`, the orch included, may set the skip flag with its reason, and that the orch reads D8's digest, where it may override a one-shot agent's call.
  - No stencil tells the orch it may set `triage_skip` through `lym board upsert` on a note it declines, or to read `digest.md` or `lym report digest --important`.
  - The orch is the only assessor this task seats, since the triage agent is out of scope, so without this wording nothing ever sets the flag in practice.
  - Evidence: `role-triage.md:1-30` has no `triage_skip` or digest wording. In `orch-role.md`, `digest` appears only at line 527, in an unrelated sense.

**Tool calls**

1. `grep` for production callers of `ComputeDigest`, for docs saying the record is "committed alone", and for files naming `triage_types` or `report digest`: the manifest had not covered callers outside the diff or the stencils and docs.
2. `grep` in `role-triage.md`, `orch-role.md`, `README.md`, `PATTERN-config-layers.md` and `PATTERN-hub-events.md`: to find the stale lines.
3. Read `role-triage.md:1-30`, `README.md:62-74` and `orch-role.md:36-48`: their wording was not in my context.
4. `grep` for docs listing the Bolt root's rendered files, and for readers of the flush event text: to check the rest of the set for the new file and the changed message.

I created no throwaway repositories.
