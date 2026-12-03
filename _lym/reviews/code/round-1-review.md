---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/configcli/doc.go:93
    summary: The configcli package doc still says every config-write event, on any layer, names the key's old and new value; a machine or local layer event now names no value.
    fix: "In internal/configcli/doc.go, replace the line `// Each names the key, its old and new value, the layer and the session's actor.` with two lines: `// Each names the key, the layer and the session's actor, and an event of the default or worktree layer also its old and new value.` and `// An event of the machine or local layer carries no value, since those layers stay off git and the event record is pushed.` Keep the surrounding lines unchanged."
---

### [MEDIUM] configcli package doc still promises old and new values on every layer

**Location:** `internal/configcli/doc.go:93`
**Issue:** Lines 91-93 say a `--set`, `--unset` or editor save that succeeds on any layer records one event per key, and that each names the key, its old and new value, the layer and the actor.
After the diff, `ConfigChangeDrafts` (`internal/hubevents/configchange.go:38-42`) words a machine or local layer event as `<key> changed in the <layer> layer; its value is not recorded`, with no value.
The doc of the package that writes those events now contradicts the code, and the diff updated the `hubevents` doc and the pattern background but left this one.

## Rejected

- Key text of a machine or local event carrying a configured value (focus 4): `flattenInto` builds keys only from mapping keys, and the open maps reachable from those layers (`claude.account_numbers`, `env.vars`) are keyed by account letters and variable names, which the goal's "naming the module, key and layer" asks to record. Not a defect.
- Other paths from a machine or local write to a pushed record (focus 3): the event append commits with the fixed message `hub events: append` (`internal/hubevents/record.go:32`), and the why text is the operator's own `--why`. `replayLossText`'s `(local value …)` belongs to board replay, not config layers. Nothing carries a config value.
- Layer coverage (focus 1): of the `configengine` layers, `template` has no file, `default` and `worktree` are committed, and `machine` and `local` are untracked; the `untracked` test covers exactly the last two.
- Change description (focus 6): both writers, `configcli/events.go:44` and `hubreconcile/events.go:67`, call `ConfigChangeDrafts`; the withheld rows' literals differ from the old code's output; the `two-way` door holds, since the event `What` is free text no reader parses, and `hubevents` covers what the diff can break.
