```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked whether each planned test row reaches its branch and fails when the code is wrong, and whether each new test is admitted.

1. **BLOCKING** (card 4, `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`): the "runs no farm-user file as root" assertion fails on a correct script.
   - The row wants every line naming `/var/lib/lymfarm/` that runs a program to run behind `runuser -u lymfarm`.
   - The script writes the login and the keys wrapper as root with `printf '%s' '<content>' >"$file"`, through `writeFile` (`lymnet/peerengine/setup.go:246-253`).
   - Both contents name `/var/lib/lymfarm/lym`: the login through `LoginScript` (`lymnet/peerengine/login.go:62,70`), and the wrapper as card 4's own `exec <installDir>/lym farm keys`.
   - So a correct script has root-run lines naming that path, and the check fails.
   - Fix: assert on executed paths only, meaning a command's first word or an `exec`/`sh` target outside a quoted `printf` payload, or check that no line opens with the install path.
2. **MEDIUM** (card 1, `TestPolicyFileFollowsEveryChange`): the narrowing row reaches the key-change branch, not the narrowing one.
   - The test's `approve` helper takes a token from `offerToken`, which calls `machineDirs(t, trustedSeed, false)`. That is a fresh state directory each call (`lymnet/peerengine/peerengine_test.go:58-66`), so `ensurePeerKey` makes a new key each time (`offer.go:160-187`).
   - The second `approve(t, dirs, "eta", true, hub("seven"))` therefore changes eta's key. Under card 1's rule it parks all of eta's ports and pins fresh ones.
   - The narrowing rule ("dropped port follows the same rule") is then never driven.
   - Fix: the card states that the narrowing row re-approves with no token or with the same token.
   - The key-change row is reached either way.
3. **MEDIUM** (card 1, forced edits it causes in tests): `farmkit.WritePolicy` turns into a key change for any peer it rewrites.
   - `farmkit.WritePolicy` goes through `writePolicyThroughRecord` → `setPeers`, which makes a fresh offer, and so a fresh key, on every write (`lymnet/testkit/farmkit/peers.go:137-148`).
   - After card 1, every rewrite of a policy that keeps the kit peer is a key change: it parks the old ports and pins new ones.
   - Tests that rewrite the same peer's policy and may rely on a stable port:
     - `lymnet/farmserve/connection_test.go:239`, `:285`, `:480`
     - `lymnet/farmserve/listenersocket_integration_linux_test.go:296`
   - No card lists them, and none lists `farmkit#setPeers`.
   - Fix: `setPeers` reuses one key per peer name, or re-approves an existing peer with no token. List it on card 1.
4. **MEDIUM** (cards 8, 10 and 12, `farmkit.Systemd` fake): no row can seed a loaded unit or pick a refused `enable-linger`.
   - Card 12's rows "a loaded farm server unit is started through `systemctl --user start`" and "the peer service … through its unit when loaded" need the fake to report a unit as loaded before `lym machine start` runs.
   - Card 8 gives the fake only `NewSystemd(t)` and `Run`. Its state moves only on `enable` and `start`, and there is no seed.
   - Card 10's "a refused lingering" row and card 8's `KeepLinger` row likewise need a way to select the refused `enable-linger` recording. None is named.
   - Fix: list a seed method on `farmkit.Systemd` (unit state, linger refused) on card 8, or have card 12's rows reach "loaded" by running `UserUnits.Keep` first.
5. **MEDIUM** (card 8, recordings): as card 8 describes it, the refused `enable-linger` recording cannot be made from the user's own linger on this machine.
   - D10 states that `set-self-linger` defaults to yes in systemd 259 on this machine.
   - A refusal can be recorded only by enabling linger for another user without privileges. Card 8 does not name that command.
   - PATTERN-test-stand-ins requires that "A failure it answers is a recorded failure".
   - Fix: name the recording command, for example `loginctl --no-ask-password enable-linger <other user>`, in its source line.
6. **LOW** (card 4, sshd test row): the "login as `nobody` is refused" row does not fail if either guard alone breaks.
   - A missing `Match User` block alone still refuses, because the wrapper prints nothing for `%u=nobody`.
   - A broken wrapper user check alone still refuses, because the `Match` block keeps sshd from asking for `nobody`.
   - It fails only when both break. State that, or drop the row as defence in depth that no criterion asks for.
7. **LOW** (cards 2 and 3): the missing-`public_key` refusal is tested twice, in card 2's `TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts` row and in card 3's `TestFarmKeysPrintsTheKeyLinesForTheFarmUserAlone` row.
   - Card 3's farm-user row also re-asserts the line's options, which card 2's test pins exactly.
   - Under test economy, card 3 keeps only the exit code and the line count, or card 2 drops its row.
8. **LOW** (card 3): the earlier-build policy row needs its own policy path.
   - The way is `farmkit.ProbeFlagsWithPolicy` (`lymnet/testkit/farmkit/probes.go:112`), which is not under the card's Uses.
   - `entryFlags` builds its policy through the record, so with it alone the row cannot reach a policy with no keys.
9. **LOW** (card 7, `TestThePeerServiceWritesThePolicyOnceItsDirectoryExists`): two gaps.
   - "Reaches the file on the watch event or the next fired recheck" makes the watch branch untested, because the test cannot tell which path wrote the file.
   - The one-second floor after a sync must also wait through the injected `After`, or the test waits out a real second. The card does not say which.
   - `PeerService.FarmUser`'s nil meaning is unstated, while `Recheck` and `After` have stated zero values.
10. **LOW** (card 8, `UserUnits`): the zero values of `Run` and `Booted` on a hand-built `UserUnits` have no stated meaning. Card 10's and card 12's harnesses build one.
11. **LOW** (card 11, `TestPeerVerbs`): the existing rows run `offer --ssh ssh://lymfarm@…:22` on farm-user machines that never ran `lym peer start`, so their record holds no `SSHPort`.
    - The new rule refuses "a port other than the recorded one".
    - The card does not say whether a destination with no recorded port is refused, so the existing rows may break or need a start first.

Tool calls:
- One grep of `farmkit.WritePolicy(` and `farmkit.PolicyFile(` uses in lymnet tests, with the bodies of `PolicyFile`, `WritePolicy` and `ProbeFlags`. My context lacked which tests rewrite one peer's policy, which finding 3 needed.
