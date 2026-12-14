```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the round-2 edits to `_lym/discussion/decision-record.md` still agree with their sibling decisions, criteria and cross-references.

1. **MEDIUM:** a failed start probe with no fallback leaves the failed build unrefused, so the start can fetch it again.
   - Changed text: D4, "A start script whose probe of the installed release fails for a cause other than the machine, with no previous server to fall back to, treats the farm as holding no release."
   - Evidence: D4 says "A release whose `lymfarm` fails the farm's probe, or that a start rolls back from, is dropped and its build and serial recorded as refused". The new fallback sentence records the failed release as refused, but this one does not.
   - The next sentence of D4 has the bootstrap skip only "a build the farm's update record names as refused". The starting hub's build is the release's own build, so the fetch would bring back the build whose probe just failed.
2. **MEDIUM:** D6 still says a hand deploy on a linked machine is replaced by the next release, which the new key-holder rule contradicts.
   - Changed text: D6's install condition, "the machine holds no release key, since a key-holding machine is the signer and never installs an offered release".
   - Evidence: D6, unchanged, says "A hand deploy on a linked machine is replaced by the next release the farm offers, since every linked machine runs the one build."
   - D3 says "A machine is linked when it holds a key or a pin." So the key-holding machine is linked, and the new condition stops it installing that release.
3. **LOW:** D3 still describes a machine that holds both a key and a pin as a receiver, but D6 now never installs on it.
   - Changed text: the same D6 condition as item 2.
   - Evidence: D3, unchanged, says "A machine that holds a pin trusts only the pinned key, even when it also holds a release key". `trust` can still pin another key on a machine that already holds one, since only `key` refuses when a pin of another key is present.
   - Such a machine now gets nothing from its pin's trust, and no sentence says so.
4. **LOW:** the tier-1 end-to-end criterion was not updated for the installed-plugins record.
   - Changed text: D1, D6 step 2 and the tier-0 row now decide whether the plugin is installed from Claude Code's installed-plugins record.
   - Evidence: the tier-1 criterion, unchanged, has the second listener install "the plugin tree into its install and cache directories". Under the new D1, the plugin tree is installed only when that receiver's installed-plugins record names the plugin, and the criterion never says the test sets that record up.

I made no further tool calls and created no throwaway repositories.
