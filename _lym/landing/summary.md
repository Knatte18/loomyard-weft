# Show a hub's repository name on its desktop launcher

A hub's desktop launcher was titled by the hub's shortname, such as `lym: ly`, so the shortcuts were hard to tell apart.
It now shows the name of the hub's repository without the owner, such as `lym: loomyard`.
When two live hubs on the machine share a name, each title also carries the shortname: `lym: loomyard (ly)`.
The launcher still runs `lym machine start <shortname>`, and the all-hubs and account launchers keep their titles.

A launcher that stands today gets its new name at the next dobby start or `lym machine start`, and no second launcher is left behind.

## Design decisions

- **File names.** A `.cmd` launcher shows its file name on the desktop, so a hub's is now `lym-hub-<name>.cmd`.
  A `.desktop` launcher shows its `Name=` key, so its file keeps the name `lym-hub-<shortname>.desktop`.
- **Finding a launcher's hub.** `desktoplauncher` reads the shortname from the command the launcher runs, not from its file name.
  Launchers written before this change hold the same command, so they are recognised, renamed and removed like new ones.
- **All standing launchers are renamed together.** `Desktop.Add` takes the machine's live hubs and rewrites the launcher of each one that has one.
  A new hub that shares a name with an older one therefore changes both titles at once.
  Names that differ only in case count as shared, since a Windows file name ignores case.
- **The name's source.** `hubregistry.HubName` reads the repository name from the prime's origin remote.
  A hub whose origin is no GitHub repository gets its directory's name without the `-LYMHUB` suffix.
- **Unreadable records.** When a dobby start cannot read the machine's live hubs, it logs a warning and leaves the launcher as it stands,
  since it could not tell whether the name is shared.

## To check by hand

The tests for this change were compiled but not run while it was written.

No Windows desktop was tried.
Starting a hub by double-clicking its old `.cmd` launcher renames that file while it runs,
so that one window may close without waiting for a key.

## Merge danger

**Door:** two-way
**Blast radius:** desktoplauncher
