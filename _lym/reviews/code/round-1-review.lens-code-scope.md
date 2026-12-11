```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map the diff's changes to the goal points of the decision record.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries. The goal points come from the closing line of `## Goal`:
- G1: drop a message that fails permanently.
- G2: drop a message once it has failed a bounded number of times.
- G3: record each drop as a hub event.
- G4: end the read only on a transient error.

**Changes and what they trace to:**
- **C1** (`mailbox.go` `readMailbox` and `dropFailedMessage`): a failed message is either dropped and the read goes on, or the read ends. Traces to G1, G2 and G4.
- **C2** (`mailbox.go` `failsEveryRetry`, and `forwardPost` now wrapping `dobbyengine.ErrNoOrchStrand`): sorts out which failures are permanent. Traces to G1. The wrap is forced by the check, since `errors.Is` needs a sentinel.
- **C3** (`maxMessageAttempts`, `relayRecord.Attempts` in `relay.go`, the count write in `dropFailedMessage`, and the counts cleared in `readMailbox` on an acknowledged read): traces to G2.
- **C4** (the `logger.Warn` and `m.record` hub event in `dropFailedMessage`): traces to G3.
- **C5** (the new paragraph in `doc.go`): forced by C1 to C3, because the package doc describes the mailbox read.
- **C6** (`module_test.go` `TestModule_DropsAMailboxMessageThatKeepsFailing`): forced by C1 to C4. It is the test of the changed behaviour.

**Decisions and the changes that build them:**
- G1: C1, C2.
- G2: C1, C3.
- G3: C4.
- G4: C1. A failure not sorted as permanent ends the read until the bound; the goal's "or after a bounded count" allows that.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built by at least one change. Whether the code that builds G1 and G4 works correctly is for the code-correctness lens. That covers which errors `failsEveryRetry` treats as permanent, and dropped messages being handled again on a later read. I raise neither here.

Tool calls: none; the inherited context held the decision record, the diff and the commit log.

No throwaway repositories created.
