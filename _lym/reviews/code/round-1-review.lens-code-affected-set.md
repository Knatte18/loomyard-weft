```yaml
lens: code-affected-set
outcome: reported
```

**Per change — set found — covered?**
- **Removed `netdirs.FarmRAMRootSize`, `lymdirs` alias, `farmserve.DefaultSlots`/`threadsPerSlot`** — callers: `modes.go` `serveOptions`, `modesownuser.go`, `windowssetup.go`, `peercli/approve.go` `slotCapacity`; test `TestDefaultSlots` moved to `peerengine/ramroot_test.go`. No leftover references in code, docs or tests. Covered.
- **`MountOwnUser(string, int64)` signature** — `modesownuser.go`, `ownuser_other.go`; `internal/farmlive/ownuser_integration_linux_test.go` has its own `ownUserOptions` helper, does not call `MountOwnUser`. Covered.
- **`rootGauge.sizeMB`** — implemented by `ramRoot` (linux/other), `noRoot`, test `fakeRoot`. Covered.
- **Hold/busy refusal wording** — asserted in `scheduler_test.go` rows (124, 184, 186, 384); no parser in `gateslot`/`gatecli`/`farmlisten` and no doc quotes the old wording. Covered; assertions are tightened, not loosened.
- **`QueueReport` `ram_root_mb`/`ram_root_free_mb`** — json-tag list in `farmwire/pairing_test.go` updated; reader `gatecli/farm.go` `farmStatusOf`; docs `gatecli/status.go` Long and `docs/gate-farm.md` RAM root size updated. `gatecli/farm_test.go` does not assert `ram_root` (coverage, not this lens).
- **Peer record `ram_root_mb`, `SetupRecord.RAMRootMB`, `WindowsSetupRevision` 2, `windows-setup.json` shape** — docs `netdirs.go` `WindowsSetupRecordName`, `peerengine/doc.go` updated; tests `start_test.go`, `peerengine_test.go` script assertions updated. No other doc/pattern names the record's fields. Covered.
- **New `ram-root` verb** — `peercli/doc.go` verb list, its own paragraph, the Granting verbs list updated; `docs/gate-farm.md` RAM root size new. The `peercli/doc.go:40` summary of which verbs name root steps not updated (finding 2).
- **Windows script `.wslconfig` memory and computed RAM root** — `docs/gate-farm.md` Windows script list and Settings the Windows script leaves alone updated. Research note `docs/research/gate/septim-farm-trial-2026-12-02.md:14,62` names the 16 GB root and `memory=24GB`, but it is a dated measurement report, exempt from staleness. Covered.
- **New `netdirs.MemInfoFile`** — used in `UserDirs`; the rendered Windows script repeats the literal `/proc/meminfo` (finding 1).
- **`ramRoot`/`fakeRoot` field docs** — `fakeRoot` doc in `scheduler_test.go:17` not updated (finding 3).
- **Repo rules** — PATTERN-code-conventions (finding 1); PATTERN-gate-farm (root steps live in the two scripts) still holds; PATTERN-network-module: `farmserve`→`peerengine` import already existed. No declared PATTERN changes, no `Pattern-Departure:` trailers needed, no loosened check.
- **Commit messages** — three commits, no trailers, none required (no departure, no loosened check, no bug-fix root cause asked).

**Findings**

1. **BLOCKING — consistency** — `lymnet/peerengine/windowssetup.go:113` — the step-3 shell line hard-codes `/proc/meminfo` (`awk '/^MemTotal:/ {print $2}' /proc/meminfo`) while the same diff declares that path once as `netdirs.MemInfoFile` (`lymnet/netdirs/netdirs.go`, new const) and reads it through that in `UserDirs`. PATTERN-code-conventions Named constants: "one named constant, declared once and referenced everywhere, never a repeated literal." Fix: render it through a `{meminfo}` placeholder filled from `netdirs.MemInfoFile`, as `{ramroot}` is. Evidence: diff 008 windowssetup.go hunk line 113; diff 007 netdirs.go `MemInfoFile`.

2. **LOW — consistency** — `internal/peercli/doc.go:40` — the line "`approve`, `keep-off` and `serve on|off` name the root steps a machine lags in, and `start` as the way forward." now omits `ram-root`, which after a change adds a `note` built by `setupNote` naming lacking root steps and `startWayForward` (`internal/peercli/ramroot.go:56`, `internal/peercli/verbs.go:68`). The diff added the verb to the other lists in the same doc (lines 2, 134) but not here. Evidence: doc.go lines 40 and 82–85 as left by the diff.

3. **NIT — consistency** — `lymnet/farmserve/scheduler_test.go:17` — `fakeRoot` doc still reads "a RAM root gauge whose free space and caches the test sets" although the diff adds a `size` field the test sets and `sizeMB` returns. Evidence: diff 005 scheduler_test.go hunk lines 17–22, 70.

No throwaway repositories created.

Tool calls:
- grep for removed names, old hold/busy wording, "16 GB"/"24GB", verb lists and record docs — context lacked repo-wide references.
- read `peercli/doc.go` 34–44 + grep hold-text readers, doc peer-verb lines, `DefaultSlots` refs — context lacked the doc's root-step paragraph and out-of-diff callers.
- read `peercli/doc.go` 124–134, `docs/gate-farm.md` setup-record/gate-status lines, clihelp audience refs — context lacked the full Granting verbs paragraph and doc sites for the record and status.
