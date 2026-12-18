```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked whether each sentence the fix added or rewrote holds against the code at HEAD. One finding.

**MEDIUM — D4's new `peer_service` sentences (decision record, D4 first step).** The changed text is: "whose `peer_service` field reads `running` when a service runs under its unit or holds its lock outside one, and `started` when the verb started one; on a machine where no unit can be used, the verb starts one and reads `started` whether or not one already ran."

- **Summary:** A second case is missing. When the unit is neither active nor loaded, a service that holds its lock outside the unit still reads `started`, not `running`.
- **Evidence:** In `lymnet/farmserve/unitstarts.go` (`PeerService`), the case `!usable, !state.Active && !state.Loaded:` returns `StartOutcome{}` from `spawnService` without taking the lock. The lock check with `TryAcquire`, which is the only place `Running: true, Outside: true` is set, runs only when the unit is loaded but inactive. `internal/peercli/join.go:70-73` then maps `Running == false` to `started`.
- **Fix:** Extend the caveat to "where no unit can be used or the unit is not loaded".

Claims that hold:
- **The revoke sentences in D1's Bound and Open risks.** Revoke in `internal/peercli/verbs.go` writes no meeting, because only `lymnet/peerservice/meeting.go` and `link.go` call `RecordMeeting`. Only a running link ends on a withdrawn approval, through `stillApproves` (`link.go:304`, `318`, `355`).
- **The tent refusals at `join.go:30-33` and `start.go:95-97`.** The line numbers are correct.
- **D2's "one `mail` flag for both sides".** `link.go` sets `Mail = d.Mail != nil && theirs.Mail`. The step "restart a peer service whose binary predates peer mail" is right: current binaries always wire `Mail: creelcli.PeerMail{}` (`cmd/lym/farm.go:44`), so a nil `d.Mail` means an older binary.
- **D2's "a peer service stopped on either side" as a not-linked cause.** A clean stop goes through `dropLink`, which records `Linked: false`.
- **The D1 row's "hubforge hub, which has no Slack token or setup".** `testmain` points `XDG_STATE_HOME` and `XDG_CONFIG_HOME` at a temp directory. `githubclient.CredentialDir` resolves under the state directory, so the token path is empty under test.
- **D4's "passes both checks while the peer stays off".** It matches the Open risks entry: nothing resets the record when the service starts.

Tool calls beyond my context:
1. `grep` of `lymnet/farmserve/peerservice.go` and `discovery.go`, plus `githubclient.CredentialDir`: needed where `Discovery.Mail` is set and where the credential directory resolves under test.
2. `grep` for the `PeerHost` `Mail` wiring and for revoke's meeting writes: the first grep missed the wiring site and the revoke body.
3. `grep` for `Mail:` across `internal`/`cmd`, the revoke verb in `verbs.go`, and the files that call `RecordMeeting`: needed to confirm `cmd/lym/farm.go:44` always sets `Mail`, and that revoke writes no meeting.

I created no throwaway repositories.
