---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/orchcli/start_test.go:508
    summary: The goal asks to pin the fix with a test that restarts a tenting hub; the diff only asserts the orch spec's flag and, separately, a shuttle launch in the prime with the flag set.
    fix: "Add one broad test, at the lowest tier that fits, that starts the orch through orchcli's start path (launchOrch, both the fresh and the resume branch if one test can hold them) on a real shuttleengine Runner with tenting on, a tenter found and the worktree a prime checkout, and asserts that the start goes on with no prime refusal and that the run record holds OutsideTenter true and Tented false. Unverified: whether orchcli's test support can drive a real Runner with shuttleengine's tenter seams (the existing start tests use a starter stand-in, start.go:200 runnerSessionStarter); if it cannot, extend TestTentReach in internal/shuttleengine/tenterreach_test.go with a StartSession row that resumes a recorded session in the prime with OutsideTenter set, and name in the commit message that the orchcli half stays pinned by TestStart_NoStrandLaunchesAndSpawnsWatcher."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/strandbroker/request.go#Spec
    summary: The new shuttle Spec.OutsideTenter has no counterpart in the broker's Spec, so a tented caller that sets it has it dropped silently instead of refused, against the broker's rule that its Spec holds every field a request may not set.
    fix: "Add the field OutsideTenter bool, tagged json:\"outsideTenter,omitempty\", to the refused group of strandbroker.Spec in internal/strandbroker/request.go (after AllowRawTmux); copy it in specOf in internal/strandbroker/client.go (`OutsideTenter: spec.OutsideTenter,`); and add `{\"OutsideTenter\", spec.OutsideTenter},` to setRefusedFields in internal/strandbroker/decidestart.go:201. Leave the broker's host-side mapping to shuttleengine.Spec without the field, so a brokered start never runs outside tenter. Extend the existing table row of the refused-fields test, if one lists the refused fields, rather than adding a test."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#strandKeptOutsideTenter
    summary: A run-record lookup that fails for a reason other than no record, such as a damaged run.json of the orch's own strand, is swallowed, so the revival wraps the orch in tenter and the prime refuses it naming the host shell or the switch, not the unreadable record.
    fix: "In strandKeptOutsideTenter (internal/shuttleengine/tenter.go:428), when findRunByStrand returns an error for which errors.Is(err, ErrNoRunRecord) is false, log it with logger.Warn naming the strand guid and the error, stating that the revival treats the strand as not kept outside tenter; keep the false return. Update the doc comment's last line to say such a failure is logged."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:164
    summary: The package doc's revival paragraph still says that while tenting is on the whole replayed line runs inside tenter, but a strand whose run record keeps it outside tenter is now replayed unwrapped.
    fix: "In internal/shuttleengine/doc.go:164 change the sentence to say that while tenting is on the whole replayed line runs inside tenter, unless the strand's run record keeps its session outside tenter, whose line is replayed as with the switch off."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:857
    summary: docs/overview.md and internal/orchengine/doc.go still say a change of the switch resumes the orch's session into or out of tenter, which an orch whose record keeps it outside tenter never does now.
    fix: "In docs/overview.md:857-858 drop the orch's watcher from the sentence on running sessions a switch change reaches, or add that the orch's session stays outside tenter whatever the switch says. In internal/orchengine/doc.go:269 add that a session whose run record keeps it outside tenter never reports such a change, so its watcher restarts nothing for the switch."
---

Holistic read: the diff takes the goal's first option, keeping the orch outside tenter, and carries it through every launch path that decides confinement (`prepareLaunch`, `checkResume`, `relaunchForReprompt`, the account relaunch through `prepareLaunch`), the switch-change restart (`TentingChanged`, `restartOnTentingChange`, same `want` in both) and reed revival.
The flag lives on the spec and is copied to the run record at spawn, so paths that only have the record keep it.
`Open` takes an `OpenSpec`, which has no such field, so its use of `launchConfined` is consistent.
The commit carries a `Root-Cause:` trailer naming the defect the diff removes.
No assertion was loosened: the `TestTentReach` check-start guard now also errors for a kept-outside start, which tightens it.
The new `TestRunner_TentingChanged` row fails without the fix, since `want` would be true over a record with `Tented` false.

### [MEDIUM] No test restarts a tenting hub and shows the orch coming up

**Location:** internal/orchcli/start_test.go:508

**Issue:** The goal says to pin the fix with a test that restarts a tenting hub. The diff pins the two halves apart: `TestStart_NoStrandLaunchesAndSpawnsWatcher` asserts `orchSpec` sets `OutsideTenter`, and a `TestTentReach` row shows a shuttle launch in the prime with the flag starts untented. No test drives the orch's start or resume path through a Runner with tenting on in a prime checkout. A regression guard for behaviour that broke before, so MEDIUM at most.

### [LOW] The broker's Spec does not carry OutsideTenter as a refused field

**Location:** internal/strandbroker/request.go#Spec

**Issue:** `strandbroker.Spec`'s doc says it holds every field a request may set and, after them, every field a request may not, so a request that tries one is seen and refused. `specOf` drops the new field, so a tented caller setting it is not refused, it silently gets a tented session. This fails safe, and the orch's own start is not brokered (`lym orch` verbs that reach reed are refused inside a tent), so the impact is the broken invariant only.

### [LOW] A failed run-record lookup on revival is swallowed

**Location:** internal/shuttleengine/tenter.go#strandKeptOutsideTenter

**Issue:** `findRunByStrand` returns a non-`ErrNoRunRecord` error when run directories could not be read. `strandKeptOutsideTenter` treats that like no record, so an orch whose own `run.json` is damaged is revived under tenter and refused in the prime with a way forward that does not name the damaged record.

### [LOW] shuttleengine's package doc still says every replayed line runs inside tenter

**Location:** internal/shuttleengine/doc.go:164

**Issue:** The revival paragraph states without exception that while tenting is on the whole replayed line runs inside tenter; `reviveRecordingTented` now replays a kept-outside strand's line unwrapped. The diff edited this same package doc's Confinement section but left this paragraph.

### [LOW] Docs still describe the orch's watcher moving the orch into or out of tenter

**Location:** docs/overview.md:857

**Issue:** `docs/overview.md:857-858` names the orch's watcher among the sessions a switch change resumes, and `internal/orchengine/doc.go:269-273` describes the watcher resuming the orch when its session runs inside tenter where a launch now would not, or the other way. With `OutsideTenter` in the orch's record, `TentingChanged` never reports that for an orch this binary started.

## Rejected

- Merge danger `two-way` with the new `outsideTenter` run-record key: the key is additive and `omitempty`, older readers ignore it under the tolerant-records rule, and a revert restores the earlier behaviour with no stuck state or lost data.
- `Open` keeps `launchConfined` (focus entry 1): `OpenSpec` has no `OutsideTenter`, no caller can ask `Open` for an unconfined launch, and the orch never starts through `Open`; not a defect.
- Several run records for one strand (focus entry 2): each run, resume and relaunch writes a new strand guid, so `findRunByStrand`'s first match is the strand's record.
- Realigned struct literals in `run.go` and `start.go`: gofmt output once a blank line went to keep both files at their file-length ratchet entries, which the line counts confirm unchanged; not unrelated churn.
- The decision record's empty Scope, Decisions and Acceptance sections: the answer key is never the subject.
