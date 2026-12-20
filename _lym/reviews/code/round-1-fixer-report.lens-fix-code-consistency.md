```yaml
lens: fix-code-consistency
outcome: reported
```

fix-code-consistency: checking that the change set agrees with its surrounding docs, comments and callers.

Finding sets left unchecked: none. I reran the searches for F1 and F2 across Go and docs, and F3 is the single `placeTier` comment, which is updated.

1. **LOW**: `tools/deploy/doc.go` command doc, not updated though `tools/deploy/main.go` changed.
   - A signing production deploy now holds the machine-wide deploy lock from before the install until it exits, and gate calls read that lock to decide whether to wait for the release.
   - Lines 15-29 describe the signing deploy step by step (release gate, signing, listener restart) and mention neither the lock nor the calls that wait on it.

2. **LOW**: `docs/overview.md:425`, the `internal/netstate/` tree line.
   - It still reads "lym's resolver of the per-user state directory it hands to the release and peer packages".
   - The changed `internal/netstate/doc.go` says the package also owns the deploy lock.

3. **LOW**: `_lym/landing/summary.md`, `**Blast radius:** gatecli`, under the design bullet this fix added.
   - The added bullet says `internal/netstate` holds and probes the lock and `tools/deploy` takes it.
   - The change also touches `internal/lymdirs`, so the line now understates the reach.
   - `lym loom validate-description` accepted the file, and I did not check which forms the line allows.

The other grace and release-wait statements agree with the new code: `farmdoc.go`, `docs/gate-farm.md`, the `decideRoute` and `placeTier` comments, the `ReleaseWait` doc, the `beamsetting` doc and `PATTERN-lym-files`.

Tool calls:
- grep for `FarmFirstWait`, `ReleaseWait` and `RedialGrace` across code and docs: my context held only some of the sites.
- grep for release-gate, signing and awaits-release wording: needed to find other statements of the F2 claim.
- grep for `netstate`, `tools/deploy` and `listenerLeaser` in pattern and doc files, plus the deploy command doc: `tools/deploy/doc.go` was not in my context.
- `sed` and grep over `docs/overview.md`: its release-gate paragraph and tree lines were not in my context.

I created no throwaway repositories.
