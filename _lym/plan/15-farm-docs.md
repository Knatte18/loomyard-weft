# Card 15 — farm-docs

**Prosa:**
- `//docs/gate-farm.md`
- `//docs/overview.md`
- `//docs/languages.md`
- `//docs/rust-hub.md`
- `//pattern/PATTERN-gate-farm.md`

**After:**
- `13-hub-drops-windows-script`
- `14-way-forwards-name-peer-start`

**Intent:** D18's step for the sections this part makes stale: the setup reruns per approval, the hub-side Windows script and the start by hand.

`docs/gate-farm.md`:
the opening and Pairing say the farm machine's own `lym` writes both root steps, that `lym peer start` in the distribution writes and prints them, and that `lym gate farm pair` writes no script and names `lym peer start` there;
the Windows script's list becomes `lym-farm-setup.cmd`'s steps, reached at `\\wsl.localhost\<distro>\…`, with no package, the logon task `lym farm logon` in place of the boot task `lymfarm SSH`, the discovery port on the tailnet address, the removal of earlier tasks, and its last step `lym peer start`;
the reboot passage says the logon task brings the farm back once the operator signs in, the units and lingering bring back the peer service and the own-user server, and a farm user's server starts from the first gate call as today, with D10's bounds (sign-in screen, a refused port proxy, lingering refused);
Peers says the policy holds each peer's key, the keys command answers sshd for the farm user alone, `authorized_keys` stays empty and root-owned, an approval, revoke, keep-off or serve needs no root step, a revoked peer's ports stay parked until the farm machine's next boot after the drop-in's root step (or `wsl --shutdown`), a key change parks the old ports, and a forward of a revoked peer ends within a minute;
the root step reruns only for a new revision, a package or a port, and `lym peer start` with `--ssh-port` and its WSL exception and own-user choice (`lym peer serve on --own-user` first) are described;
Serving peers as your own user says `lym peer start` writes the farm server's unit with its restart policy.
`docs/overview.md`, `docs/languages.md` and `docs/rust-hub.md`: the farm machine's setup script `pair` writes becomes the peer setup script `lym peer start` writes.
`pattern/PATTERN-gate-farm.md`'s background: root steps lie in the two scripts the farm machine's `lym` writes; forced-command logins come through sshd's keys command, `lym farm keys`, which the root-owned wrapper runs as the farm user, held by `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`.
