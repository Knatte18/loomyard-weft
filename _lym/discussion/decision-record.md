## Goal

```markdown
Both parts change the farm protocol in `internal/farmwire`, `internal/farmserve` and `internal/farmlisten`, so they run as one task.

## A lease hosts a follow-up run

### Seen (2026-12-02)

`budget-package-check`'s D3 asked the farm route's budget re-run to hold its farm attempt's lease until the re-run ends and add no other slot holder.
The farm protocol carries one run per lease: `internal/gateslot/farmlease.go` ends a lease once its `Run` returns.
The run therefore landed option (a) of its Code-Review finding F1 on the parent's ruling:
after a farm attempt whose verdict stands, the budget re-run releases the lease and takes this machine's tier slots through `acquireSlot`.

### Idea

A farm lease hosts a follow-up run, so a farm attempt's budget re-run runs on the farm under the same lease, as D3 first asked.
`runFarm` then calls `checkBudget` before `release()` with a rerunner that runs the narrowed run through that lease.

## Reach the farm away from home, and send a delta

### Seen (2026-12-02)

The farm on Septim serves Neve only on the home network.
The operator is away from home much of the day, and that is when Septim stands idle and suits the farm best.
Neve then sits on a guest network at work, which is much slower than the home LAN, or on mobile data.
Each tier run sends the whole worktree as a tar stream (`internal/farmwire`), about 19 MB of tracked files before compression;
only the module versions the farm lacks are sent beside it.

### Idea

- Neve reaches the farm over a private network, Tailscale as the first choice:
  no open port on the home router, no dynamic DNS, no port forward from Windows into WSL2.
- The farm listens only on the private network address, and the caller names the farm by that address.
- Plain SSH with a port forward was weighed and is more work: router port, dynamic DNS, WSL2 portproxy and an SSH server open to the internet.
- Send the farm a delta instead of the whole tree: the farm keeps a clone per hub, and a run sends its base commit and the diff on top.
  That cuts a run from megabytes to kilobytes, which matters on a slow guest network and on mobile data.
- `septim-farm-trial` measures a tier run over the guest network beside the home LAN: send time and total time.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): septim-farm-trial measurement dropped from this task

Decision: The guest-network against home-LAN measurement is not made in this run; it is filed as a later operator trial.

Rationale: It needs Neve on a guest network or tailnet away from the farm's LAN with the farm paired at its tailnet address, a setup only the operator can make; the farm on Septim is not yet running (swap probe failing).

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - delta-hides-worktree-bytes (class design, severity MEDIUM, open in rounds 1)
  - gatecli-doc-budget-rerun-slots (class consistency, severity MEDIUM, open in rounds 1)
  - gatecli-doc-listen-address (class consistency, severity MEDIUM, open in rounds 1)
  - no-base-tree-layout-test (class design, severity MEDIUM, open in rounds 1)
  - summary-door-two-way (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
