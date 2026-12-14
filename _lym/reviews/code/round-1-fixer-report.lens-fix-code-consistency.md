```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings and the sets it had to cover.

**Sets left unchecked or only partly checked**
- F1: I did not rerun the list of gated executors.
- F5: both broad searches for other universal gate claims overflowed, and I read only their previews. A narrower search of the gate files, the guard test, the package doc and the pattern files turned up no further four-check claim.

**Findings**

1. **MEDIUM**: the guard that `readHeadIntoIndex` names holds on neither of its call paths. This is F4's defect in a member that neither the review nor the fix covered.
   - **Changed text:** `pattern/PATTERN-fabric-boundary.md`, "Each such primitive meets a guard of its own … and its doc comment names that guard", with the example "nothing staged".
   - **Evidence:** `internal/fabricengine/destroy.go:1114` says "Its caller runs it on a worktree with nothing staged." Its only callers are `forkrecords.go:34` and `forkrecords.go:50`.
     - Line 34 runs on a `NoCheckout` worktree whose index is still empty, so git sees every HEAD path as a staged deletion.
     - Line 50 runs after `unstageTree` (line 42) has staged the removal of the runs root.
   - **Suggested change:** make the doc line "Its caller runs it on a worktree it just added with no checkout." It stays one line, so the file-length ratchet holds. Then drop the "nothing staged" example from the pattern's guard list, since no other doc comment I saw uses it. Add `readHeadIntoIndex` to the doc comments named in `_lym/landing/summary.md`.

No throwaway repositories created.

**Tool calls**
- Listed `destroy.go` executors, doc lines and primitives from line 1455 on; my context held only parts of that range.
- Searched for other texts that mention `destroy.go` or the gate rule; my context held only a two-phrase search.
- Searched for callers of the ungated index and ref primitives; my context did not have them.
- Searched more widely for universal gate or executor claims; the earlier phrase search could miss other wording.
- Searched the guard test, gate files and pattern files for such claims; the previous output was truncated.
