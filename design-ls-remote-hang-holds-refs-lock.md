# Keep the host wait from stalling every run under the remote-refs lock

`ls-remote-hang-holds-refs-lock` · Task · bug, fabric, batten, git · draft

Depends on: [`review-branch-ow-followup-9b92b1`](design-review-branch-ow-followup-9b92b1.md), [`restart-cut-run-not-resumed`](design-restart-cut-run-not-resumed.md), [`cleanup-remote-weft-only`](design-cleanup-remote-weft-only.md)

After a network drop on 2026-12-16 every run step, every pusher, sync, the dobby's Bolt pull and `lym beam start` stood for up to an hour.

Cause: `hostwait.Gate.Wait` (internal/hostwait/hostwait.go) sleeps out the machine-wide wait on github.com, which each network failure doubles up to `LongestWait`, 30 minutes. `fabricengine.lsRemoteOnce` reaches it through `gitrepo.Repo.ListRemote` → `gitexec.awaitHost` with a nil limit, while its caller (`battencli.reconcileRun` → `ReconcileOrigin`) holds the common `.git/lym-remote-refs.lock`; every other caller of `HoldRemoteRefs` queues behind that flock with no limit. Once the network was back no call reached the host while all slept, so nothing cleared the wait, and the machine waited out a full 30 minutes of a network that worked.

Idea:
- Probe the host with one short call before sleeping a standing wait, and clear the wait when the probe succeeds.
- Never sleep a host wait while holding the remote-refs lock: wait first, then take the lock.
- Give every wait a limit, so a call returns an error the caller can report instead of hanging.