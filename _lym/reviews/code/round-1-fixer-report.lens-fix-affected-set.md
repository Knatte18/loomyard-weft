```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for F1 (abandoned literal), F2/F5 (moved lines and cross-references) and F3 (`releasedRunSettings` callers).

- **F1:** no findings. The only `"abandoned"` literal left in non-test Go under `internal` is the new constant at `internal/boardengine/draft.go:14`. I searched `internal` only, not the whole repo.
- **F3:** no findings. The only callers of `releasedRunSettings` are `rolerequests.go:94` and the test at `rolerequests_test.go:83`. Both pass the new `parentOf` argument.
- **F2:** no findings. The moved prohibitions now appear once, in `orch-role.md:278-279`, and not in `role-run-calls.md`.
- **F5:** LOW. `contracts/orchrole/role-triage.md:37` says "a draft task your Releasing notes pass takes" and doesn't name `role-autonomy.md`. This is the same phrase F5 fixed at `role-cold-agents.md:22`. The review didn't name it, and I haven't checked whether `role-triage.md` is itself one of the moved files.
- **Not checked:** F4, which has no set premise.

Tool calls:
1. A single grep across `internal` and `contracts` for the `"abandoned"` literal, the `releasedRunSettings(` callers and the moved phrases. My context lacked the whole-tree matches for these.

No throwaway repositories created.
