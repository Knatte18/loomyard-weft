```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points of the board entry (lens code-scope).

**Decisions** (the record holds no `Added after Discussion` entry)
- **G1:** read the lines each unpushed commit adds, in the same check, and refuse known, certain forms.
- **G2:** the refusal names commit, file, line and form, and never prints the secret.
- **G3:** a fixture that only looks like a secret has a way through that the repository records.
- **G4:** the orch and the exempt sessions get a push that passes the check.
- **G5:** no git commit hooks.
- **G6:** rewrite the `docs/security.md` item to what is left.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| `internal/secretform`, with its leaf test and leaf-pattern rows | G1; the fingerprint is G3 |
| `gitrepo.AddedTexts`, and the text half of `secretfiles.go` | G1 |
| Check extended to records and board: `readUnpushed`, `pushRetriedTip`, `pushCheckedTip`, rescue, owner archive, archive tag, `runPush`, take-over push | G1 ("a run's records included") |
| `SecretText`, `SecretKeys`, `SecretFileError` and way-forward wording | G2, G3 |
| `fabric.secret_fixtures`: config, template and fingerprint validation | G3 |
| `PushArgs`, `HandPush`, `lym fabric git-push` | G4 |
| Raw-push row on for every session, new `hand-push` row, `AllowPush` now meaning the checked verb | G4 |
| `HandPush` working outside a hub | Forced by G4, since a raw push is now refused everywhere |
| Role guard passes `git-push` | Forced by G4, for the exempt shuttle run |
| `fabriclayout.HandPush` replaces `RawPushOwner`; way-forward texts, role contracts and refusal spec | Forced by G4 |
| Remote-refs lock exception, pinned-method list, deny counts, file-length ratchet, `overview.md`, command help | Forced by G1 and G4 |
| "Secret file" reworded to "secret" in comments and notices | Forced by G1 |
| `docs/security.md` | G6 |
| Rule "A role needing a push gets a lym verb that runs the check, never the exemption" removed from `PATTERN-fabric-boundary` | None: finding 3 |

**Decisions and what builds them**
- **G1:** built, except the clone seed push (finding 2).
- **G2:** built.
- **G3:** built inside a hub, not outside one (finding 1).
- **G4:** built.
- **G5:** kept; the diff adds no hook.
- **G6:** built.

**Findings**

1. **MEDIUM, scope, `internal/fabricengine/handpush.go` (`HandPush`, the `load` branch).** A harmless fixture has no way through in a repository outside a hub.
   - There `HandPush` checks with an empty `Config{}`, so no fingerprint is ever accepted.
   - The refusal still says the text passes once `fabric.secret_fixtures` lists its fingerprint, set "from the prime worktree". Outside a hub that step does nothing.
   - The raw push is refused in every session too, so an orch is left with rewriting the commits.
   - Fix: give such a repository a recorded way through, or leave the fixture clause out there and say what to do instead.
   - Evidence: `internal/fabricengine/handpush.go:22-26`; the `if texts` clause of `SecretFileError`, `internal/fabriccore/secretpush.go:66-69`.

2. **LOW, scope, `internal/fabricengine/destroy.go` (`pushCloneSeed`).** The seed of a `--single-repo` clone pushes a records branch and a board with no secret check.
   - The diff's own rule text says "A push of a code, records or board branch" is checked, and "A new push path runs the check on the commit it sends". `docs/security.md` does not list the seed as left over.
   - I did not read what the seed commits hold. If only text lym generates, the risk is small, and naming the exception would settle it.
   - Evidence: `internal/fabricengine/destroy.go:1704` and `:1723`; `pattern/PATTERN-fabric-boundary.md`, "Weft commits".

3. **LOW, scope, `pattern/PATTERN-fabric-boundary.md` ("Weft commits").** The diff drops the rule "A role needing a push gets a lym verb that runs the check, never the exemption", and no goal point asks for that.
   - The first half is now met by `git-push`. The second half still matters: it kept `AllowPush` from being handed to further roles.
   - The new text says who has the exemption, but not that no other role may get it.
   - Fix: restore it in the new terms, for example that a role needing a push gets its own lym verb and never `AllowPush`.
   - Evidence: the removed line in `diff/020-pattern.diff`, hunk of `PATTERN-fabric-boundary.md`.

**Tool calls:** none. **Throwaway repositories:** none created.
