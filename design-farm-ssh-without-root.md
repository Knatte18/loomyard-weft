# Pair and start the farm without root SSH on the farm machine

`farm-ssh-without-root` · Note · enhancement, farm, gate

## Seen (2026-12-05, on septim)

The farm setup authorizes the hub machine's key for root on the farm distribution's sshd (`docs/gate-farm.md`),
and `lym gate farm pair` and `lym gate farm start` work over that root login.
Root in a WSL2 distribution can mount any Windows drive with drvfs and turn interop back on in `/etc/wsl.conf`,
and the setup script starts the distribution elevated at every logon,
so root there reaches the Windows files with the rights that start gave it.
Every process on the hub machine that can read the SSH key gets that root, every agent session included.
The orch mounted `C:\Code` read-only on septim over that login with no further grant.

## Idea

Pair and start the farm through a farm user of its own whose sudo grant names only the commands `farm start` and the farm's upkeep need,
such as mounting the RAM root and starting `lymfarm`,
and stop authorizing the hub's key for root.
Until then the setup script could write the hub key's line with `from="<hub machine address>"` and `restrict`-style options, if the verbs allow it.
