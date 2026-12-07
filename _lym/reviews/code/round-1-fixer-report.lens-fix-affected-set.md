```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 fix covers every member of the set behind its premise (what the diff can break).

Unchecked findings: none.

no findings

`autonomy` covers the changed behaviour: the release in `internal/autonomyengine`, its wiring in `internal/beamcli/dobbyautonomy.go`, and the triage wording in the two `contracts/` files. The other changed files are the additive `board` key in `internal/boardengine`, a test and docs.

Throwaway repositories created: none.

Tool calls:
- `git diff --stat` from the merge base to HEAD: my context had no full list of the branch's changed files.
