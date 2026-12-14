---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D2's bound says only tenting keeps a run's agent from the server because a tented program reaches no loopback address (docs/tenter-network.md:134), not that tenting keeps it from the state file, which the round did not verify. The gap is stated as accepted in D2 and listed under Open risks for the parent, instead of adding a decision."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "No browser could be observed from this session, so the Constraint cites RFC 6265bis without a browser version, and D2's /auth answers a same-origin page whose served script moves on to the layout whatever the browser does. D2's bound states the token reaches browser history."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed drop of a handed path whose shortname a recorded hub holds was not kept: the self-check showed `lym view open` in such an unrecorded clone would then land silently on the other hub. D3 keeps the handed hub, and D4's two-hubs rule lists both and refuses `/h/<shortname>` naming both paths."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The proposed check, that hubgeom builds a hub geometry from the path, rests on an API that does not exist: hubgeom only consumes a *lymcwd.Location (internal/hubgeom/hubgeom.go:29). D3 has the server's CLI layer resolve the path through lymcwd.ResolveWorktree and requires a Bolt shortname. The hand-off is a POST to /hubs carrying the token."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Round 1 fixer-report: discussion

## Changes

All edits are in `_lym/discussion/decision-record.md` unless the entry names `_lym/discussion/support-log.md`.

- **F1** (fixed differently, see frontmatter):
  - D9's bound now gives the true reach: any token holder runs every action in the table as the operator's unnamed shell, and the view's child drops the strand variable that the shell guard otherwise keeps a run's agent from touching.
  - D2's bound names a run's agent outside a tent as such a process, and says tenting keeps it from the server because a tented program reaches no loopback address.
  - D1 says the run-agent refusal guards neither the token, the actions nor `/hubs`.
  - Open risks holds the accepted gap for the parent.
- **F2**: D15 gained a Bound paragraph.
  - A dev-mode server refuses every POST but `/hubs`, and its header marks dev mode. The panel read a dev script can carry off is accepted and listed under Open risks.
  - `--dev` is the operator's flag.
  - `open --dev` against a server without dev mode, or with another dev directory, ends that server once no child runs and starts a dev one. `open` without `--dev` against a dev-mode server does the reverse.
- **F3**:
  - D1 holds the re-exec while a child verb runs, as `holdReexec` does, and the new image calls `proc.ReapInheritedChildren`.
  - The idle exit waits for a running child within D9's bound.
  - The lock and listener close at exec, since `FileLock` keeps no descriptor (`internal/lock/lock.go:26`). A serve that takes the lock in that window wins, and the old pages show the mark.
  - D1's second acceptance bullet covers a child in flight.
- **F4** (fixed differently, see frontmatter): D2's `/auth` flow is rewritten, a new Constraint cites RFC 6265bis, and D2's bound states the history exposure.
- **F5**:
  - D8's farm switch writes `gate.farm.enabled`, and D8 states the drain on off and that on starts no listener (`internal/gatecli/farmdoc.go`).
  - The placement picker writes the prime's `beam.gate_host` and lists overriding beams and tasks.
  - The rationale, D18, D18's acceptance, D8's acceptance and the auto-mode assumptions were updated to match.
  - In `_lym/discussion/support-log.md`, Q12 and the rejected alternative were updated.
  - The unverified fact: `gate.farm.enabled` is `CategoryGuard`, which `internal/configengine/layers.go` does not close to the module's file. The fix-way-forward fork read `lym config`'s default layer and found no refusal. No `lym config gate --set farm.enabled` was run.
- **F6**:
  - D9 names the autonomy switch as its one in-process action.
  - D10's moved setter takes the location the view's CLI layer resolves and the caller's `--why`, its write stays a `lym config beam --set autonomy=<level> --why <why>` child, and the view calls `reedengine.RequestBarRefresh`.
  - D8 drops "D10's locked setting path" and names each farm write's verb.
