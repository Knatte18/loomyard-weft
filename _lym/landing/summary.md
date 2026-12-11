# Reed status bar: action row on its own line, a button per autonomy level

Reed's status bar had grown crowded on its third line, which held the follow button, the Slack, RC and away toggles, the autonomy toggle and the whole configured action row.
The autonomy toggle also stepped off, halts, full and back to off on each click, so reaching a level could take two clicks and pass through a level the operator did not want.

## What changes

- **The bar has four lines.**
  Line 3 (`statusFormatToggles`) keeps the follow button, the slack toggle, the RC button, the away toggle and the autonomy buttons.
  The action row moves to line 4 (`statusFormatActions`) on its own, so a long row of configured buttons no longer pushes the toggles off the bar.
  Lines 1 and 2 are unchanged.
  `windowsize.go` now holds the lines in one list, `statusFormats`, and pins each as the `status-format` of its index;
  the session's `status` option is the length of that list, so the line count and the formats cannot drift apart.
- **Autonomy is three buttons.**
  After a plain `auto` label the bar draws `off`, `halts` and `full`, each its own user range named by its state word (`autonomy-off`, `autonomy-halts`, `autonomy-full`).
  Only the current level's button is lit: off white, halts green, full red, keeping the red that makes a hub left at full stand out.
  They are drawn, as before, only in a prime's or a beam's session, from the pushed `@lym_autonomy_state`.
- **A click sets the clicked level.**
  The click binding dispatches on any range starting `autonomy-` and passes the clicked range name to the hidden `beam autonomy-set <button>` verb, which replaces `beam autonomy-step`.
  The verb maps the button to its level and writes it through `config beam --set autonomy=<level>`, as before under a per-worktree lock with a read-back that names a winning local override.
  A click on the level the orch already reads writes nothing, so it makes no config commit.
- **Renames that follow.**
  `reedengine.AutonomyToggleOff/Halts/Full` become `AutonomyButtonOff/Halts/Full`, since each word is now both the state-line word and its button's range name.
  Package docs of `reedengine`, `reedcli` and `beamcli`, and `docs/overview.md`, describe the buttons and the new verb.
- **Tests.**
  `bar_test.go` pins the exact autonomy buttons and that line 4 holds the action row alone.
  `windowsize_test.go`, `bindings_test.go` and `panebin_test.go` pin the four pins, the `autonomy-*` click dispatch and the new click line.
  The real-client click test clicks the action row on line 4.
  The `beamcli` unit test pins the button-to-level map, and its integration test clicks full, full again, halts and off from a beam and checks the prime is untouched.
  The four `tmuxrec` session recordings carry the new `status-format[2]`, the added `status-format[3]` and `status 4` in the calls reed sends; no recorded answer changes.

## Design decisions

- **Which line splits.**
  The bar already had three lines, and the crowding was on the third alone, so that line is the one spread over two rows: state-showing toggles on one, action buttons on the other.
  Lines 1 and 2 were left as they are.
- **An `auto` label before the buttons.**
  Three bare words `off halts full` would not say what they set, so a plain, unclickable `auto` precedes them.
- **The button word doubles as range name.**
  Reusing the pushed state words as range names keeps one set of words; each stays within tmux's 15-byte limit for a user range name.
- **The recordings were edited, not recorded again.**
  Only the calls reed sends changed, and tmux answers each of these `set-option` calls with nothing, as already recorded.

## To check by hand

- On a live hub, attach a prime or beam session and click each autonomy button: the clicked level lights at once and the outcome message names it.
- A task's session shows line 3 with follow, away and no autonomy buttons; a session with no configured buttons shows an empty line 4.

## Merge danger

**Door:** two-way
**Blast radius:** reed

A running tmux server keeps the status formats, the click binding and the click line an older build pinned until the first reed operation of this build re-pins them, such as an attach.
Until then the bar shows the old three lines and the old autonomy toggle, whose click runs the removed `beam autonomy-step` and changes nothing.
A revert restores the toggle and the step verb the same way, at the next reed operation of the reverted build.
