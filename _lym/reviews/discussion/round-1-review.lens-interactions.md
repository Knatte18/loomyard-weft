```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked the pairs of decisions that act on the same state, and checked the acceptance criteria and constraints against the decisions they touch.

**Pairs checked**
- D2 × D4 × D6 (pair, listener start, opt-in keys): broken. The order in which pair, listener and `gate.farm.enabled` take effect is not decided.
- D2 × D5 (bootstrap token, token proof): broken. The bootstrap sends the token in the clear before D5's proof, and the binary it fetches has no integrity check.
- D2 × D3 × D10 × D13 (second shortcut start, several pairings, start-time sweep, shared cache): broken.
- D3 × D5 × D11 × D13 (several pairings, install directory, shared cache): broken. One pairing's run can read another's token and builds.
- D3 × D12 (frame cap and per-run buffer, run cancel): held.
- D4 × D7 (drain on binary replace, self-update): held. A drain refuses new leases, so gate calls run locally until the new listener is up.
- D4 bound × D15/D17 (hibernate cut "costs one local rerun (D15)"): broken citation. The rerun rule is D17.
- D6 × D14 (farm slot count, a tier's slot request): open. A tier asking more slots than the farm has is not decided.
- D7 × D9 × D12 (build id against protocol version as the down rule; runner matches the caller's build): broken.
- D7 × D14 × D15 (update waits for no active run; grants and queue meanwhile): broken.
- D7 two callers × 10-minute limit: broken against D7's own rationale.
- D1 × D7 × D12 ("build id" shared by `lym` and `lymfarm`, and dirty-tree builds): open. The record does not say what a build id is.
- D8 × D11 (Go distribution and pairings in one install directory, run user's PATH): broken. Folded into the multi-pairing finding.
- D10 × D12 (run directory deleted on connection loss; runner killed and slot freed after exit): open ordering. Low.
- D10 × D12 × D17 (low-space flag, busy floor, no-verdict rerun): held.
- D11 × D12 (sent env, runner overrides, path rewrite, test-cache-off, run marker): held.
- D12 × D17 × `retryTier` (stray listing taken before the farm attempt, reused by the local rerun): broken.
- D13 bound × D14 × D15 (trim hold "callers then run locally (D14)"): broken. D14 has no such rule and D15's estimate cannot see the hold.
- D14 × D15 (Wait records as "waiters ahead" with priority; farm Wait carries host): broken against the existing `Wait` shape.
- D14 move × late grant release: held.
- D15 × D17 × D18 (no-verdict excluded from the median; WallSec includes transfer): held.
- D16 × D12 (inherited-slot call local; the runner's own one-slot pool): held.
- Constraints for `-trimpath`, green record and `-p`/`GOMAXPROCS` against D10, D11 and D12: held.
- Acceptance criteria for D1, D7, D8 and D11 against D11's root server and run user: broken. The criteria are not runnable as stated.
- Criterion D2 "a second start reuses the installed server" against D10's sweep: broken. Folded into the multi-server finding.

**Findings**

1. BLOCKING · design · `decision-record.md` D2/D10 (with D3, D13)
   - A second run of the shortcut, or a second pairing's shortcut, starts a second server process. D2 says "On each start the snippet execs the farm server…" and nothing checks for a server already running.
   - That second server's start-time sweep deletes the live run directories of the first: D10 says "for leftovers of a killed server, at server start".
   - Two servers would also each claim D6's slot count and D13's one cache bound over one RAM root.
   - The record does not decide how a second pairing reaches a running server, or that the server holds a single-instance lock.
   - Evidence: decision-record.md lines 52, 63, 149, 187–189.

2. BLOCKING · design · `decision-record.md` D3/D11/D13
   - With several pairings (D3 "each candidate of each pairing", D7 "the same pairings"), every pairing's runs run as one run user and share one `GOCACHE` (D13 "shared by every run of the farm").
   - The install directory holds every pairing's token, and the run user must read it to reach the provisioned Go on its PATH (D11, D8).
   - A tier run from one hub can therefore read another hub's token and cached builds. With that token it can pose as the farm to that hub and receive its tree (D5 bound).
   - No decision bounds what a run can read across pairings.
   - Evidence: lines 63, 123, 156–162, 187, 94.

3. MEDIUM · design · `decision-record.md` D7 (with D12, D14, D15)
   - D7: "The server waits until it has no active run." The record does not say whether the server keeps granting queued requests while it waits.
   - If it grants, another caller's steady load starves the update, and the mismatched caller's grants run a runner of another build, which breaks D12's "it matches the caller's build".
   - If it holds, D15's estimate from the farm's queue report cannot see the hold.
   - Evidence: lines 112, 176, 217.

4. MEDIUM · consistency · `decision-record.md` D7/D9
   - D7 triggers an update on a build-id mismatch. D9 marks the farm down only when "the protocol version differs after an update attempt".
   - A caller whose build differs and whose protocol matches is therefore up under D9, while D12 needs the runner to match the caller's build.
   - With two callers of different builds, the 10-minute limit only paces the swaps; it does not stop them, contrary to D7's rationale ("stops two callers … swapping back and forth").
   - Evidence: lines 111, 114, 118, 137, 176.

5. MEDIUM · design · `decision-record.md` D12/D17
   - The local stray-file listing is taken before `retryTier`, and the same listing is reused by every attempt: `run.go:687–689`, and `tierrun.go:89–91` ("passes the same listing to every attempt").
   - D17's local rerun after a farm attempt is checked against a listing taken before the farm attempt.
   - Files that local work created while the farm attempt ran are then blamed on the rerun. That is the hazard D12's rationale names ("would blame the run for files local work made").
   - The record does not say where the listing is taken on this path.

6. MEDIUM · design · `decision-record.md` D15 (with D14)
   - D15 counts "the live Wait records of equal or higher priority" and gives each holder its tier's median. D14 adds a host to Wait records.
   - `gateslot.Wait` holds only `Site`, `PID` and `Started`: no priority, tier or host.
   - `WaitDir` is per worktree (`anchorRoot/.lym/gate`), so the hub's other waiters are in other worktrees' directories.
   - The chooser's inputs do not exist, and the record does not decide how they come to exist.
   - Evidence: `internal/gateslot/wait.go:22–34`.

7. MEDIUM · consistency · `decision-record.md` D2/D4/D6
   - D2: pair "starts the listener". D6: pair writes `gate.farm.listen` but not the hub-only `gate.farm.enabled`.
   - D4: the listener drains and exits when `gate.farm.enabled` turns it off.
   - On a hub not yet opted in, the listener pair starts exits at once, and the snippet's bootstrap fetch then finds no listener.
   - Whether pair requires opt-in first, or the listener serves the bootstrap while the hub is not opted in, is not decided.
   - Evidence: lines 50, 77–78, 100–102.

8. MEDIUM · design · `decision-record.md` D2/D5
   - D5 proves the token by HMAC challenge, so the token never crosses the wire. D2's bootstrap request "names the hub's token" over a plain `/dev/tcp` connection to the first candidate that answers, so the token does cross the wire.
   - That undoes D5's protection against a LAN observer or a host answering a candidate name.
   - The binary fetched that way, run as root, has no integrity check, and D5's frame integrity does not cover it.
   - Evidence: lines 52, 56, 89–90.

9. MEDIUM · consistency · `decision-record.md` Acceptance criteria D1/D7/D8/D11
   - The criteria call for `tier1` tests of a "real farm server" that runs as root, creates an unprivileged run user, installs through apt (seamed) and grants an ambient capability (D11, D8).
   - `tier1` runs on Neve as a non-root user.
   - No decision gives the server a mode a non-root test can drive, so as written these criteria cannot run at the tier they name.
   - Evidence: lines 156–157, 305, 312–313, 317.

10. LOW · consistency · `decision-record.md` D13 bound and D4 bound
    - D13's bound says "callers then run locally (D14)", but D14 holds no such rule, and D15 moves a call only on a 10 % better estimate, which cannot see a trim hold.
    - D4's bound cites D15 for the local rerun, which is D17's rule.
    - Evidence: lines 83, 193, 218.

11. LOW · design · `decision-record.md` D6/D14
    - A tier's slot count is checked against the local `slots` (3 in the hub's `gate.yaml`). D14 asks the farm "for the tier's slot count".
    - The record does not decide what happens to a tier whose count exceeds the farm's hello count, such as a wait that never ends or a clamp.
    - Evidence: D6 line 103, D14 line 201.

12. LOW · design · `decision-record.md` D10/D12
    - D10 deletes the run directory "when the connection is lost". D12 kills the process group and frees the slot "only once the runner has exited".
    - The record does not order the deletion after the exit, and processes that left the group (such as tmux servers in `tier2`) can recreate files or hold them.
    - Evidence: lines 149, 181.

Tool calls:
1. Read `internal/gateslot/wait.go` lines 15–70, the `ReadWaits` callers and the `slots` line of the hub's `gate.yaml`. My context held only the signatures of `Wait` and `WaitDir`, not their fields or directory scope, and not the hub's tier slot count.
