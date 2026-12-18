```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff for correctness (code-correctness lens), running each changed function and branch on concrete inputs.

**Functions and branches checked**

- `shedadapters.DecidedEscalation`, `circling.go:286`:
  - Run directory missing: `LatestRound` → `ResolveRound` stat error, which is returned. Correct; the item goes out unjudged.
  - No round (`round == 0`): returns `(false, nil)`. Correct.
  - Latest round with no escalation record: `(false, nil)`. Correct.
  - Malformed escalation record: returns `ErrEscalationMalformed`. Correct.
  - Escalated round with no decision file: `readCirclingDecision` gives exists=false, so `(false, nil)`. Correct.
  - Pending accept, pending continue, settled accept: each returns true. Correct against its doc.
  - Malformed decision file: the error is wrapped with the path. Correct.
  - Unreadable decision file (I/O error): `readCirclingFile` already names the path, and `DecidedEscalation` prefixes it again (`shedadapters: circling decision &lt;path&gt;: shedadapters: read circling decision &lt;path&gt;: …`). `pendingEscalation` avoids this through its `if decided` check. Cosmetic only, so not raised.
- `pairRunState`, `dobbyrelay.go:142`:
  - Status not found: `(zero, false, nil)`. Correct, matches the old behaviour.
  - Read error: `(zero, found, err)`. Correct.
  - Running, blocked or failed state: returns before any recipe read. Correct; drop decisions for non-awaiting runs are unchanged.
  - Awaiting at a non-Bouncer row: `isBouncer` false, so `(reading, true, nil)`. Correct.
  - Awaiting at a Bouncer row whose `DecidedEscalation` errors (malformed decision file): returns `(reading, true, err)`, and `settledStop` discards the reading on any error and lets the item out. A run that has moved on to a different halt key (the case `EscalationWhoseRunAwaitsAtAnotherStopIsDropped` covers) now goes out instead of being dropped. This is a narrow regression, listed below as F3. The summary's "as before" is inexact.
- `settledStop`, `settled.go:67`:
  - Awaiting with `EscalationDecided` true: returns true for a run-watch halt line and for an escalation-stamped post or notice, whatever the halt key. Taken on its own it does what its doc says. Traced through its callers, it drops a stop the parent must act on (F1).
- `RunStatus.EscalationDecided`, `relayer.go:93`: a plain field; its zero value keeps the old behaviour. Correct.

**Findings**

F1. BLOCKING, design. Location: `internal/relayengine/settled.go:67`, wired by `internal/beamcli/dobbyrelay.go:163`.
- **Summary:** an arbiter hand-on, or a hand-back, at a review or budget escalation whose decision file the arbiter already recorded is silently dropped. Nothing tells the parent the run awaits it.
- **Concrete run:**
  1. The Bouncer escalates with cause budget, and the run awaits at Code-Bouncer.
  2. The arbiter records `lym loom circling accept`, which the budget rules leave open, then dies or fails its resume precondition. Examples: commits with no goto (`shedarbiter/call.go:527`), a readEdits problem (`call.go:492`), or a died or API-error session (`call.go:444-446`).
  3. `handOnWith` → `withdrawClosedDecision` (`shedarbiter/budget.go:109`) withdraws the decision only when the budget rules close it. In every other case the pending decision file stays.
  4. Every arbiter hand-on keeps its decision file at a decision-cause escalation as well, since that withdraw runs only for budget.
  5. The driver hands back (`sheddriver/drive.go:1090`). The stop keeps its recorded escalation class (`sheddriver/stopidentity.go:152-155`), so its notice carries a review or budget escalation stamp with this stop's own halt key.
  6. At the relay, `escalationStamp` matches, the state is awaiting, and `pairRunState` sets `EscalationDecided` = true because the latest round holds both an escalation record and a decision file. `settledStop` returns true and the notice is dropped (`settled.go:67-68`). The run-watch halt line for the same stop is dropped by the same branch.
- **Result:** the run stays awaiting. `lym loom resume` needs someone to run it (`loomcli/resume.go:230-250`, `loomcli/circling.go:2`), and the hand-on's own question to the parent says "decide it yourself" (`call.go:594`). The parent never receives it.
- **Root cause:** a recorded decision does not mean the resume "is due or under way". The relay cannot tell an arbiter that resumed from one that handed on with its decision still recorded.
- **Fix:** gate the drop on a fact that only holds when a resume is applying the decision. Options:
  - drop only while an arbiter attempt is in flight or concluded with `resume`;
  - never judge a hand-back notice by `EscalationDecided`;
  - let the item through when the decision is not settled and no driver holds the run lock.
- **Evidence:** `shedarbiter/call.go:474-504, 577-609`; `shedarbiter/budget.go:101-124`; `sheddriver/stopidentity.go:141-159`; `sheddriver/drive.go:1090-1112`; `relayengine/settled.go:47-70`.

F2. MEDIUM, design. Location: `internal/shedadapters/circling.go:286` (doc at `:283`), as used by `settled.go:67`.
- **Summary:** the doc's claim "Such a round awaits no one's decision any more … resume is due or under way" is false when the parent records `lym loom circling accept|continue` with no batten run watching the child.
- **Concrete run:** the decision file is written and the run stays awaiting until someone runs `lym loom resume` (`loomcli/circling.go:2`, `loomcli/resume.go:236-238`). A halt line handed in that window is dropped. If whoever recorded the decision forgets to resume, the orch gets no line about a run that is still stopped.
- **Fix:** narrow the contract to "decided", and have the relay's drop also require that a resume is under way, such as a driver lock held. The same remedy as F1.

F3. LOW, design. Location: `internal/beamcli/dobbyrelay.go:159-164`.
- **Summary:** an error from the new `BouncerRunSubdir` or `DecidedEscalation` read discards the whole reading. A drop that depended only on run state and halt key, a stamped escalation whose run now awaits under another halt key, no longer happens.
- **Concrete run:** awaiting at Code-Bouncer, halt key `Code-Bouncer#2`, a malformed decision file, and an item stamped `Code-Bouncer#1`. Before the change the item was dropped; now it goes out.
- **Fix:** return the state reading with `EscalationDecided` false and log the read error, or have `settledStop` still apply the halt-key rule when only the decision read failed. Also correct the summary's "as before".

Tool calls:
1. `grep` of `drivehandback.go` `handBackRun` and arbiterstop `Eligibility`: confirms that the hand-back notice is sent through `Notify`, which the manifest did not cover.

No throwaway repositories were created.
