# Give the auto toggle of a beam a third value, inherit

A click on `auto` in a beam's status bar used to write `beam.autonomy` in that beam, and only a hand-run `--unset` made the beam follow its parent again.
The toggle now goes through off, on and inherit in a beam.
The prime has no parent, so its toggle keeps off and on.

- **Inherit** removes the beam's own value through `lym config beam --unset autonomy`.
  It never copies the parent's value, so a later change above reaches the beam.
  The message on the bar names the level then in force and where it comes from.
- **An inherited level** is drawn as `[auto]`, in the colour the same level has without brackets.
- **`lym beam autonomy`** has two new fields: `inherited`, and `from`, which names the place the level comes from.
- **A new beam** starts at inherit.
  A beam made under another beam forks its `beam.yaml`, with the parent's level in it.
  The first beam mark now drops that value, as it already drops the forked account keys.

## Design decisions

- Setting off or on in a beam that only inherits that same level now writes it as the beam's own.
  Before, the write was skipped because the level already matched.
  The prime's level always counts as its own, so the hub view's switch behaves as before.
- When no place sets a level, the template's default is reported as coming from the prime.
- `from` names a board project when that project's `run_settings` decide the level.
- A level set in the beam's local override file is left alone: a click to inherit then changes nothing and names the command that unsets it.
- The click still names the value it asks for, so a second click made before the bar redraws does not skip a value.
- `dobbyengine.OwnAccountFile` is now `OwnSettingFile`, since it also locates the autonomy key.

Existing beams keep the level in their own `beam.yaml`, since a forked value cannot be told from one set on purpose.
Click such a beam's toggle to inherit to clear it.

No test draws the new label or runs a click on a live tmux server; the format strings are compared as text.
To check by hand, click `auto` three times in a beam's session and watch the label, the colour and the message.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
