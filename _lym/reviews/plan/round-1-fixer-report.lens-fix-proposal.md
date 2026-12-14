```yaml
lens: fix-proposal
outcome: reported
```

Checking the reviewer proposals carried out as proposed (F1, F4, F6, F7, F9, F10, F11, F13, F14) for cases where the proposal itself is wrong.

**LOW: F10, card 2 `WriteRelease` line ("a release directory with no manifest counts as empty, for the serial floor (card 12) and for `Decide` (card 8)")**

Removing the manifest first loses the receiver's serial floor when a write dies part way, so an older release can then be installed over a newer installed `lym`.

- **Case:** the release directory holds M, and the machine installs N > M. Card 8's step 4 dies after `WriteRelease` removes M's manifest.
- **State left:** `lym` is still M's, because step 5 renames it last. `lymfarm` and the plugin are N's, and `ReadRelease` reports no release.
- **Result:** an offer of L < M, for example from another hub's farm, passes `Decide`'s "serial below the release directory's" check. `Install`'s second `Decide` passes it too, and L's older `lym` replaces M's.
- **Rule broken:** D6 says to install only when "the serial is at least the installed release's". The text the fix replaced kept M's manifest, and so the floor M, in this case.
- **Reach:** it needs a death inside step 4 and then an older offer before N is offered again.

The other proposals held up: I built no breaking case for F1, F4, F6, F7, F9, F11, F13 or F14.

Tool calls: none.
