```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points; the record has no `Added after Discussion` entries.

**Per change: the decision it traces to**

1. **New `internal/areaengine`** (`area.go`, `inside.go`, `doc.go`, tests). Traces to D3's inside test and scope-name forms, to the Exports line (hub key, area file path, scope builder and parser, inside test), and to D8 with D2 (`ScopeHoldsProcess` decides the drop).
2. **New `lymdirs` constants** `CreelSocketRootName`, `CreelSocketName` and `HubsDirName`. Trace to D8's socket move and D6's hub directory.
3. **`lymtemp.MkdirPrivate` and its test.** Forced by D8's "created 0700 and refused unless real directories owned by the user, as the lym root is".
4. **`hubgeom` changes** (`CreelSocketPath`, `MakeCreelSocketDir`, `CreelGeometryAt`, `CreelGeometry` rewired, test updated). Trace to D8's socket move. `CreelGeometryAt` traces to D8's "area hub's socket path from its registry entry".
5. **`creelengine` socket naming** (`SocketName` becomes `SocketDirName`, doc updated). Traces to D8's socket move.
6. **Peer handling** (`peer_linux.go`'s `readPeer`, `gone` and `close`, `peer_other.go`, `resolve` and `refuseOtherArea`, `Options.OtherArea`, `peer_linux_test.go`, new protocol rows in `server_test.go`). Traces to D8's `SO_PEERPIDFD` poll and the cross-hub-only refusal.
7. **Placement lock wait** (`takeDaemonLock`, `PlacementLockWait`, `Options.LockWait`, `socketAnswers`, lifecycle rows). Traces to D8's old-placement handover. Old and new daemons share the one `LockPath`, so a new daemon would otherwise lose the start, and the tier1 acceptance criterion could not hold. The change adds no new lock, which agrees with "no lock is added".
8. **`HubDirectory.Startable`** (`outbound.go` guard, `creelfake` `SetUnstartable`/`Startable`, outbound test row). Traces to D8's outbound worker spawn rules.
9. **`hubregistry` rewrite** (`Records`, `Open`, `areaOff`, `RecordArea`, `AreaHubs`, `Find`, `Live`/`Lookup` over both records, legacy fallback, `HubDir`, `Entry.SocketPath`/`Repository`/`Area`, doc, tests). Traces to:
   - D6's hub directory, with the machine record only there and the old `hubs.json` fallback outside an area;
   - D8's area registry, its reader and writer;
   - D8 with D2's drop rule;
   - the Exports line.
10. **`creelcli` hub directory and wiring** (`Record` with socket and repository and the inside skip, `recorded`, `Geometry`, `RepositoryName`, `hubGeometry`, `serveDaemon` wiring `OtherArea`/`LockWait`/`MakeCreelSocketDir`, `goclient`/`hubClient`, doc, tests). Traces to:
    - D8's machine-record writes;
    - D8's "an area hub from its registry entry, never Bolt or origin";
    - D8's "inside an area every hub from host-written records".
11. **`hubsverb`** (switch to `Records`, area hubs listed, repository and geometry through the hub directory, `Long` text). Forced by the `hubregistry` API change, and builds D8's "repository from registry entry" for the hubs listing.
12. **`machinecli`, `slackcli`, `reedcli/retile.go` production edits and their doc wording.** Forced by the `hubregistry` API change from package functions to `Records` methods.
13. **Test-only edits in `battencli`, `beamcli`, `loomcli`, `orchcli`, `reedcli`** (`MakeCreelSocketDir` before binding) **and the `Records` literals in `machinecli`, `reedcli` and `slackcli` tests.** Forced by changes 4 and 9: a daemon or listener now needs its socket directory, and `Record` changed signature.
14. **`docs/overview.md`.** Forced by the new package and the changed scope of `hubregistry`.
15. **`pattern/PATTERN-agent-addressing.md` and `pattern/PATTERN-lym-files.md`.** Trace to D17's two changes.

**Per decision: the changes that build it**

- **D8, socket move and 0700 directories:** changes 2, 3, 4, 5 and 10.
- **D8, `SO_PEERPIDFD` and the gone poll:** change 6.
- **D8, senders as today and cross-hub-only service to a peer inside another area, or one gone or unreadable:** change 6, with `serveDaemon`'s wiring in change 10.
- **D8, machine-record entry with shortname, socket and repository, skipped in an area:** changes 9 and 10.
- **D8, area registry with its reader and the writer `lym area start` calls; `Lookup`, confirm geometry and `RepositoryName` from the registry; inside an area, everything from host records:** changes 9, 10 and 11.
- **D8 with D2, drop once the area file is gone and no scope holds a process:** changes 1 and 9.
- **D8, outbound spawn rules:** change 8.
- **D8, one change, with the old daemon exiting on its binary-replaced poll:** changes 6 and 7 both land in commit `d4b99f8a7`.
- **D3, inside test:** change 1.
- **D6, hub directory, read-only shared lock inside, record only there, legacy fallback outside:** change 9. The read-only descriptor comes from existing code: `state.ReadJSON` takes `lock.AcquireReadLock`, and flock v0.8.1's `setFh` opens with `O_CREATE|O_RDONLY`. Creating both lock files is `lym area start`'s job, which the record's Scope puts in the core part.
- **D17, the two PATTERN changes:** change 15.
- **Exports (`areaengine`, `hubregistry`):** changes 1 and 9.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it. `lym area init`, `lym area start` (beyond the registry writer) and the host refusal naming `lym area stop` are not goal points: the board entry names only the registry writer, and the record's Scope puts the rest in the core part. So their absence is no scope gap.

Outside this lens, for the other lenses: `slackcli`'s `liveHubGeometries` (`internal/slackcli/wiring.go:164`) builds `hubgeom.SlackGeometry(entry.HubPath)` for area hubs too. `reedcli`'s `otherHubBoltDirsIn` reads the Bolt directories of area hubs. These are readers outside the named set (`Lookup`, confirm geometry, `RepositoryName`), so they are not a scope finding here.

Tool calls: none.
