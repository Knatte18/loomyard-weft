# Keep the farm machine copy of the Windows setup script current

`farm-setup-script-stale-copy` · Task · enhancement, farm · draft

## Seen

The Windows farm setup script, `lymfarm-setup.cmd`, is written on the hub's machine
under `farm-machines/<host>-<port>/` in the per-user lym state directory.
The operator copies it to the farm machine by hand and runs that copy after every reboot.
Nothing tells the operator when the copy on the farm machine is out of date.

On 2026-12-16 the copy on septim came from before 9ef51765f.
Its step 5 still wrote its own sshd drop-in and an `authorized_keys` line for the farm user with no forced command.
A run after the next reboot would have reopened what the peer setup script had just closed.
`lym gate farm pair` wrote a current script on the hub's machine, but moving it to the Windows host is manual work.

## Idea

Let the farm machine get its current setup script without a hand copy.
Possible ways:

- A small fixed launcher on Windows that fetches the current script from the distribution before it runs,
  for example from a path the peer setup script writes.
- A version stamp in the script that a pairing compares with the hub's,
  naming the stale copy and the way forward when they differ.
