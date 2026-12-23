```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the board entry's goal.

**Decisions** (the `## Goal` points; the record has no `Added after Discussion` entries)
- G1: remove `internal/tenting`, its policies and `lym tenter`.
- G2: remove the host git policy and its requests in `internal/fabricengine`.
- G3: remove every inside-a-tent check in `gitexec`, `githubclient`, `creelengine`, `cmd/lym` and every importer of `internal/tenting`.
- G4: remove `internal/autorunfiles` if nothing outside tenting uses it.
- G5: remove the tenter lines in `go.mod` and `go.sum`.
- G6: remove tent passages in docs, PATTERN entries, contracts, stencils and command help.
- R1: delete, build nothing in its place, and keep each command's behaviour outside a tent.
- R2: keep the protections that work without a tent.
- R3: lym ignores a leftover `_tenter/`.
- R4: research records and design drawings stay as they are.
- R5: add no test that something is gone.
- R6: a word search finds only history, research records and the retired config keys.

**Change → decision**

| Change | Traces to |
|---|---|
| `internal/tenting`, `runTenter` and its dispatch, `tenterwrapper_test.go`, `testkit/tenterkit` removed | G1 |
| `hostgit.go`, `hostgitrequest.go` removed | G2 |
| gitexec freeze route, start trace and delayed stall timer removed; `createPacketTraceFile` | G3 |
| githubclient tent route and `APIURLEnv` removed; `CredentialDir` always migrates | G3 |
| creelengine tent placement, Slack budget and parent routing removed; `slackRelayCheck` | G3 |
| Checks removed in beam, board, config, creel, fabric, gate, loom, machine, orch, peer, selfreport, slack and tender CLIs, and in landingshed, pairteardown, reedengine and shuttleengine | G3 |
| farmlisten network-namespace check and tent refusals removed | G3 |
| farmlisten serves a peer it cannot read | none, F1 |
| planglyph `ExitCode > 128` condition removed | G3 (it existed for the freeze verb) |
| `missingCapabilitySkip` drops tent reasons, the network-namespace one included | Forced by G1 and G3: at the base only two deleted tests printed that reason |
| `tented_slack_daily_bytes` moved to `RetiredKeys` | Forced by G3, admitted by R6 |
| `go.mod`, `go.sum` | G5 |
| `docs/`, `pattern/`, `PATTERN.md`, package docs, help text | G6 |
| `socketmessages_test.go` | Forced: it rehomes surviving rows of the deleted `TestSocket_TentedPeer`, and the change description names it |
| Ratchet figures, wakeup list, import allowlists, reworded test strings | Forced by the traced changes or R6 |

**Decision → changes**
- G1, G2, G3, G5 and G6 are built by the rows above.
- G4: correctly no change, since `internal/landingshed` still imports `internal/autorunfiles`.
- R1: held except F1.
- R2: no hunk removes a named protection.
- R3: no code names `_tenter`.
- R4: the diffstat shows no file under `docs/research`, `docs/benchmarks` or `docs/design`.
- R5: I found no test that only asserts an absence.
- R6: the search finds the drawings, the retired keys with their tests, and one docs-link exemption that names the tag.

**Findings**

1. **F1: MEDIUM, `scope`, `lymnet/farmlisten/socket.go`, `serveClient`.** The listener now serves a gate call or repin whose peer it cannot read, where it used to refuse it.
   - Evidence at the base: `socket.go:150-153` set `peer.tented = true` on a `readPeer` error, and `peerRefusal` (`:326`) then refused.
   - Evidence at HEAD: the error is only logged. The empty `socketPeer` has no pidfd and `reaped` false, so `gone()` answers false in `peer_linux.go` and `exitedPeerRefusal` returns "".
   - A failed `SO_PEERPIDFD` read other than `EINVAL`, `ESRCH` or `ENOPROTOOPT` can happen to a caller outside a tent. That caller's outcome changes, and the exited-process check is skipped for it.
   - R1 says "Each command keeps its behaviour outside a tent." No goal point asks for this change. The change description only declares it, and no commit carries a `Pattern-Departure:` trailer.
   - creel's `resolve` in `internal/creelengine/server.go` still refuses on the same error.
   - Fix: refuse the call when `readPeer` fails, with a reason that says the caller could not be read and to re-run the gate call.

2. **F2: NIT, `scope`, `internal/gatecli/counters.go:96-97,110`.** The Landlock and user-bus skip reasons stay although no test prints them.
   - The search finds "an area needs Landlock ABI 9" and "an area needs the user bus" only in the regexp's comment and its own test rows (`counters_test.go:192-193`). `docs/gate-farm.md:772` and `internal/gatecli/farmdoc.go:393` describe them.
   - No Go test outside research printed either phrase at the base, so the diff did not orphan them. That they are tent leftovers is my inference from the wording.
   - Fix: drop both alternatives with their two test rows and the two doc passages, or leave them if another repository's tests rely on them.

**Tool calls**
1. The diffstat for docs, `lymnet` and `pattern`, the base versions of farmlisten's peer code, and the `counters.go` diff with its skip users. My context held only a summary of these.
2. A search for Landlock, user-bus and namespace wording at HEAD and at the base, to see which tests still print each skip reason. The earlier search was cut off before these packages.

I created no throwaway repository.
