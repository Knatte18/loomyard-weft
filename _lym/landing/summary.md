# Show the farm's state in the one window that holds WSL up

A WSL farm machine now has one farm window, titled `lym farm - keep open`, which the logon task `lym farm logon` opens at every logon.
Before, that task opened a minimized window that ran only `sleep infinity` and said nothing, although closing it could stop WSL and the farm.
The window that showed the farm's runs was opened by the Windows setup script alone, so it was gone after a restart.

The new window holds WSL up and shows the farm's state:

- Its first line says whether the farm runs, and that closing the window stops the farm.
- It names the connected machines and shows a row for each run.
- It says plainly when no machine is connected, when nothing runs and when no farm server runs.

`lym farm watch` run by hand shows the same view, without two sentences that only the farm window has:
the one about closing the window, and, when no farm server runs, the one that says when the farm starts.

## Design decisions

- A shell loop in the distribution, `peers/farm-window.sh`, is what holds WSL.
  When the view fails, the window shows the cause and tries again, after 5 seconds doubling to 60, and the hold goes on.
  Ctrl-C only draws the view anew.
- The window runs the operator's `lym`, not the farm user's.
  It therefore works before the peer setup script has installed the farm user's copy.
- The farm server's status record, `peer-runs.json`, has a new `connected` field with the names of the connected peers.
  For a record of an earlier server, which lacks the field, the view leaves out the line about connected machines.
- On a farm whose peer setup script predates the status directory, the view says the farm is not running, also while it runs.
  Running the peer setup script again fixes that.
- The window opens on every WSL farm machine, also one that holds a hub.
  The check for hubs in the Windows script is removed, with `HubRecords`, `HubPathKey` and the test of that constant.
- The Windows script closes the two windows of an earlier setup only while the new window is open, so WSL keeps a hold.
- `WindowsSetupRevision` rises to 3, so `lym peer start` names the Windows script as lacking on a machine set up before.
- A revert leaves a machine that ran the new script with the new logon task and window.
  `lym peer start` then does not name the Windows script as lacking, since the recorded revision 3 is not below 2.
  The reverted `lym` also refuses the `-window` flag, so the window holds WSL but shows that refusal at each try.

## To check by hand

Nothing here was run on Windows.
On a farm machine, run `lym peer start` and then the Windows script it names, and check that:

- the window `lym farm - keep open` opens and shows the farm's state;
- the windows `lymfarm SSH` and `lymfarm watch` close;
- the window opens again after the next logon.

Also check these points:

- `lym farm` with no mode word prints the refusal that lists the modes, and does not panic (`runFarm` in `cmd/lym/farm.go`).
- The list of what the peers directory holds names the farm window's script (`pattern/PATTERN-lym-files.md`).
- The door below is one-way because of what a revert leaves on a farm machine (`## Merge danger`).

## Merge danger

**Door:** one-way
**Blast radius:** farm
