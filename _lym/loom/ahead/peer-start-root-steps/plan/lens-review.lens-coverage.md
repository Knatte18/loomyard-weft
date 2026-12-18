```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked each decision and acceptance criterion against the cards and their planned tests. No further tool calls were made.

1. MEDIUM — D10 criterion (logon task runs nothing in the distribution as root), card 4: the test asserts the wrong thing.
   - Card 4 has the logon task run `wsl.exe -d <distro> -e sleep infinity` and `wsl.exe -d <distro> -e hostname -I` with no `-u`.
   - Without `-u`, wsl runs the distribution's default user, which can be root. Today's code also runs `wsl -u root -e hostname -I` (`internal/gatecli/farmssh.go` `farmPointPortCommand`).
   - The planned check is only "holds no `-u root`", so it passes while the task still runs as root on a root-default distribution.
   - Fix: every `wsl.exe` call in the logon command passes `-u <operator user>`, and the tier0 test asserts that on each call, not just the absence of `-u root`.
   - Evidence: `_lym/plan/04-root-step-scripts.md` Intent (the logon task's steps) and Tests (the decoded logon command's checks).

2. MEDIUM — D8 (the root step leaves the farm user's `authorized_keys` empty and root-owned), card 4: no test covers this.
   - The step guards the case D8 names: an `authorized_keys` written by an older root step still lets a revoked key log in.
   - That makes it a critical guard. Yet `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` checks only the drop-in, the wrapper order and the `runuser` lines.
   - The tier1 sshd test hands in an empty `AuthorizedKeys` itself, so it never reads what the script writes.
   - Fix: the tier0 test asserts the script's step that writes an empty, root-owned 0644 `authorized_keys`.
   - Evidence: `04-root-step-scripts.md` Intent ("leaves the farm user's `.ssh` root-owned…") and its Tests paragraph.

3. MEDIUM — card 10's refused-lingering row rests on a recording that cannot be made as written.
   - The `TestPeerStart` row "a refused lingering prints the root step" needs a recorded refused `enable-linger`.
   - Card 8 says each recording comes "from a real run on this machine". But D10's rationale says polkit's `set-self-linger` defaults to `yes` on this machine, so enabling one's own linger is never refused here.
   - The stand-ins rule says a failure the stand-in answers must be a recorded failure.
   - Fix: card 8 names how the refusal is recorded. One way is `loginctl enable-linger <another user>` run unprivileged, which polkit refuses. Otherwise the row cannot be built.
   - Evidence: `08-farm-process-units.md` (the recorded boundary), `10-peer-start-verb.md` Tests, `pattern/PATTERN-test-stand-ins.md:81-84`.

4. MEDIUM — D9 (a script reruns for an approved package the machine lacks; the `packages` word's line names the farm machine's root step), cards 4, 9 and 13: the line names a step that cannot help, and nothing installs hub packages any more.
   - The Windows script no longer installs packages, and `RootSteps.Packages` is empty in this part.
   - `LackingRootSteps` checks only `farmBasePackages`. So the pair line and `farmLackingWarning` send the operator to `lym peer start` for a lacking hub package (e.g. `libicu-dev`), and it prints nothing to run.
   - No test exercises that path, and hub packages are left with no installer until D13 lands.
   - Fix options: carry the hub packages the sender's probe names into `RootSteps.Packages`, or state the gap as a recorded decision.
   - Evidence: overview `## Shared Decisions` "packages"; `13-hub-drops-windows-script.md` Intent; `09-start-engine.md` `LackingRootSteps`.

5. LOW — criterion "a change recorded before the policy directory exists reaches the policy once it does", card 9: the path through `lym peer start` is untested.
   - `Start` calls `SyncPolicy`, and the record names `lym peer start` as one of the two paths that write the policy.
   - Neither `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps` nor `TestPeerStart` has a row where a missing policy directory later appears and `Start` writes it. Only `SyncPolicy` (card 2) and the peer service (card 7) are tested.
   - Evidence: `09-start-engine.md` Tests rows; D8 in `decision-record.md`.

6. LOW — D11 (the exception's run does not count as having started the peer service), cards 10 and 12: nothing pins this.
   - `runStart` "then records `RecordPeerServiceStarted`" after the starts. No `TestPeerStart` row asserts that the exception run leaves `PeerService` unset.
   - Card 12 tests only a record that already lacks it.
   - Evidence: `10-peer-start-verb.md` Intent (the start steps) and Tests (the exception row).

7. LOW — D8 (a verb on a machine with no policy directory names `lym peer start`), card 10: no assertion follows the reworded note.
   - `policyNote` is reworded, but `TestPeerVerbs` keeps only its "no policy directory" check (`internal/peercli/cli_test.go:433`). Nothing asserts the new way forward.
   - Evidence: `10-peer-start-verb.md` Tests.

8. LOW — the tiers stated in the criteria. The record gives tier1 for:
   - the D8/D9 parking bullet's record parts;
   - "a change recorded before the policy directory exists" (D8);
   - `lym peer start` against a recorded `systemctl` boundary (D10, D11);
   - the own-user server beside the unit (D10);
   - the D11 port and mode rows.

   The plan tests these parts in tier0. It records why in `## Shared Decisions` "test tiers", citing PATTERN-test-speed. Reported so the deviation from the record is visible; the behaviour is still covered.

9. LOW — D9 criterion (the peer setup script installs the farm user's `lym`), card 4: the tier0 test lists no assertion of the install step (`runuser -u lymfarm … < <lym>`). Only the earlier tier1 test, which card 4 deletes, pinned the quoted `lym` path.
   - Evidence: `04-root-step-scripts.md` Tests; `lymnet/peerengine/setup_integration_test.go:108`.

Tool calls beyond the context: none.
