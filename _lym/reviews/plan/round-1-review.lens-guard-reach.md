```yaml
lens: guard-reach
outcome: reported
```

**Guard-reach list (per guard a card adds or moves: reachable or not)**

- **Card 1, `judgeHoldWrite`:**
  - Another machine's hold stands: reachable (`holdwrite.go:67-79`).
  - A same-kind, same-subjects repeat: reachable.
  - Another machine's hold after one of this machine's: reachable.
  - The site does not recur elsewhere.
- **Card 2:**
  - `syncStepProgressed`: reachable.
  - `owedEntryStands`, an entry the pusher rewrote between `pushledger.Read` and `Update`: reachable, but only under concurrency (`sync.go:63-80`).
  - The not-found row: reachable when another settle drops the entry first.
- **Card 5, `SetHoldSetterBeforePush`:** reachable for `FixHold` and `ClearHold`, the only consumers of `holdSetterBeforePushHooks` (`holdwrite.go:21-29`). The card plants it only for those two setters.
- **Card 10, `judgeRunSettingsCaller` (every `callerRead` step):**
  - Sandbox check fails or says no: reachable.
  - An orch link outside its beam: reachable.
  - The stored project as a second link: reachable only on an existing entry whose project changes (`runsettings.go:203-207`).
- **Card 11:**
  - `splitStrandListing`, all branches: reachable.
  - `importNextStep` "recorded and tented": reachable (`ImportIssue` returns `Recorded` before the tented check, `intake.go:530-533`).
  - `closeRefusal` pull request and closed issue: reachable through `issueToClose`, for both the operator and the strand.
- **Card 12 flow rows:** reachable (close failure through `fakeInbox`, unresolved repo through `hubRepo`).
- **Card 14:**
  - `judgeTentedSend`: reachable.
  - `judgeSlackBudget` first and repeat refusal: reachable.
  - `judgeSenderTented` "no pane": the state is reachable through two causes, but the card names only one (finding 1).
- **Card 15, `deliveryAction`:**
  - Inject, hook wake and notice: reachable.
  - "Empty snapshot, reminded": reachable under another sender's hold. `hasPending` counts every unread message and queued inject (`deliver.go:514-534`), while `snapshot` filters by hold owner (`deliver.go:609-630`).
- **Card 16:**
  - `refuseUnhookedInterrupt`: reachable.
  - `interruptRefusalError` hold, pause-lifted and default (pause-unreadable): reachable (`verbs.go:1205-1230`).
  - `checkHoldRequest` "may not hold another strand": reachable.
  - `checkHoldRequest` orch refusal: reachable only for a privileged non-program sender (finding 2).
- **Card 22:**
  - `failingWindow`: reachable at both sites (`inbound.go:840-843`, `bridgein.go:546-549`), and both give up at `&gt;= retryWindow`. No third site exists.
  - `owedAfterFailure`: reachable.
  - `refusalDrops`: reachable at both cap sites (`outbound.go:385`, `bridgeout.go:370`). No third site exists.
  - `pastMachineRetention`: reachable. Its one site is `bridgein.go:287`, and no other `MachineInboundRetention` check exists in the package.
- **Card 23:**
  - `relayLockWait` re-exec branch: reachable (`relay.go:276-279`).
  - `firstReadOutcome` strand-pane and other refusal: reachable.
  - `forwardedToEnsure` open channel, retired beam and prime orch: reachable.
  - `forwardedToEnsure` unreadable slug: reachable only through a forwarding entry whose name does not parse.
- **Card 26, the cap tests:** the over-cap branch is reachable. The floor check (`buildercalls.go:88-89`) passes for boardengine, boardcli and creelcli, since each keeps hubforge sites (accountlisting, open, triagestart and the flows).

**Findings**

1. **MEDIUM, design. `_lym/plan/14-creelengine-tenting-rules.md`, Intent bullet on `judgeSenderTented`.**
   The card words the no-pane branch as "tented only when the pane listing was unreadable". Today that branch also counts a sender as tented when any live strand's pane process is unknown: `paneOfPeer` sets `unreadable` for `PanePID &lt;= 0` (`internal/creelengine/identity.go:165-167`), and `senderTented` returns `unreadable != ""` (`internal/creelengine/tenting.go:91-93`).
   If the facts carry only whether the listing failed, that path reads untented, and a tented sender's mail to an untented strand gets through.
   Fix: the facts carry `paneOfPeer`'s `unreadable` result, and the table has a row for a live strand with no pane pid.

2. **LOW, consistency. `_lym/plan/16-creelengine-mail-rules.md`, `TestMailRules` rows.**
   The row "a strand holding an orch" cannot reach the orch-hold refusal when the strand is a task session. `privileged()` is `Kind != KindStrand || isOrchName(Name)` (`internal/creelengine/seam.go:185-186`), so a task strand trips the first check, "may not hold another strand" (`verbs.go` `Store.Hold`), before the orch check.
   The orch refusal is reachable only for an orch strand, such as one holding itself or another orch, or an EXTERNAL sender.
   Fix: the row names an orch strand or EXTERNAL as the sender, and asserts the orch refusal's text.

Tool calls:
1. `privileged()`, the interrupt refusal kinds and `hasPending`: the manifest did not hold the definition of `Sender.privileged`, the `refusalKind` set, or `hasPending` against `snapshot`.
2. A grep of slackengine for `MachineInboundRetention`, `failingKey`/`failingSince` and `refusalCap`: to check whether the guarded sites recur outside the methods cards 22 and 23 name.

No throwaway repository created.
