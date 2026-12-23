# Show each hub's full name on its desktop launcher

A hub's desktop launcher was titled by the hub's shortname, such as `lym: ly`, which made the launchers hard to tell apart.
It is now titled by the name of the hub's repository without the owner, such as `lym: loomyard`.
A hub with no GitHub repository gets the name of its directory without the hub suffix.
When two live hubs on the machine have the same name, ignoring case, each title also carries the shortname: `lym: <name> (<shortname>)`.
The command a launcher runs, and the titles of the all-hubs and account launchers, are unchanged.

Standing launchers get the new title with no manual step, at a dobby start or `lym machine start`.
Either one also retitles the standing launchers of the machine's other live hubs.
Removing a launcher retitles nothing, so a changed title elsewhere waits for the next of those two.

## Design

- A Windows desktop shows a `.cmd` launcher's file name, so that file is now `lym-hub-<name>.cmd`,
  or `lym-hub-<name> (<shortname>).cmd` when the name is shared.
  A `.desktop` launcher shows its `Name=` key, so its file stays `lym-hub-<shortname>.desktop`.
- A launcher's hub is now read from the `machine start <shortname>` command inside the file, not from the file name.
  A `lym-hub-*` file with no such command is not treated as a hub's launcher.
- `desktoplauncher.Add` now takes the machine's live hubs with their names.
  It replaces a launcher under an earlier file name, so no hub ends up with two.
- If a dobby start cannot read the live hubs, it logs a warning and leaves the launchers as they stand.

## To check by hand

On a real Windows desktop and a real Linux desktop, run `lym machine start` over launchers that already stand.
Check that each hub has exactly one launcher and that it shows the new name, including two hubs that share a name.

## Merge danger

**Door:** two-way
**Blast radius:** desktoplauncher
