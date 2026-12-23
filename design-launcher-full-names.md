# Show the full hub name on the desktop shortcuts

`launcher-full-names` · Task · enhancement, desktop, dobby · running · Code-Burler-Review

## Seen

The operator cannot tell the hub shortcuts on the desktop apart (2026-12-23).
A hub's launcher is titled `lym: <shortname>`, so the desktop shows `lym: ly`, `lym: qry` and `lym: sbone`.

## Wanted

- A hub's launcher shows the hub's full name, such as `lym: loomyard`, `lym: quarry` or `lym: lym-sandbox-onerepo`.
  The full name is the name part of the hub's repository, without the owner.
- When two live hubs on the machine have the same full name, each title also carries the shortname, so the two differ.
- A `.cmd` launcher on Windows shows its file name and not a title, so there the file name must carry the full name too.
- The launcher still runs `lym machine start <shortname>`.
- The all-hubs and account launchers keep their titles.
- A launcher that stands today gets the new name with no step by the operator, at the hub's next dobby start or `lym machine start`.
  No second launcher for the same hub is left behind, and a hub that is gone still has its launcher removed.

## Where

`internal/desktoplauncher` writes, lists and removes the launchers.
`internal/dobbyengine/launcher.go` adds and removes a hub's, and `internal/machinecli/start.go` removes those of gone hubs.
`Shortnames` reads the shortname out of the file name today, so a changed file name needs another way to find a launcher's hub.
