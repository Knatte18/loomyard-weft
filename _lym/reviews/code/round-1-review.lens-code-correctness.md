```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function or branch the diff adds or changes on concrete inputs.

**Each function or branch, the case I ran, and the result**

- `waitedNote`:
  - With empty `dependsOn`, it returns `""`. Correct.
  - With a dependency on an open note (`unlisted`), it returns `unlisted`. Correct.
  - With a dependency on a slug the board does not hold, it returns `""`, so the wait is carried. Correct.
  - With a dependency on a note in a done status, it returns `""`. Correct.
- `judgeTriageRemove`:
  - Folding `note-dependent`, which waits on the note `unlisted`, is refused with "waits on the note". Correct.
  - Folding a note that waits on the bundle's own kept note is refused, because the kept note is still a note in `before`. This is consistent with the rule that a note waiting on a note stays a note.
- `judgeTriageCreate`:
  - A single-note upsert of `dependent` keeps `depends_on` `[waiting]`, so no `depends_on` change is judged, and it passes. Correct.
  - A merge whose payload has `depends_on` `[waiting]`, taken from the folded `dependent`, passes because it is a subset of `waits`. Correct.
  - A merge payload naming a wait that no note carries reaches `default` and is refused. Correct.
  - A note whose `depends_on` is empty takes the old path. Correct.
- The new `judgeTriageChange` branch (task to task):
  - With `Releases` false, any change to a listed task now gets the "stay drafts" refusal. It used to get the "gone" refusal. Correct.
  - A task outside the listing is caught first by `triageOutsideRefusal`. Correct.
- `judgeTriageRelease`:
  - `SetDeps` followed by `SetStatus(nil)` on the draft `made` changes `depends_on`, `status` and `released`, and passes. Correct.
  - `SetStatus(nil)` on `made-feature` is refused with "leave it a draft". Correct.
  - `SetStatus("")` on a draft reads draft again after the draft rule, so it is a no-op and passes. Correct.
  - A status change on a task that is not a draft, such as `running` to null, is refused. Correct.
  - A title change reaches `default` and is refused. Correct.
  - `SetDeps` on a listed task that is already released or running passes. The guard checks the listing, not "a task it made", which is looser than what `triageWrites` claims (see NIT below).
- The `lym board set-status` path:
  - For a task, the CLI calls `SetStatusReleasingProject`, which falls through to the plain `SetStatus`. Correct.
- `startTriageAgent`:
  - With `triage-agent-darn` at lym and `triageReleases` true, the release write is appended, the items word their waits, and `Releases` is set in both the state and the record. Correct.
  - With `release-draft` overridden to operator, `releases` is false: no release write, no waits in the items, and `Releases` is unset in the record. Correct.
- `settleTriageAgent` with `Releases` set:
  - A board read where `alpha` has a null status reports "tasks released: `alpha`". Correct.
  - If `Deps.Tasks` errors, the line reads "tasks released: none" (see LOW finding 1).
- `triageTasksReleased`:
  - A task the board still reads as a draft is left out. Correct.
  - A task with status `running` or done counts as released. Acceptable.
  - A report naming a task slug that is missing from the board is left out. Correct.
- `triageHandOnLine` with `Releases` set and `alpha` already released (null status, as in the test fake): it still asks the orch to release `alpha` (see LOW finding 2).
- `triageReleases`, `sweepLine` and `triageLine`: rename only, behaviour unchanged. Correct.

**Findings**

1. LOW, design. `internal/dobbyengine/triageagent.go:420` (`settleTriageAgent`) and `triageTasksReleased` at about line 814.
   - When the board read fails, or `Deps.Tasks` is nil, `triageTasksReleased` returns nil. The settle line then tells the orch "tasks released: none", which states something unknown as a fact.
   - The failure goes only to the log, so the orch is told the agent released nothing when it may have released every task.
   - Evidence: the `return nil` branches in `triageTasksReleased` (diff 005, at about line 815 of the new file) and the append at line 420.
2. LOW, design. `internal/dobbyengine/triageagent.go` `triageHandOnLine`, at about lines 593–613.
   - With `agent.Releases` set, the hand-on lists every task in `made` and asks the orch to release each one, including tasks the agent already released.
   - That contradicts `internal/dobbyengine/doc.go` ("a hand-on asks the orch to release the agent's tasks still drafts") and `docs/overview.md`.
   - The function's own doc comment still reads "Where the orch releases the tasks the agent made", which is stale.
   - The orch's rule "Release only a task that is still a draft" in `contracts/orchrole/role-triage.md` limits the harm.
   - Evidence: `triageHandOnLine` loops over `made` with no status filter. In the test fake at `triageagent_test.go:274`, `alpha` has a null status, yet the hand-on row at line 243 expects the release ask for `alpha`.
3. NIT, design. `internal/boardengine/triageguard.go` `judgeTriageRelease`.
   - The release write lets the strand change `depends_on` on any task of its listing, at any status, including one that is already released or running, or one another writer made from a listed note.
   - `triageWrites` and the doc describe it as "a task it made".
   - Evidence: the `case "depends_on", "released":` arm in `judgeTriageRelease` has no status or origin check.

**Tool calls**
- `replay.go` replay fields, the `boardcli` set-status call site and the dobby draft-offer references: needed to confirm which fields a release write changes and which board method `lym board set-status` reaches. My context lacked both.
- `projectrelease.go`: needed to confirm that `SetStatusReleasingProject` on a task falls through to the plain `SetStatus`, so the triage guard judges the release write correctly. My context lacked its body.

I created no throwaway repositories.
