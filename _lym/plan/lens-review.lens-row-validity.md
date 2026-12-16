```yaml
lens: row-validity
outcome: reported
```

Task: row-validity lens over the twelve cards.

**MEDIUM — card 1, `TestFarmEntryServesItsCommandWordsAlone`: the `packages` and `port` rows cannot read what they assert.**
- The card runs the entry through `lymbin.StartFarm`. That helper sets only `cmd.Stdin` and `cmd.Stderr` and returns a command already started, so stdout goes nowhere.
- The same gap hits `start`'s "one line naming the log".
- The card names the stdin limit for `forward` but not this one. It needs a shell redirect of stdout to a file, or an own `exec.Command` for the words that need no namespace.
- Evidence: `internal/testkit/lymbin/farm_linux.go`, `startFarmProcess` (sets `cmd.Stdin`, `cmd.Stderr`, then `cmd.Start()`).

**MEDIUM — card 2, `TestPolicyFileFollowsEveryChange`: the revision step cannot tell the two sides apart as written.**
- `machineDirs` names no `Lym`, and no SSH destination is recorded, so `writeSetupScript` writes nothing.
- `Record.Setup` is "raised by every change that rewrites the script". Under that rule it stays 0 in this harness, and the revision "before alpha's revoke" equals the current one.
- The card does not say what `RevokedPeer.Setup` gets when no script is written. If it gets 0, and a missing file reads as applied revision 0, the existing check of gamma on port 42103 fails.
- The card should either raise the revision whether or not a script is written, or set `Lym` and an SSH destination in the row and list `internal/peerengine_test#machineDirs`.
- Evidence: `internal/peerengine/peerengine_test.go`, `machineDirs` and the `gamma … 42103` check in `FarmUserMachineKeepsPolicyThroughApproveServeAndRevoke`.

**MEDIUM — card 2, `TestPeerVerbs`: the approve and revoke notes of the farm-user row never hold the script path.**
- In that row only `septim` runs `offer --ssh`; `neve`, which approves and revokes, never does.
- `neve`'s `Record.SSH` is therefore empty, and `setupNote` takes the "names no destination" branch instead.
- Setting `Dirs.Lym` alone does not reach the claimed text. The row needs a `neve offer septim --ssh …` first.
- Evidence: `internal/peercli/cli_test.go`, subtest "an offer then an approval makes the peer listed…".

**MEDIUM — card 7, D5 "names it in the pairing's candidates": the SSH candidate loses its only test.**
- `TestFarmCandidates` drops its two SSH rows, and no planned row replaces them.
- `hub.greet` now picks the candidate from the link's forward. If it sent `Options.Candidates` instead, the farm would store direct-dial addresses it cannot reach and lose the hub at the next redial, and no test would fail.
- A farm end dialling in on `TestRunKeepsItsForwardSession`'s holding row, checking the Candidates frame for `127.0.0.1:<port>`, covers it.
- Evidence: `internal/gatecli/farm_test.go`, `TestFarmCandidates`, rows `TheSSHTransport…`; `internal/farmlisten#hub.greet`.

**MEDIUM — card 4, D5 "the sender's start … paths send those command words": no test reaches a successful `start`.**
- `TestStartScript` goes, and with it the only run of the start program.
- `TestNewFarmPairing` checks the struct alone. In `TestFarmPair`, `answeringSSH` refuses everything but `packages`.
- A wrong word, a bare pairing in place of the handoff, or a lost slot count would pass every gate.
- Card 12's `sshkit.ForcedCommand`, added earlier, could run the real `lym farm entry` behind `lym gate farm start`.
- Evidence: `internal/gatecli/pair_integration_linux_test.go`, `answeringSSH` and `TestStartScript`.

**MEDIUM — card 12, `TestAnOwnUserRunnerTakesRunsOverThePeerLink`: the revoke step could edit the developer's own `authorized_keys`.**
- The step runs the built `lym peer revoke`, whose path comes from `productionDirs`.
- Neither card 11 nor card 12 says whether that path follows `HOME` or the user database, nor that the test sets `HOME`.
- sshd reads the user database's home, so an implementer may well pick that. The row would then touch the real file and miss the test's own.
- Evidence: card 11 "which `productionDirs` fills"; card 12's last step.

**LOW — card 10, `TestPeerLinkRefusesAllButAnApprovedPeersHub`: the environment has no named seam.**
- `runLink(ctx, in, out, d, peer)` takes no command, and the card adds only the hubs field to `deps`.
- The missing-variable, other-command and `hub` rows then need `t.Setenv`, which bars `t.Parallel`.
- The card should name a `deps` field for the two variables, beside `strandName`.
- Evidence: `internal/peercli/cli.go`, `deps`.

**LOW — card 6, `TestRun`'s two-peer subtest: the lease needs two things the card does not name.**
- `listening` places the files under `t.TempDir()`, whose subtest path can pass the 108-byte socket limit. The subtest needs `farmkit.ShortPaths`.
- `askLease` sends a fixed request with no `Peer`, so it reaches the first link, which the test has just closed. The subtest needs its own `gateslot.RequestFarmLease` naming the second peer.
- Evidence: `internal/farmlisten/run_test.go`, `listening`; `internal/farmlisten/socket_test.go:30-37`.

**LOW — card 6: `heldFarm` with no link has no stated meaning.**
- Tests build `&heldFarm{farm: …, conn: …}` by hand and drive `h.provision` with it.
- If `recordHeld` reaches the link through the held farm, a nil link panics once such a path records a cause.
- The card should say that a held farm with no link records nothing.
- Evidence: `internal/farmlisten/provision_frames_test.go:51` and `:115`; `internal/farmlisten#hub.recordHeld`.

Further tool calls:
- Read `internal/testkit/lymbin/farm_linux.go`, the dpkg recording and other users of the helpers card 4 deletes: my context held only signatures and names of these.
- Searched farmserve's tests for loopback dials, `cmd/lym` and `internal/testkit` for a farm start guard, and farmcore's test packages: card 9's "existing rows stand" claim needed it.
- Read hubforge's origin setup, `internal/viewcli/farm_linux_integration_test.go`, `askLease`, `greetAs` and the `farmMachine` test literals: my context lacked their bodies.
