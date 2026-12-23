```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims this fix added hold against the code at HEAD.

**1. MEDIUM: D7, "At the first upgrade today's build does the install and keeps no copy, so a farm whose server then fails has none. Nothing is recorded as refused there, and the peer service goes on trying to start the server."**
- **Summary:** This is false for the ordinary first upgrade, where today's farm-user server is running and takes the release from the share.
- **Evidence, own copy:** `swap` in `lymnet/farmserve/update.go:519` renames the server's own binary to `FarmPreviousServerName` and keeps the release record. The login does the same (`lymnet/peerengine/login.go:124`). So the farm user's directory does hold a copy; only the operator's side has none.
- **Evidence, own fallback:** A swapped start whose probes fail calls `restorePrevious` (`lymnet/farmserve/serve.go:270-278`). That puts the previous binary back and records the build and serial as refused through `RefuseStoredRelease` (`lymnet/farmserve/release.go:555`). `swap` also records a refusal when the pre-install probe fails (`update.go:525`).
- **Consequence:** The farm can fall back to today's server by itself, with a recorded refusal. D7's rule for a server that "has not taken the release within a bound" then has the peer service push the refused release over that working server through `release-install`. The login accepts any serial and checks no refusal. That leaves the farm on a build that fails.
- **What would hold:** Limit the statement to the operator's side having no copy, name the server's own fallback, and say what the peer service does when a server refused the release.

**2. LOW: D7, "An install by the new build first keeps the release it replaces beside the release directory, with its manifest, signature, plugin tar and `lym`."**
- **Summary:** This does not cover the machine that signs releases, whose release is not put in place by an install.
- **Evidence:** The deploy renames the new `lym` into place (`tools/deploy/main.go`, `installBinary`) and then writes the release with `lymrelease.WriteRelease` (`tools/deploy/release.go:245`). It never calls `lymrelease.Install`, and `Decide` installs nothing where `trust.Own` is set.
- **Consequence:** A signing machine that is also a farm with a farm user has no kept copy, at any upgrade. The text names only the first upgrade as the case without one.

**3. LOW: D10, "Mail the Slack relay carries keeps today's stamp, which its `lym approve` gives."**
- **Summary:** The approval does not set the stamp.
- **Evidence:** `DeliverMachine` sets `Trusted` from the sender's orch role alone (`internal/creelengine/machineinbound.go:141`). `lym approve` decides whether the relay delivers the mail at all (`internal/slackengine/bridgein.go:319`, "waits because the machine is not approved").
- **Consequence:** A planner could look for the stamp in the approval, when D10 needs a change in `DeliverMachine` that tells the two carriers apart.

**Claims checked that hold:**
- D4: the `DiscoveryKey` cap, and that the oldest unlinked key goes first.
- D6: a failed start probe falls back before the pairings are removed.
- D7: today's `KeyLines` refuses the whole policy over one keyless entry and renders no source limit.
- D10: the relay leaves young mail to an open link (`internal/slackengine/bridgeout.go:128`), and creel keeps the first copy.
- D12: the `--layer machine` wording of the `gate.farm.slots` warning.
- D13: a unit start hides the refusal of the server inside it.
- D15: the peer setup script installs the operator's `lym` for the farm user, and the own-user unit runs the operator's `lym`.
- D15: `lym machine start` starts a peer service once the one outside its unit has ended.

**Tool calls:**
- Callers of `restorePrevious`, `internal/machinecli/farmserver.go` and `internal/creelengine/machinemail.go`: my context held neither the fallback's callers nor the start and mail-carrier code.
- The peer setup script body, the start-probe branch of `serve.go` and the uses of `Trusted`: my context held only grep hits for the script and nothing of the other two.
- A grep of the Slack relay for how it treats linked machines: my context did not show which carrier delivers first.

I created no throwaway repository.
