```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the six fixes agree with their sibling code, tests and docs, and cover each finding's whole set.

Findings whose set I left unchecked: none.

No findings.

Outside the fix's reach, not counted as a finding: `contracts/orchrole/role-beams.md:184` already told the orch to push a code tag by hand from the prime. The new exception sentence in `orch-role.md` covers only pushes that a refusal or notice names.

Tool calls:
1. Grep for `RawPushOwner|PushStep` in non-test Go: my context did not show every site that carries or passes on the clause.
2. Grep of `contracts`, `pattern`, `plugins` and `docs` for prime-push bans and "settings deny" wording: needed the twins of the F3 and F5 text.
3. Grep for raw delete and leftover-branch wording: needed the twins of the F2 text and any assertion on it.
4. Grep around `RawPushOwner` in `cleanupremotewarp.go` and `failedpush.go`: my context did not show whether those commands are delimited, which is the F6 set.
