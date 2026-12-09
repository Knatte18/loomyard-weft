## Goal

```markdown
Imported from [issue #426](https://github.com/Knatte18/loomyard/issues/426).

## Seen

`lym beam merge-parent hpc-models-comparison` filed `hpc-models-comparison-merge-in`, a full darn task:
Worktree-Create, Darn-Write, a Code-Review perch (`max_bounces: 1`, `hard_max_bounces: 4`), Describe and Finalize.
The beam held no commits of its own: its tip was an ancestor of `main`, and `main` was three commits ahead.
A fast-forward of the beam branch to `main` would have done the same, with nothing to merge, settle or review.
The operator's view: taking a simple change from the parent into a beam should not need a big task.

## Workaround

None; the darn task runs.

## Expected

`lym beam merge-parent` checks the beam against its parent first:

- When the beam's tip is an ancestor of the parent, it fast-forwards the beam branch, after the gate when the hub wants one, and files no task.
- When the merge has no conflicts, it lands the merge as a light run without the Code-Review perch,
  since the beam's own pull request reviews the merge again.
- Only a merge with conflicts files the darn task it files today.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-09): Keep PATTERN-landing: no verb-side fast-forward

Decision: Option 1: a beam behind its parent and a clean merge both file the light merge task with the Code-Review perch off (Code-Review budget 0); its Finalize lands the merge, a pure fast-forward when the beam is behind. Only a conflicting merge files today's task with the perch on. The entry's 'files no task' is dropped.

Rationale: Narrower reading: keeps the binding PATTERN-landing rule that a local parent branch moves only in a run's Finalize under parentlock, and needs no new gate setting; the cost the issue names is mostly the review perch, which this removes.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-df6e54 -->
- Ruled by arbiter on 2026-12-09, on finding F1, at round 1 at Code-Bouncer of run merge-parent-fast-forward: Option (a): keep the merge commit a beam only behind its parent gets at landing; the fixer drops every fast-forward claim (internal/beamcli/doc.go:194, internal/beamcli/mergeparent.go:32, internal/beamcli/cli.go:283-284, the change description) and says the landing brings the parent in by a true merge commit, as for any merge; the record's 'a pure fast-forward when the beam is behind' clause is read as not built and not required.
  Follow-up work outside the run, filed as the board note merge-parent-fas-followup-df6e54 (Fast-forward a beam only behind its parent at landing).
<!-- /lym:ruling arbiter-r1-df6e54 -->
