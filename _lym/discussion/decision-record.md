## Goal

```markdown
A driver trial of the peer-machines project on real machines, run once every other entry of the project has landed.
The fake-based tests prove the code paths; this trial proves the OS pieces they stand in for:
subordinate ids through `newuidmap` and `newgidmap`, the tmpfs and home mask of the own-user runner,
the sshd drop-in, the forced commands and `permitlisten` lines in `authorized_keys`, and one machine's gate tier run served by the other.

The operator runs it from home, where every machine is on one LAN.

## Machines

- **Neve** (Kubuntu laptop): the sending hub. Runs lym with Claude, has SSH in and out, Tailscale and the Slack bridge.
- **Septim** (Windows 11 desktop, lym under WSL2): the serving machine; it already runs the server farm.
  Today's lym is untested under WSL2, so the trial's first step checks that `lym version`, `lym machine start`
  and an own-user start probe work there before any peer step.
- **OSL46** (Ubuntu work laptop): reachable over SSH on the LAN, no Tailscale; runs lym with Claude and the Slack bridge.
  A second sender once Neve and Septim pass; its Cortex XDR holds each new binary about 10 s and scans every file opened,
  so record its timings apart.

## Steps

1. On each of Neve and Septim, Septim under WSL2: install the release, then run `lym peer start`,
   and record its mode, SSH port and each root step it names as missing.
   The operator takes those root steps by hand, such as subuid and subgid and the sshd drop-in, where the peer setup script asks for it,
   then runs `lym peer start` again until it names none; on Septim, also run the own-user start probe and record each of its named checks.
2. Run `lym peer join` on each machine naming the other, and record what it says each side lacks.
   Then approve the peers on both sides with `lym peer offer` and `lym peer approve`,
   and record the offer and the peer record each side holds (`lym peer list`).
3. From Neve, run one tier 1 `lym gate test --host farm` on a named package with Septim as its farm peer,
   and record where it ran, its time and its result.
   Without `--host farm` the call weighs Neve too and may run there.
4. Revoke the peer on Septim and check that Neve's next `--host farm` gate call is refused with its way forward.

## Cap

One pair of machines, one package, one gate call per step, no repeats.
The operator runs the steps on Septim from a host shell; the run's writer runs the Neve steps from its pane
and commits a report of what ran and what it recorded.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Step 4 revoke dropped

Decision: Step 4 (revoke on Septim, then a refused --host farm call from Neve) is not run. The report states that revoke was not tried live.

Rationale: The operator kept neve approved on Septim with 8 slots so the farm keeps serving the hub's gates; the revoke path stays covered by the fake-based tests only.

### Added after Discussion (parent, 2026-12-19): Step 4 revoke runs after all

Decision: Supersedes 'Step 4 revoke dropped': the operator revoked neve on Septim, so step 4's one refused --host farm call runs and the report records it.

Rationale: The operator had run the revoke and pasted the wrong output first.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dropin-claimed-for-both-machines (class consistency, severity MEDIUM, open in rounds 1)
  - forced-commands-permitlisten-unproved (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
