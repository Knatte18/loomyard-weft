```yaml
lens: code-affected-set
outcome: reported
```

Lens `code-affected-set`: what the diff's changes force outside the lines it touches.

**The set, per change**

| Change | What depends on it | State |
|---|---|---|
| `runproc.RoleViewAction` and `Remove` | `runproc/doc.go`, `EndSubject` spare lists, teardown's `EndSparing`, the anchor wait, `PATTERN-child-processes` | covered; the other record readers are unverified (see below) |
| Throttle reader moved into `gateslot` | gatecli callers and test, `gateslot/doc.go`; grep found no old names | covered |
| `childMarkerPrefix` exported | `newChildMarker`; no other reference | covered |
| `SetAutonomy` moved into `hubgeom` | beamcli verb, moved test, `hubgeom/doc.go`, `beamcli/doc.go`, `overview.md`; the research doc's old line reference is a snapshot | covered |
| `GateHostOverrides` | `dobbyengine/doc.go`, `PATTERN-config-layers` | covered |
| `OriginRecordsPushedAt`, `ReadPushed` | both packages' `doc.go`, their one caller | covered |
| Anchor wait | help text, `fabriccli/doc.go`, tests, `PATTERN-daemon-wakeups` and its scan list | **not covered** (finding 2) |
| Routes, state fields, panel, header, dev mode | `docs/hub-view.md`, the layout test's panel list, the Now template, the wakeups bullet | covered |
| `open`'s wait for the old server | wakeups bullet covered; the scan list is not | **not covered** (finding 2) |
| viewcli's new calls into other packages | `PATTERN-cli-cobra`'s viewcli line | **not covered** (finding 1) |
| cmd/lym tier-purity allowlist | the entry matches the new test | covered |
| Declared PATTERN changes, stencils, departure trailers | none in this range | nothing to check |

**Findings**

1. **MEDIUM, consistency:** `pattern/PATTERN-cli-cobra.md:83` no longer describes viewcli.
   - The line lists what viewcli calls: `hubgeom`, `hubregistry`, `fabricengine`, `fabriclayout`, `boardengine`, `standalonestate`, `selfexec`, `proc`, `logger`, `shuttleengines`.
   - The diff adds calls into `gatecli` (`internal/viewcli/farm.go`), `orchcli`, `reedengine` and `shuttleengine` (`internal/viewcli/header.go`), `gateslot` (`farm.go`) and `loomrecipe` (`runs.go`).
   - The line was not updated.

2. **BLOCKING, consistency:** the new unbounded waits are missing from `PATTERN-daemon-wakeups`' records.
   - `internal/fabriccli/anchor.go`'s new view-action loop has no deadline, and a hung child holds it forever. It polls every 2 s with no backoff. It is in neither the "What counts" list nor `unboundedWaitFiles` (`cmd/lym/daemonwakeups_test.go`).
   - `internal/viewcli/open.go` `awaitActionsAndEnd` was added to the "What counts" list but not to `unboundedWaitFiles`. The scan that enforces the `(test)` rule therefore skips the file.
   - The older pass-in-flight loop in `anchor.go` is unlisted too. That omission predates this diff.

**For the handler, unverified because my call budget is spent:** `lym batten cancel` run as a view action is registered under the run's own slug. `internal/battencli/cancelcmd.go:295` (`LiveRecords`) lists that slug's live records, so it may see itself. `pairteardown/teardown.go:231`, `leftover.go:219` and `battencli/wire.go:696` read the same records. I did not read how they treat a `view-action` role.

**Outside my lens:** the tier-purity allowlist entry (commit `9b45d0e54`) widens an existing test's exemption with no `Loosened-Check:` trailer.

**Tool calls**
1. Grep for role consumers and stale moved names: the manifest had only the definitions.
2. Read `PATTERN-cli-cobra`, the hub view entry of `PATTERN-lym-files` and viewcli's CLI imports: only one cobra line was in context.
3. Grep for the wakeups header, anchor-wait mentions and docs naming the hub view or layout: not in context.
4. Grep of the CLI import rules, anchor entries and `overview.md`: not in context (exit 2 from a missing glob, output usable).
5. Read `cmd/lym/daemonwakeups_test.go` and grep the GUI spec and overview: the enforcing test was not in the manifest.
6. Grep for `runproc.List`/`Owners` readers and wakeups enforcement: readers of the new role's records were unknown.
