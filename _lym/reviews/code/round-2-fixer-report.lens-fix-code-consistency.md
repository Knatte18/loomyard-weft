```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency check of the F1 edit to `contracts/specs/gate-timed-host-spec.md`.

Findings whose set I left unchecked: none.

No findings.

- The search of `contracts`, `internal`, `cmd` and the three docs I named found no other text telling a session to rerun a comparison with `--host local` after a farm failure.
- The new sentence agrees with line 8, the lines on when the farm cannot run a side, and the one-repeat and call-limit lines.
- Line 42 of the change description, "No way forward of a farm failure names `--host local` any more", is consistent with the spec as changed.

Tool calls: one `git grep` for rerun and fallback wording, because the parent's earlier search matched literal phrases only and could miss other wording. I created no throwaway repositories.
