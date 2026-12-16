---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenderengine/pause.go#orchCase
    summary: A hub-wide pause the new sandbox permit lets a beam orch of the owning hub run is reported as OrchRanPause, so the sandbox hub's own orch is neither delegated to nor interrupted.
    fix: "Make orchCase count the caller as the orch that ran the pause only when the caller is an orch of the hub being paused. Add the hub's shortname to tenderengine.Deps, fill it in tendercli.HubDeps (internal/tendercli/deps.go, where Caller is set from the strand) from the hub's Bolt shortname record, and have isOrchStrand (internal/tenderengine/report.go) also require name.Shortname to equal it; an orch strand of another hub then falls through to the delegation check like any other caller. Unverified: whether HubDeps already reads the hub shortname somewhere it can reuse, and whether any other reader of isOrchStrand relies on the hub-blind answer."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tendercli/cli.go#refuseCaller
    summary: refuseCaller treats every error from refuseOutsideOwnReach as a reach refusal, so a failed beam-chain read followed by a failed sandbox check is reported as outside the caller's reach and the read error is dropped.
    fix: "In internal/tendercli/cli.go, keep the beam-chain read error apart from a reach refusal: have refuseOutsideOwnReach return the read failure separately (for example as a second error value, or by moving the underBeam read out of it into refuseCaller), and in refuseCaller return that read error unchanged, before asking sandbox, whenever the beam-chain read itself failed. Only a settled reach refusal goes on to the sandbox check."
---

### [LOW] A foreign beam orch's hub-wide pause on a sandbox hub skips the orch delegation

**Location:** `internal/tenderengine/pause.go#orchCase`
**Issue:** The sandbox permit counts any strand with a task slug as a run session, so a beam orch of the owning hub (`own-<beam>-orch`) passes `refuseCaller` for a hub-wide pause of the sandbox hub (`internal/sandboxhub/sandboxhub.go:34`, `internal/tendercli/cli.go:78-83`).
`orchCase` then asks `isOrchStrand(deps.Caller)`, which checks only the role (`internal/tenderengine/report.go:250-253`), and answers `OrchRanPause` (`pause.go:510-512`).
The sandbox hub's own orch is taken as the session that ran the pause, so it is neither delegated to nor reported as interrupted.
Before this diff such a caller was refused hub-wide, so the diff makes this path reachable.

### [LOW] A failed beam-chain read is reported as a reach refusal when the sandbox check also fails

**Location:** `internal/tendercli/cli.go#refuseCaller`
**Issue:** `refuseOutsideOwnReach` returns an operational error when `underBeam` cannot read a pair's chain (`cli.go:100-102`).
`refuseCaller` handles it like a refusal and asks `sandbox`; when that also errors, the returned text says the call is outside the caller's own reach and carries only the sandbox cause (`cli.go:78-81`).
The beam-chain read failure, the cause the caller can act on, is lost.
Only a beam orch of another hub reaches both errors, since an own-hub caller's sandbox check answers false without an error.

## Focus verdicts

- `pause:` prefix in the new refusal: fits. Every neighbouring refusal of the three verbs opens with `pause:` (`cli.go:97`, `cli.go:102`, `cli.go:108`), and the new one follows them.
- `RunMayWrite(strandName, location.HubPath)`: the caller's own hub is never permitted, because `Permits` answers false when the strand's shortname equals the target's, before it reads any list.
  An orch, an external caller and an agent on its own pair return nil from `refuseOutsideOwnReach`, so they never reach the sandbox lookup.
- Whole-hub calls: an empty slug is refused by the own reach and then permitted by the sandbox check, as the Goal asks.
  The pause, resume and revive verbs all call `refuseCallerIn` (`cli.go:235`, `cli.go:342`, `cli.go:417`).
- Tests: the new section covers the unlisted hub, the permitted whole-hub resume, and a pause, resume and revive of a pair. No existing assertion is loosened.
  The own hub is covered by the existing agent cases and by `sandboxhub`'s own tests. A lookup-error case has no test, which the rubric does not count as a finding.
- Docs: `docs/overview.md`, `tendercli`'s, `sandboxhub`'s and `creelconfig`'s docs, and the template comment agree with the code.
  The steps-outside-a-run texts in `boardengine` and `boardcli` list exceptions only for the steps their warning detects. Pausing is not one of those steps, so they are not stale.

## Rejected

- Merge danger `two-way` and blast radius `tender`: neither is a finding.
  The diff changes no record or board format. It deletes no data and adds no push of its own.
  The value of `creel.sandbox_hubs` still names the hubs this hub owns as sandboxes; only what a listing grants widens.
  When the earlier sandbox commits (`42697e5db`, `7506da0d2`) widened and then narrowed that grant, neither shipped a reinterpretation.
- The new refusal holds two "way forward" clauses when the wrapped cause carries its own: cosmetic. The refusal still names its cause and a way forward.
