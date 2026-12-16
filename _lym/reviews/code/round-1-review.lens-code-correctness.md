```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I ran the added or changed functions and branches on concrete inputs and failure cases, then listed the results and findings below.

## Cases run

| Function or branch | Case | Result |
|---|---|---|
| `RunEntry` | Empty command, `forward` with extra arguments, bash program, unapproved peer | Correct. Each is refused with the way forward. |
| `RunEntry` `port` | Origin not in the policy | Correct. The refusal names `lym peer approve --hubs a,b,origin`. |
| `startForPeer` | Handoff naming another peer | Correct. Refused. The hub and peer names are checked by `checkServable`/`isPlainName`, so there is no path traversal in the log path. |
| `readLinkPairing` | Own-peer pairing, other peer, other hub, error envelope, oversized line | Correct. The reader keeps the first handshake byte. |
| `readLinkPairing` | EOF before any pairing | Correct (returns `io.ErrUnexpectedEOF`), but see F1 for what `openLink` does with it. |
| `askHubs` | Exit 0 and empty output | Correct. The JSON decode fails with an error. |
| `askHubs` | Exit 0 and `{}` or `{"ok":false}` with no error text | Wrong message. See F1. |
| `followSender` | Sender gone from the record, ask failure, refused destination | Correct. It returns, backs off, or logs once. |
| `followSender` | Sender gone from the record while a hub loop runs | Correct. `openHub` returns `errHubUnlisted` and the hub loop ends. |
| `dialer.passOpened` | Hub unlisted, failed open, handshake failure | Correct, with the doubt in F5. |
| `barsLoopback`/`pinnedPort` | Missing policy, unapproved peer, hostname resolving to loopback | Correct. All loopback candidates are barred, and the resolved connection is closed unread. |
| `authorizedKeysText` | Peer with no hubs | Correct. It gets `restrict,command=` and no `port-forwarding`. |
| `authorizedKeysText` | Peer with hubs | Correct. One `permitlisten` per pinned port. |
| `authorizedKeysText` | Key carrying an option, comment or second line | Correct. The key is re-marshaled to type and data only. |
| `linkLine` / `withLinkLine` / `SyncLinkLine` | No file, a foreign line without a trailing newline, line already present, mode changed to farm-user | Correct. The write is idempotent and foreign lines are untouched. |
| `isLinkLineOf` | `lym-peer-a` against `lym-peer-xa` | Correct. The leading space in the suffix prevents a false match. |
| `Approve`/`Revoke`/`SetServing` | Setup revision and `dropAppliedRevokes` | Correct, except F2. |
| `dropAppliedRevokes` | Applied file missing or unparsable | Correct. It frees nothing. |
| `ClaimForward` | Second hub on the same port, other port, release then re-claim | Correct. |
| `keepForward`/`forwardRound` | Port ask fails, claim fails, session never holds for 20 rounds | Correct. The cause is recorded, the given-up mark is set and later cleared, and the sessions go on. |
| `forwardsGivenUp` | One link has no forward, or is redialing | Correct. It returns "", so the listener never drains. |
| `hold`/`linkOf`/`drop` | Peer unknown to `Options.Peers` | Correct. `admits` turns it away before `hold` dereferences the nil link. |
| `runLink` | Tent, missing env, unapproved peer, other command, hub off, hub not naming the peer, unknown hub, duplicate shortname | Correct. Each is refused with the way forward. |
| `runLink` | Relay ends after the pairing is written | Correct. No envelope is written into the stream. |
| `RelayFarmLink` | Hub with no listen address or token | Correct. Nothing is written to `out` before the refusal. |
| `runRevoke` | Peer already out of the record but its relay line still present | Correct. It removes the line. |
| `runRevoke` | Peer unknown and no line | Correct. It falls through to `Revoke`'s refusal. |
| `farmForwardCommand` | Wildcard and IPv6 listener | Correct. The form is `-R <port>:<host>:<port>` with no listen host. |
| `probeFarmPackages` | Entry prints only the missing names | Correct. |
| `entryFailure` | Exit 255, exit 2, a line starting `lym farm:`, any other exit | Correct. |
| `startFarmOverSSH` | Pairing candidates under the SSH transport | Correct. They are set only after the forward holds. |
| `ListenerDrain` / `servesLinks` | Peer order and destination changes | Correct. |

## Findings

### F1 · LOW · design
- **Location:** `internal/farmserve/link.go` (`openLink`, the `io.ErrUnexpectedEOF` branch, and `askHubs`, the `case err == nil` branch)
- **Summary:** A nil error is formatted with `%w`, so the message reads `%!w(<nil>)`.
- **Run:**
  - In `openLink`, a session that closes its output with exit 0 and no pairing sets `err = cmd.Wait()`, which is nil. `linkFailure(..., nil, ...)` then formats `"the session to sender %s failed: %w"` with a nil error.
  - In `askHubs`, an answer of `{}` or `{"ok":false}` with no error text decodes cleanly, so `decoded` is nil. `fmt.Errorf("the answer is no hub list: %w", decoded)` prints the same artifact.
- **Fix:** Build the error from a fixed text when the cause is nil, for example `errors.New("the session ended before it gave a pairing")`.

### F2 · MEDIUM · design
- **Location:** `internal/peerengine/record.go` (`Approve`, `Revoke`, `SetServing`) and `setup.go#writeSetupScript`
- **Summary:** The policy file is written before the setup script is rendered inside the same record update. A script failure leaves the policy file ahead of the record.
- **Run:**
  - Another peer's stored key does not parse, or `MkdirAll`/`replaceFile` fails.
  - `writeSetupScript` returns an error, so `state.UpdateJSON` rejects the update and the record keeps its old content.
  - `writePolicy` already replaced the policy file with the new content.
  - The farm entry then accepts a newly approved peer that the record lacks, and no port is pinned in the record for it, so a later approval can pin the same port again.
