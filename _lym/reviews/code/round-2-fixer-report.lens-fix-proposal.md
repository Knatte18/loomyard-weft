```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal the fixer carried out, which resolves `LYM_STRAND_NAME` to a GUID through reed's state and then looks the account up by GUID.

no findings

Cases I built against the proposal, none of which breaks it:
- **Two live strands under one name:** this cannot happen. Reed refuses a name another strand already holds (`internal/reedengine/strand.go:230`, "strand name %q is already held by strand %s"), so the name-to-GUID step is unambiguous. A dead strand's record under that name keeps its own GUID and is never matched.
- **Session strand held in a different worktree's reed state** (for example an orch running a gate for another worktree): the lookup misses and falls back to a fresh launch's account. The old lookup by name over the same anchor's run directory root missed in the same case, so nothing got worse.
- **Code run between `AddStrand` and `saveRunState`:** the strand is in reed but has no run.json yet. The lookup misses cleanly and takes a fresh launch's account, as before. Because `findRunByStrand` now skips a directory with no run.json, a run that is still starting no longer makes the lookup refuse.
- **Unreadable reed.json:** a tented code run from a session now refuses when the policy declares `account_dir`. It used to ignore reed.json entirely. This is a deliberate fail-loud at a record the lookup now depends on, and `LoadState`'s error names both ways forward.
- **Dropping the `ended` check:** this is sound, because a GUID identifies one strand, and an opened session's `strand.json` holds the GUID that `AddStrand` minted.

No throwaway repositories created.

Tool calls:
1. Grepped for where `agentname.StrandNameEnv` is set and for reed's name-uniqueness rule. My context had neither whether reed allows duplicate live names nor the source of the env value.
