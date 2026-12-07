---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The cross-hub branch requires the exact role orch, not creelengine.IsOrchStrand as proposed, since that also accepts orch-N and PATTERN-agent-addressing (and internal/creelengine/receive.go) give authority across hubs to the exact orch name alone. The trust read sits in creelcli.HubTrusts, so orchcli gains no config import, and it is measured against the calling strand's hub rather than the working directory's."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## What changed

Commits `a86b59df2` and `c6c922da2`.

- F1: `rc-on --strand` on another hub's strand needs the exact `orch` caller and that hub's `creel.trusted_hubs` listing the caller's repository, on Linux.
  The unverified facts: `hubregistry.RepositoryName` is exported, but an area hub's name must come from its record, so the check uses creelcli's hub directory.
- F2: on Linux the caller is placed among the strands of the working directory's hub and of the hub `$LYM_STRAND_NAME` names (`paneStrandAmong`).
- F3: a caller in no strand's pane is refused.
- F4: a new Go-client verb `pending-command` (`Store.PendingCommand`, covering queued and sending) answers the unverified point.
  `rc-on --strand` reports a pending command as queued; the RC click refuses it.
- F5: a strand naming itself with a marked pane gets `connected: true`.
- F6: the `GoClient.InjectCommand` doc names any strand.
- F7: the verb branches on `Changed("strand")`.
- Gate findings: `Use` no longer names the optional `--strand` flag.
  The queued-inject readers moved to `internal/creelengine/queued.go`, and the `verbs.go` ratchet entry dropped from 1535 to 1505.
- Docs: package docs of creelengine, creelcli and orchcli, the verb's help, the orch role and the change description.

Gate: `lym gate test ./cmd/lym ./contracts/... ./internal/creelengine ./internal/creelcli ./internal/orchcli` passed in tier0.
`go vet` and comment lint are clean, and the change description validates.
After that run, two comment-only edits (`protocol.go`, `orchcli/doc.go`) went into `c6c922da2`; comment lint passed on them.

Red checks, each run with the covered code broken and then restored:

- `TestRemoteControlOnStrand`: the rows for an outside process, an untrusted hub, a third strand of another hub, a pending command,
  a marked self, an empty name and a numbered orch failed, as did `StrandNamingAnotherIsRefused`.
  Swapped trust arguments failed `AnotherHubsStrandIsQueuedInThatHub`.
- `TestTurnOnRemoteControl/PendingCommandRefuses`: failed, the command was injected.
- `TestPaneStrandAmong`: both second-hub rows failed when only the first hub was read.
- `TestHubDirectory` trust subtest: failed when every hub was trusted.
- `TestStore_InjectAndHold` remote-control row: failed when `PendingCommand` returned 0.

## Self-check

- fix-code-correctness, BLOCKING, cross-hub authority reaches `orch-N`: fixed.
- fix-code-correctness, LOW, trust fake ignores argument order: fixed.
- fix-consistency, MEDIUM, cross-hub authority reaches `orch-N`: fixed (same as above).
- fix-consistency, LOW, `pending-command` missing from the creelengine package doc: fixed.
- fix-affected-set, LOW, RC click still queues a second command: fixed.
- fix-affected-set, LOW, protocol field comments omit `pending-command`: fixed.
- fix-proposal, BLOCKING, `IsOrchStrand` lets `orch-N` cross hubs: fixed (same as above).
- fix-proposal, LOW, doc claims no second queue while the click still does: fixed (same click change).
- fix-proposal, LOW, operator audience against the no-pane refusal: disputed, premise false.
  The operator still runs the verb by the RC click and from an orch's pane,
  which the refusal names as its way forward (`internal/orchcli/remotecontrol.go`, `turnOnRemoteControlForStrand`).

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