- **F7**: D6 adds the worktree to `gateslot.Waiter` through `waiterOf`, says an older ticket reads without it and shows its pid, and updates the rationale. D6's acceptance names the waiting run by its worktree.
- **F8** (fixed differently, see frontmatter): D4 lists two hubs of one shortname with their paths and has `/h/<shortname>` answer `Lookup`'s way forward. D3's tier1 bullet covers it.
- **F9**:
  - A Constraint pins htmx 2's default `responseHandling`.
  - D2's meta tag sets it to swap the 409 and 422 answers, and D9's refusal answers 422.
  - D2's acceptance covers the meta tag.
  - Unverified: the default was taken from the htmx 2 configuration reference, not checked against a vendored file, since none exists yet.
- **F10**:
  - D1's third bullet is tier0, D3's second is tier1, and D12's second is split into a tier1 and a tier0 test.
  - A PATTERN-hub-view bullet names a tier0 scan that finds no production package but `internal/hubview` starting an HTTP server. It lands in part 3, since `internal/boardserve/run.go` is today the one package that serves HTTP.
- **F11** (fixed differently, see frontmatter): D3 states how `open` hands its path, who may hand one, the check a handed path must pass, and the bound on what a handed path lets through.
- **F12**: D9 registers each child under its run's or the hub's `runproc` owner with `runproc.ChildRecord`. It says the record's removal is new in `runproc`.
- **F13**: D15 says dev mode reads the layouts from the directory for every hub, and that a re-exec keeps the dev directory, which D1's state file now holds.
- **F14**: D1 says a fresh serve keeps the previous state file's hub paths that pass D3's check.
- **F15**: D11's guard bullet is replaced with a tier0 test rendering A5 from a `landingshed` record with no GitHub client reachable. That test does not depend on the unverified fact of which `landingshed` file holds the reader.
- **F16**: D6 names the case and the key. The case is a run whose wait moves between machines, which `internal/gatecli/farmchoice.go` does. The key is the worktree root and the tier.
- **F17**: D8's throttle switch is per farm machine row and passes the machine name as the positional argument.
- **F18**: D11 makes A4's and A6's run links plain text until the Runs layout exists.
- **F19**:
  - Both old Open risks bullets are dropped.
  - The Scope Out line no longer points at Open risks.
  - A Constraint states the tenting confinement layer and the `on` and `off` display.
  - In `_lym/discussion/support-log.md`, Q10 and Q11 are marked resolved and a Round 1 entry records what superseded the earlier lines.

No test was added or changed, since the target is a decision record, so the red-check does not apply.

### Gate repair

The gate found two citation paths the task creates that the changes did not mark: `internal/viewcli` in D3 and `internal/hubview` in the PATTERN-hub-view acceptance bullet.
Both now carry ` (new)` after the closing backtick.

## Self-check

| Lens | Severity | Finding | Disposition |
| --- | --- | --- | --- |
| fix-consistency, fix-way-forward 1, fix-proposal 1 (merged) | MEDIUM | Dev mode's POST refusal blocks `/hubs` | fixed: D15 exempts `/hubs` and bounds what it lets through |
| fix-consistency | LOW | Support-log history still points at the old Open risks | fixed: Round 1 entry in the support log |
| fix-claims 1 | MEDIUM | `hubgeom` builds no geometry from a path | fixed: D3 and D10 resolve through `lymcwd.ResolveWorktree` in `internal/viewcli` |
| fix-claims 2 | MEDIUM | D1 and D3 claim the run-agent refusal keeps a run's agent from handing a path | fixed: both now name D2's bound |
| fix-claims 3, fix-way-forward 4 (merged) | LOW | `runproc` exports no record removal | fixed: D9 names the removal as new in `runproc` |
| fix-way-forward 2, fix-proposal 2 (merged) | MEDIUM | A dropped duplicate-shortname path lands `open` on the other hub | fixed: D3 keeps it under D4's rule, and the acceptance bullet was changed |
| fix-way-forward 3 | LOW | The dev-mode switch ends a server with a child in flight | fixed: D15 waits as D1's re-exec does |
| fix-proposal 3 | MEDIUM | The farm switch's drain and its no-start on on are unstated | fixed: D8 states both, and the rationale was corrected |

Every fork returned a report. None of them created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.
