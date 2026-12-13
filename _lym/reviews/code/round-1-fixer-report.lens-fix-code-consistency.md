```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers its full sets.

Sets left unchecked: none. F3's runner set and F1's, F5's and F10's sites I checked against searches already in context.

1. **MEDIUM**: `accountrelaunch.go` and `relaunch.go` now repair before overwriting `Tented`, but the revival path, another writer of that field, still overwrites it unrepaired.
   - Changed text: the F1 fix, and `doc.go` "Then each link a session inside tenter removed, replaced or retargeted is linked to its shared entry again".
   - Case: a tented session changes a link and dies with no finalize (e.g. a reboot), then is revived with the tenting switch off.
   - `reviveLine` returns at `!cfg.Tenting` before the new link check, and `reviveRecordingTented` calls `recordRevivalTented(..., false)`.
   - `repairGuardedLinks` then returns at `!rs.Tented`, so the link is never put back and the untented session runs on it.
   - The "tenter not found" `revivalUntented` branch does the same.

2. **MEDIUM**: three texts say a strand with no run record records nothing on revival, which is now false for an opened session.
   - `reviveRecordingTented` now calls `markOpenedSessionTented(sessionOwner)`.
   - Stale: its own doc comment in `tenter.go` ("a strand whose run record is not found, record nothing"), the `RevivalWrap` doc ("A strand with no run record records nothing") and `doc.go`'s RevivalWrap section ("A strand with no run record records nothing.").

3. **LOW**: the `doc.go` RevivalWrap section lists what replays nothing ("A shuttle config that does not load, or a check start tenter refuses, replays nothing.") and omits the new refusals.
   - The new refusals are a wrong shared link and an unreadable session record.
   - Only the Confinement section mentions the link one.

4. **LOW**: `internal/orchcli/doc.go:174` lists the installers ("`InstallPushNotifier`, `InstallReconcileNotifier` and `InstallRunMailDropper` wire notices to those routes.") and omits `InstallLinkNotifier`.
   - The doc comment on `TestRootPreRun_InstallsTheHubNotifiers` likewise names only the push and reconcile notifiers, though its list now holds the link one.

Throwaway repositories: none.

Tool calls:
- A grep for `EnableTraverseRunHooks` and program names: context lacked whether module pre-runs skip the root's installer (they don't).
- A grep of docs, patterns and package docs for renamed tests and installer lists: context had not searched them.
