# kwinplace never sees its script markers when the user has no per-user journal

`kwinplace-no-user-journal` · Task · bug, reed · running · Code-Burler-Review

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
