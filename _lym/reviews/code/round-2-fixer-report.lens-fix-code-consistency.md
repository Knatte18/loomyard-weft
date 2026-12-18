```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F9 change set.

Findings whose set I left unchecked: none. F9 is the only finding. I checked its members: the module's mail sites, the constructors of `autonomyengine.Deps`, the relay's triage wiring, and the docs that state the routing.

LOW: the unchanged error text behind the new triage branch in `mailOutcome` (`internal/autonomyengine/handover.go`) now gives the wrong cause in one case.
- `ownLiveOrchStrand` (`internal/beamcli/dobbyrelay.go:218-229`) returns false when the worktree's orch is recorded but not live. The new `Deps.LineOrch` comment says so.
- `mailOutcome` turns that false into `errNoOrch`, "no orch strand is recorded". Its comment reads "errNoOrch is the error of a mail with no orch strand recorded".
- For a triage item whose orch is stopped, the returned `Err` therefore names a cause that may not be true.
- The review's `fix` asked to keep `errNoOrch`. Outcome kind and behaviour are correct; only the text and its comment are off.

I found nothing else that disagrees:
- The relay path already mails triage lines to `ownLiveOrchStrand(worktree)` (`internal/beamcli/dobbydeps.go:588`), so the summary's "as the relay did" holds.
- `docs/overview.md:1168` and `internal/beamcli/doc.go:39` are now true for the module's path too.
- `release_test.go` builds `Deps` without `LineOrch` but hands no line.
- `pattern/PATTERN-autonomy-module.md` and the overview's autonomy section say only "mails the orch", which does not contradict the change.

Tool calls (no throwaway repositories created):
1. grep of `contracts`, overview and package docs for module-mail wording: these docs were not in my context.
2. grep for `Deps` constructors and `Hand` callers, plus `beamcli/doc.go` around line 375: the full caller set was not in my context.
3. grep of the autonomy-module PATTERN, `role-intake.md` and overview around line 2694: not in my context.
4. grep for `ownLiveOrchStrand` and `handLeveledLine` wiring: needed to check the summary's "as the relay did".
