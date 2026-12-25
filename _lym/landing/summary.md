# Start the farm on Windows only when the operator starts it

The Windows setup script registered two scheduled tasks that started a stopped WSL distribution, and with it the farm.
`lym farm logon` did so at every logon.
`lym tailnet feed` did so each minute, so WSL also came back after the operator had stopped it.

On a machine that runs tier runs, the script now registers no scheduled task.
It writes `%ProgramFiles%\lym-farm\farm.ps1` and makes the desktop shortcut `Farm on-off`, which runs it as administrator.

- With the farm off, the shortcut starts WSL, points the SSH port and the discovery port at it,
  and then opens the farm window, which keeps WSL running.
  It waits up to 30 seconds each for WSL's address and the host's tailnet address,
  since neither may be there right after a start of Windows.
  It hands WSL the tailnet status each minute while that window is open.
- With the farm on, the shortcut asks and then runs `wsl --shutdown`.

On a machine that only sends, the script registers the task `lym tailnet feed` anew,
with a minutely trigger and no logon trigger, to run `%ProgramFiles%\lym-farm\feed.ps1`.
It checks `wsl.exe --list --running` first and does nothing while the distribution is stopped.
It also points the discovery port at WSL when WSL's address has changed, which the logon task did before.

Both forms first remove the two tasks an earlier script registered.
The script's revision rises to 5, so `lym peer start` names it as lacking until the operator has run it again.
The messages and `docs/gate-farm.md` that told the operator to run the logon task now name the shortcut.

## Design decisions

- `farm.ps1` and `feed.ps1` lie under Program Files because they run with administrator rights,
  and only an administrator can write there.
- The task `lym tailnet feed` now runs with the highest privileges, which `netsh` needs to point the discovery port.
  The earlier task had no elevated run level.
- `wsl.exe --list --running` starts nothing according to WSL's source (microsoft/WSL, commit `0629695b`):
  it only enumerates the registered distributions and the running instances.
- The feed checks that the distribution runs right before its call into it, so a stop in the instant between the two could still start WSL once.
  Turning the farm off through the shortcut ends the feed first.
- The farm window opens only when the SSH port is set, so an open window means a farm that can be reached over SSH.
  A discovery port that could not be set does not hold the window back, and the feed sets it later.
  After a failed step the shortcut's own window stays with the error.
  When no farm window opened, the next double-click tries the start again.
- The firewall rule of the SSH port keeps its old name, `lym farm logon <port>`,
  so the rule of an earlier port is still found and removed.
- The setup script turns the farm on once itself, since it needs WSL running and the operator has just started it.
- A farm distribution started another way, as with a WSL terminal, gets neither the ports nor the feed until the shortcut runs.
- Both host scripts append their errors to `%ProgramData%\lymfarm\farm.log`.

## To check by hand

None of the PowerShell or batch code has run on Windows; the tests check the rendered text only.
On a farm machine, run `lym peer start` in the distribution and then the new Windows script, and check that:

- both scheduled tasks are gone, and WSL stays stopped after a logon and for some minutes after `wsl --shutdown`;
- the shortcut asks for administrator rights, turns the farm on, also within a minute of a start of Windows,
  and on a second run turns it off;
- closing the farm window with its X ends the feed and stops the farm;
- with `tailscale` installed but not connected, the shortcut still opens the farm window;
- with WSL stopped, after `wsl.exe --list --running --quiet`, `wsl.exe --list --verbose` still shows it stopped.

A shortcut already named `Farm on-off` on the desktop is replaced.
On a machine that only sends, check that the task shows no window and feeds a running distribution.

## Merge danger

A revert does not bring back the tasks a run of the new script removed, or remove the shortcut and the host scripts.
The reverted `lym` does not ask for its script either, since the recorded revision 5 is higher than its own 4.

**Door:** one-way
**Blast radius:** farm
