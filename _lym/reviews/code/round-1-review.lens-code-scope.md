```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. The record has no `Added after Discussion` entries and no `## Rulings`. The board entry's Expected section gives three goal points:
- **G1:** runs that reach Finalize on the same parent close together in time land as one batch through one gate.
- **G2:** a run that arrives while the holder's gate has only just started joins the batch, for example by restarting a young batch gate.
- **G3:** at the least, a run that pre-gates while it waits gates its merge onto the holder's head, not the old parent tip.

**Changes, and what each traces to:**
- **C1, gate mark in the landing queue → G2.** `internal/landingqueue/queue.go`: `GateMark`, `WriteGateMark`, `ReadGateMark`, `RemoveGateMark`, the `gate.mark` name. The `alive` refactor is forced by the dead-leader read. `doc.go` and `queue_test.go` are forced.
- **C2, config key `landing.batch_restart_min` → G2.** It sets the "young" window. `config.go` (BatchRestartMin, BatchRestart), `keynames.go`, `template.yaml`; `config_test.go` is forced.
- **C3, leader watches its gate and stops it for a joining run → G2, G1.** All of `finalize_join.go`: leadQueued, gateWatched, watchForJoiner, joiningRun. Plus the `fz.join` state, the joined branches in `landUnderLock`, `gateAndFix` and `leadBatch`, and the `gateChainCommit` and `checkGate` wrapping.
- **C4, joining run skips its pre-verify when the holder's batch can take it → G1.** This is what removes the wasted second gate. `leftToLeader` and `leaderTakesRun` in `finalize_join.go`, and the `preVerify` guard in `finalize_preverify.go`.
- **C5, lead step moved from `finalize.go` into `leadQueued` → forced by C3.** C3 has to call it again from the retry loop. The `retried` rework is forced by the new `continue`.
- **C6, file-length ratchet entry for `finalize.go`, 1716 → 1712 → forced by C5.** `cmd/lym/filelength_test.go`.
- **C7, prose → forced by C1–C4.** `docs/overview.md`, `contracts/orchrole/role-landing-halts.md`, `internal/landingshed/doc.go`, `pattern/PATTERN-landing.md`, `pattern/PATTERN-daemon-wakeups.md`. The daemon-wakeups entry is forced by the new poll loop.
- **C8, tests → forced by C1–C4.** `finalize_join_test.go`, the new row in `finalize_preverify_test.go`, the new phase in `internal/loomcli/finalize_queue_batch_test.go`.

**Decisions, and the changes that build each:**
- **G1:** C3 and C4.
- **G2:** C1, C2 and C3.
- **G3:** none. The change description says so under "Not done", and the entry offers G3 only as a fallback ("At the least") to G1/G2, which C1–C4 build. A run arriving after `landing.batch_restart_min` still pre-verifies against the old tip and may gate twice. That matches the entry's "close together in time" wording, so it is not a scope gap.

**Findings: none.** Every change traces to G1 or G2 or is forced by one that does. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed. No goal point is left unbuilt beyond G3's fallback, which G2 replaces.

Tool calls: none. I made no throwaway repositories.
