```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to a goal point of the board entry, and every goal point to a change (lens code-scope).

**Decisions** (goal points under `## Goal`; the record has no `Added after Discussion` entries)
- G1: a click in a beam goes off, on, inherit; inherit removes the beam's own value and never copies the parent's.
- G2: an inherited level is drawn as `[auto]`, in the colour of the level in force.
- G3: the message after a click to inherit names the level and the worktree it comes from.
- G4: the prime's button keeps off and on.
- G5: `lym beam autonomy` says whether the level is own or inherited, and from where.
- G6: a new beam starts at inherit, also when made under another beam.
- G7: only the operator sets the level, as today.
- G8: the hub view's switch stays as it is.

**Per change**

| Change | Traces to |
|---|---|
| `hubgeom/autonomyset.go`: `InheritAutonomy`, with the shared lock, write and read-back helpers | G1, G3; the prime's refusal is G4 |
| `hubgeom/autonomyset.go`: `SetAutonomy` writes a level that equals an inherited one | G1, forced: from `[auto]` off, a click to off must give the beam its own value |
| `hubgeom/autonomyset.go`: reworded write, failure and log messages | forced by the helper shared between set and unset |
| `hubgeom/autonomy.go`: `AutonomyState`, `ReadAutonomyState`, `AutonomyQuietly` returning the state | G2, G3, G5 |
| `beamcli/autonomytoggle.go`: `switchAutonomy`, `switchAutonomyHere`, help text | G1, G3 |
| `beamcli/autonomytable.go`: `inherited` and `from` | G5 |
| `reedengine/bar.go`, `panebin.go`, `barstate.go`: next value, label, state words | G1, G2, G4 |
| `reedcli/barpush.go`: state line with the beam and inherited words | G1, G2, G4 |
| `loomcli/pawlwiring.go`: drops the forked `beam.autonomy` | G6 |
| `OwnAccountFile` renamed `OwnSettingFile`, with its caller in `claudecli/placeaccount.go` | forced by G1 and G6: it now also locates the autonomy key |
| `viewcli/header.go`: reads the level from the new return type | forced by the `AutonomyQuietly` signature; behaviour is unchanged, so G8 holds |
| `docs/overview.md`; `doc.go` of beamcli, hubgeom and pawlengine; `pawlengine/deps.go` comment | forced by G1, G2, G5, G6 |
| Changed tests in hubgeom, beamcli, reedcli, reedengine and loomcli | forced by the changes they cover |
| Three `tmuxrec` recordings: new `status-format[2]`, timestamps and ages | forced by G2, since the recorded format string changed |
| `session-not-started.json`: `cap-memory` answer turned from a cgroup into an error | none, see finding 1 |

**Per decision**
- G1: built by `InheritAutonomy`, the `SetAutonomy` condition, `autonomyNextValue` and `switchAutonomy`. The value is removed through `--unset`, never copied.
- G2: built by `autonomyLabelFormat` and `AutonomyInheritedWord`; the lit condition is unchanged.
- G3: built by the outcome string in `switchAutonomy`.
- G4: built by `AutonomyBeamWord`, left out for the prime, and by the refusal in `InheritAutonomy`.
- G5: built by the `inherited` and `from` fields.
- G6: built by `writeNewBeamSettings`.
- G7: no change builds it and none is needed, since it asks for today's behaviour. The diff adds no new agent route: `autonomy-set` was already a hidden verb without an agent guard, and `config beam --unset autonomy` already existed.
- G8: holds. For the prime `Inherited()` is always false, so `SetAutonomy` still skips a write of the level it reads.

**Findings**

1. LOW, `scope`, `internal/testkit/tmuxrec/testdata/session-not-started.json:867`
   - Summary: re-recording this scenario turned the recorded `cap-memory` success into the failure "the scope lym-pane-{pid:4}.scope is inactive, so process {pid:4} never joined it". The toggle's new format string forces only the `status-format[2]` line, and no goal point asks for a changed memory-cap answer. The replayed scenario now takes the uncapped-pane path in place of the capped one.
   - Evidence: `010-internal-testkit-tmuxrec-testdata.diff:54-55`. The other two recordings keep the cgroup answer (`session-paste.json:867`, `session-start-stop.json:867`). `capMemory` in `internal/testkit/tmuxrec/tmuxrec.go` replays the recorded error.
   - Fix: record the scenario again until the cap succeeds, or restore the previous `cap-memory` answer.

There is no other unrequested change and no goal point left unbuilt.

**Tool calls:** none. **Throwaway repositories:** none.
