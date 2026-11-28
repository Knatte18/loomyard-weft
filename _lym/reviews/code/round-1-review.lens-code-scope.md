```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the amended entry's decisions, and each decision to the changes that build it.

**Decisions**
- **G1 (Goal, Seen).** For a Master friction note, the way forward restores it to the records commit, which deletes the note, and `accept-audit` refuses while the note differs. Built by C1, C2 and C3.
- **G2 (Goal, Idea).** The parent-write audit admits every path in `masterNotePaths`. This point is overtaken by A1 (already on main, 20d3c9ee1), and no change needs to build it. The summary's Design decisions says so.
- **A1 (Added after Discussion, parent).** For a path under the friction directory, the way forward must not tell Master to delete the note (no rm). It must name keeping the note and restore only the paths outside the friction directory. A test row must pin the wording. Built by C1, C2 and C6. One part is partial: see finding F1.

**Changes**
- **C1.** `pendingPathsWayForward` gets a friction branch and `noteKeptFriction` (`runlevel.go:1302-1322`, `findingtext.go:39-41`). This is the pending way forward for run entry and run exit. A friction note gets the note "kept as written" and no restore, and only the other paths reach the restore. Traces to A1 and G1.
- **C2.** `splitRecordsSidePaths` drops a changed friction note, and `isFrictionNote` is new (`findingtext.go:221-265`), so `AcceptPendingAudit` accepts the note. Traces to G1, which names the refusal as part of the defect. It is also forced by C1: C1's way forward ends in `lym webster accept-audit`, and that step would strand Master if accept-audit still refused. Licensed.
- **C3.** `Geometry.FrictionDir` is added (`geometry.go:58-61`), and the hub geometry sets it (`hubgeom/webstergeom.go:24,41`). Forced by C1 and C2.
- **C4.** Doc comments change in `auditledger.go:95-96`, `doc.go:152-153`, `runlevel.go:1279` and `findingtext.go:221-224`. Forced: each comment describes the changed behaviour.
- **C5.** The `accept-audit` help text adds "A changed friction note there clears as written; never restore it." This line is forced by C2. Commit a58184bba also drops "which moves HEAD back to that head" and "so a repeated call is harmless". Those cuts are forced as well: the added line pushed the Long text past `maxLongBytes` (`cmd/lym/clitree_test.go:280`). So C5 is no scope finding. Whether the cut loses information a caller needs belongs to the other lenses.
- **C6.** `TestAcceptPendingAudit_RecordsSidePath` gains a `frictionDir` field, a `wantNote` field and three rows (`suspect_test.go:466-566`). Traces to A1's test-row ask.

**Findings**

- **F1 — severity LOW, class scope.** Location: `internal/websterengine/auditledger.go:173-175`.
  Summary: A1 asks the way forward to name keeping the note, and the `accept-audit` refusal does not. Take a finding that names a friction note and another changed records-side path. The refusal restores only the other path and says nothing about the note. The pending way forward does name it, through the "kept as written" note in its findings clause (`runlevel.go:1317-1318`).
  Evidence: `auditledger.go:151` and `:174` build the refusal from `recordsChanged` alone, and `splitRecordsSidePaths` (`findingtext.go:238-243`) drops the friction path without returning it.

No change traces to no decision, and no decision lacks a change apart from the partial gap in F1.

Tool calls:
1. `git show a58184bba --stat` and a grep for the help-length cap test. My context did not show why that commit cut the unrelated help wording, and I needed that to judge whether C5's cuts were forced.
