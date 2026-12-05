```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's change set (scopekind.go comment, summary.md bullets) for consistency with its surroundings.

**Finding 1: MEDIUM.** The new summary bullet "Harden-Burler-Fix (`harden-burler-fix`) … Its call passes `--no-carry`, so it never reuses a pass" is false.
- `--no-carry` is added in `hardenLiveArgs` (`internal/loomcli/hardenwiring.go:248-249`), which builds the live-run call. It does not build the `harden-burler-fix` verify call.
- The `harden-burler-fix` call carries no such flag. `internal/loomcli/wiring_harden_integration_test.go:87` pins it as `lym gate test --wait --gate harden-burler-fix ./tools/...`.
- `internal/shedrecipe/entries_harden.go:19,38` names `harden-burler-fix` as the verify gate key.
- So `harden-burler-fix` goes through ordinary carry and hub reuse like the other verify gates. The no-carry exception belongs to the harden live call, key `gates.harden-live`.
- The review's own fix text had this wrong, and the fixer applied it as proposed. The review's prose says "Harden-Burler-Fix … which pass `--no-carry`", with the same error.
- The edited text is the Harden-Burler-Fix bullet in `_lym/landing/summary.md`.
- Suggested correction: say that `harden-burler-fix` reuses a pass like the other verify gates, and that only the hardener's live run passes `--no-carry`.

**Finding 2: LOW.** The summary now says Harden-Burler-Fix never reuses a pass, so the sentence "The exceptions are Harden-Burler-Fix and the red-first .NET checkout" in the review's reasoning does not match the code. This is the same root cause as finding 1 and needs no separate fix.

**Checked, no finding:**
- The `scopeCall.green` comment agrees with `diffBaseGroups` reading the field. The grep found no sibling comment still saying "worktree's green record".
- The other new bullet, Webster's `final` and `round` gates, uses gate key names consistent with the `webster` and `webster-fix` keys in `gateslot/tiers.go:209`. I did not verify that `final` and `round` are the key spellings used there. `pattern/PATTERN-gate-slot.md:96-117` was not read, so those two names rest on the review's word.

**Calls made:**
1. `grep` for `worktree's green record|harden-burler-fix` and `--no-carry` in `hardenwiring.go`. Reason: my context lacked how the harden call is built.
2. `sed -n 225,262p internal/loomcli/hardenwiring.go` plus a `grep` for `hardenVerifyGateKey` and `VerifyTreeScope`. Reason: to see which call `--no-carry` belongs to.
3. `grep` for `hardenLiveArgs` and `harden-live`. Reason: to confirm `hardenLiveArgs` serves only the live run.

No throwaway repositories created.
