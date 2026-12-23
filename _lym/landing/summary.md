# Show the farm's state in the one window that holds WSL up

A WSL farm machine now has one farm window, titled `lym farm - keep open`, which the logon task `lym farm logon` opens at every logon.
Before, that task opened a minimized window that ran only `sleep infinity` and said nothing, although closing it could stop WSL and the farm.
The window that showed the farm's runs was opened by the Windows setup script alone, so it was gone after a restart.

The new window holds WSL up and shows the farm's state:

- Its first line says whether the farm runs, and that closing the window stops the farm.
- It names the connected machines and shows a row for each run, as `lym farm watch` does.
- It says plainly when no machine is connected, when nothing runs and when no farm server runs.

`lym farm watch` run by hand shows the same view, without the sentence about closing the window.

## Design decisions

- A shell loop in the distribution, `peers/farm-window.sh`, is what holds WSL.
  When the view fails, the window shows the cause and tries again, after 5 seconds doubling to 60, and the hold goes on.
  Ctrl-C only draws the view anew.
- The window runs the operator's `lym`, not the farm user's.
  It therefore works before the peer setup script has installed the farm user's copy.
- The farm server's status record, `peer-runs.json`, has a new `connected` field with the names of the connected peers.
  For a record of an earlier server, which lacks the field, the view leaves out the line about connected machines.
- The window opens on every WSL farm machine, also one that holds a hub.
  The check for hubs in the Windows script is removed, with `HubRecords`, `HubPathKey` and the test of that constant.
- The Windows script closes the two windows of an earlier setup only while the new window is open, so WSL is never left without a hold.
- `WindowsSetupRevision` rises to 3, so `lym peer start` names the Windows script as lacking on a machine set up before.

## Tests

- `TestTheRootStepsShellScriptsParseAndTheFarmWindowOutlivesAFailingWatch` extends the earlier syntax check of the peer setup script.
  It runs the window's script with a `lym` that is missing and an interrupt at each wait, and checks that the script goes on.
- The status record tests cover the connected machines and each first line of the view.

## To check by hand

Nothing here was run on Windows.
On a farm machine, run `lym peer start` and then the Windows script it names, and check that:

- the window `lym farm - keep open` opens and shows the farm's state;
- the windows `lymfarm SSH` and `lymfarm watch` close;
- the window opens again after the next logon.

## Merge danger

**Door:** two-way
**Blast radius:** farm
