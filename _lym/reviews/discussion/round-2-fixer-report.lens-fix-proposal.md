```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (fix-proposal lens).

Proposals challenged: F1 (git-mode listing), F2 (pin in the state directory), F3 (installed-plugins record), F4 (1)–(4), F5 (tent refusal and same-key no-op), F6 (option b, the parsing probe), F7 (key-holder never installs).

1. **LOW: F7's key-holder rule leaves the tier-1 end-to-end criterion's setup unstated.**
   - Changed text: D6's install condition, "the machine holds no release key, since a key-holding machine is the signer and never installs an offered release".
   - Case: the tier-1 acceptance test has a listener holding the newer release (signed with the test key) push it, then a second listener "with the pin" install it. If both listeners share one machine's credential directory, the second one also holds the release key, never installs, and the test cannot pass.
   - Evidence: D3 keeps the key in `lymdirs.CredentialDirName`, which is per machine. The tier-1 criterion ("a listener holding a newer release pins the farm … a second listener with the pin is offered it and installs") does not say that each listener gets its own credential and state directories.
   - Fix: the criterion should say each listener runs with its own credential and state directories, the second holding only the pin.

2. **LOW: F4 (4), keeping `lymfarm.previous` past the first connection, turns a later probe failure of the running release into a permanent refusal of that release.**
   - Changed text: D4, "`updater.connected` … keeps the previous binary when it is an earlier release's `lymfarm`", plus the new fallback sentence "makes the earlier release the stored one … and records the failed release's build and serial as refused".
   - Case: release N runs and serves for days. A later start's probe of N fails for a cause other than the machine. The script then falls back to N−1, refuses N, and every holder stops pushing N until a deploy signs N+1.
   - Evidence: `probe_or_stop` (`internal/gatecli/pair.go:673-679`) stops only on exit 2, the machine cause. Any other failing exit returns 1, and the `for binary in "$server" "$previous"` loop then reaches the previous server.
   - Before the fix, `connected` removed the previous binary, so the same failure led to a bootstrap with no refusal.
   - This is the choice the reviewer offered and it holds. It is flagged because D4 never states that a release that served and later fails its probe is refused for good.

Checked and found sound:
- **F1:** the repository tracks no symlinks, so the content hash of a 120000 entry is never exercised.
- **F2:** `tentGuards` puts `userStateDir` in the guarded paths at `tenterreach.go:82`.
- **F3:** if the record is absent at the constant path, the plugin is skipped rather than lost.
- **F5:** a same-key no-op still leaves the newer-deploy way forward of D4.
- **F6:** the probe is placed on `lym` only; `lymfarm` has no tree-sitter.

Throwaway repositories created: none.

Tool calls:
- `git ls-files -s` filtered to mode 120000, plus `probe_or_stop` in `internal/gatecli/pair.go:673`. My context had neither which files the repository tracks as symlinks nor the start script's probe helper.