- **Fix:** In each of the three functions, call `writeSetupScript` before `writePolicy`. Alternatively, render the script text first and write both only after both renders succeed.

### F3 · LOW · design
- **Location:** `internal/farmlisten/forward.go#forwardRound`, `setForward`
- **Summary:** A failed port ask records `Port: 0`. This erases the last known port, and `forwardCandidates` then returns nil.
- **Run:**
  - A session ends and the next round's port ask fails.
  - `setForward(peer, 0, false, cause)` zeroes the port in the record.
  - A farm that connects at that moment is told the listener's direct addresses instead of the pinned port.
  - Under the SSH transport those addresses are loopback hosts that the farm's dialer bars, so the farm cannot connect until the next successful round.
- **Fix:** In `setForward`, keep the previous `Port` when the new `port` is 0.

### F4 · LOW · design
- **Location:** `internal/peercli/link.go#runLink` (the `hubs` branch)
- **Summary:** Two live hubs that share a short name are both listed by `hubs`, yet `hub <shortname>` refuses that name.
- **Run:** The runner opens one dial loop per listed name, which is the same key twice, and every `hub` ask then fails with "N live hubs ... have the short name".
- **Fix:** Leave duplicate shortnames out of the `hubs` answer.

### F5 · LOW · design (unverified)
- **Location:** `internal/farmserve/dial.go#passOpened`
- **Summary:** On a handshake failure the `linkConn` may not be closed, which would leave the ssh process running until the session ends by itself.
- **Run:** I did not read `farmwire.Handshake`, so I could not establish whether it closes the connection on failure. If it does not, `passOpened` leaks the ssh process on every failed handshake.
- **Fix:** After a failed `farmwire.Handshake` in `passOpened`, call `raw.Close()`, which is harmless if it is already closed.

## Tool calls
1. `grep` of `checkServable` and `isPlainName` in `internal/farmserve`: to confirm that `startEntryServer`'s log path, built from the sender's hub name, is validated. My context did not hold `pairings.go`.
