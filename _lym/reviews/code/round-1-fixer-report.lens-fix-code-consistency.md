```yaml
lens: fix-code-consistency
outcome: reported
```

Two twins keep the broad claim: `internal/shuttleengine/doc.go:199` and `docs/overview.md:840`.

**Task:** check through the consistency lens whether the F1 fix (`internal/tenting/tenting.go:17`, `internal/tenting/shelllevel.go:12`) left twins that still say the same thing.

**Findings**

- **LOW** — `internal/shuttleengine/doc.go:199`: "so no bash it starts takes itself for the outermost shell and reads the user's ~/.bashrc".
  - This is the broad claim F1 narrowed in `tenting.go`. An interactive bash still reads the file, so the claim is stale against the fixed package doc.
  - The review called this prose accurate because it describes the "outermost-shell route". That reading is arguable, since "no bash it starts" is unqualified.
- **LOW** — `docs/overview.md:840`: "so no bash inside takes itself for the outermost shell and reads `~/.bashrc`".
  - It has the same unqualified "no bash" wording.
  - The reviewer also judged it accurate, so both are borderline. Narrowing both to "no non-interactive bash on a socket" would make them agree with the fixed docs.

**Left as is:** the research docs, which mention only the symptom.

**Unchecked sets:** none. The F1 set (`bashrc`, `SHLVL` and "shell level" claims) was searched repo-wide, and the lint and gate passed in the parent.

**Tool calls**
1. One `grep -rniE "bashrc|SHLVL|shell level"` across the repo, to find twin claims. My context did not hold the other docs.

No throwaway repositories created.
