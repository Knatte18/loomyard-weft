```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers every member of each finding's set.

**Sets left unchecked:** none of those I searched. F2's role list matches the seven agent specs started through the dobby's shuttle. I did not rerun F4's search beyond `StartSession` callers, so any start that records its strand late through `Start` or `StartGated` is unchecked. The review excluded run step agents and the orch.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, the change description, was not updated and now contradicts the change.
   - Line 38 still lists as a limit that a describer in a beam with no dobby "is not looked for". `dobbyCutOffStarts` now looks there (F3).
   - Lines 12-13 give the covered agents as intake, triage, board-tidy, describer, piecer and reflection. The answerer (F2) is missing, and so are the Sampler-Session and PR-Review sessions, which their rows now end (F4).
   - Line 12 says the fix covers agents "that runs in a dobby's worktree", but it now also covers driven beams' worktrees.
   - Line 17 says the lock is held "until the session has its prompt". F5 corrected that claim in the code comments to "until the start has finished".

   If you edit it, `lym loom validate-description` has to run afterwards.

2. **MEDIUM**: in `internal/dobbyengine/cutoffstart.go`, the new comment on `cutOffStartRoles` states something the code does not do.
   - It reads "the cold agents that a dobby's own processes start".
   - The triage agent in that list is started by `lym board triage start`, not by a dobby (`internal/beamcli/dobbyagents.go:32-33`: "The agent, which `lym board triage start` starts, runs in the worktree").
   - The intake agent is also started by `lym board intake start`, which is the case the change was made for.
   - The old wording, "run in a dobby's worktree", was true. Something like "that run in a dobby's worktree or a driven beam's, and that no other process resumes" would hold.

Tool calls:
- Grep for shuttle construction and `Role:` specs, to check F2 and F3's set; my context lacked the full list.
- Grep for cut-off and "has its task" wording across docs and contracts, to find F5 and F8 twins; my context held only the edited sites.
- Grep for `StartSession` callers and package docs, to check F4's set; my context lacked the callers in this form.
- Read `_lym/landing/summary.md` and part of `internal/loomshed/doc.go`; neither had been read before.
