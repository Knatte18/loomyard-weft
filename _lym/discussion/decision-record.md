## Goal

```markdown
Imported from [issue #445](https://github.com/Knatte18/loomyard/issues/445).

## What happens

On one Plasma 6 Wayland machine, window placement and `lym reed retile` never place windows into tiles.
The same lym places them correctly on another machine.

## Cause

`internal/kwinplace` reads its KWin script's marker lines only from the user journal of `plasma-kwin_wayland.service`.
On the failing machine the user has no user journal at all:

- `journalctl --user -u plasma-kwin_wayland.service` prints `No journal files were opened due to insufficient permissions.`
- `/var/log/journal/<machine-id>/` holds only `system*.journal` files, no `user-<uid>.journal`.
- `system.journal` is readable only by root and group `adm` (ACL `group:adm:r-x`), and the user is in neither `adm` nor `systemd-journal`.

The user is a domain (AD/SSSD) account with UID 1856216086 (0x6EA39C16).
systemd's `uid_for_system_journal()` (src/basic/uid-classification.c) returns true for `uid_is_container(uid)`,
and the upstream build defaults put the container range at 0x00080000..0x6FFFFFFF (`container-uid-base-min` 0x00080000,
`container-uid-base-max` 0x6FFF0000, plus 0xFFFF).
So journald files every message of this user, KWin's script output included, in the system journal,
and the user can never read it back. systemd here is 259 (Ubuntu 259.9-0ubuntu0.1).

Domain UIDs in that range are common with SSSD/AD ID mapping, so any such user hits this.
The user has no root and cannot change journald's config or join `adm`.

## Constraint

The fix lies in lym, never in the machine's setup.
On the failing machine the user's sudo covers only package tools, power, firmware and puppet:
not `journalctl`, not group changes and not journald's config.

## Idea

Give kwinplace a back channel that does not go through the journal, for example:

- the script calls `callDBus` on a session-bus name the running lym process owns for that run, carrying the marker lines;
- or detect that the user journal cannot be read before loading a script, and log one clear reason instead of retrying and timing out.

The second is worth doing either way, so the failure names its cause.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Back channel over D-Bus with godbus; the journal stays as fallback

Decision: Build the D-Bus back channel: lym exports one method on its own session-bus connection, passes its unique name into each script, and the script reports with callDBus. The dependency github.com/godbus/dbus/v5 is allowed. The journal read stays as the fallback when the bus connection or export fails. Also detect an unreadable user journal and fail the run at once with that reason when the bus channel is not available either, instead of timing out.

Rationale: Only a back channel off the journal makes tiling work for a domain user whose messages land in the system journal; godbus is the standard pure-Go D-Bus library. Keeping the journal as fallback limits the regression risk on machines where it works today, since the change can be proven live only by the hand-run contract test.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7ae50c -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run kwinplace-no-user-journal: Accept the gap; the change lands without a live tier-3 run, relying on the journal fallback the decision record keeps for exactly this reason.
  Follow-up work outside the run, filed as the board note kwinplace-no-use-followup-7ae50c (Prove the kwinplace session-bus back channel live).
<!-- /lym:ruling arbiter-r1-7ae50c -->

<!-- lym:ruling arbiter-r2-7a2aea -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 2 at Code-Bouncer of run kwinplace-no-user-journal: Accept the gap, as ruling arbiter-r1-7ae50c does; the change lands without a live tier-3 run, relying on the journal fallback the decision record keeps, and board note kwinplace-no-use-followup-7ae50c carries the live run.
<!-- /lym:ruling arbiter-r2-7a2aea -->
