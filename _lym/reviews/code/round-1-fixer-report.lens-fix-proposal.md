```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed. I found these by reading the code; I ran nothing.

1. **BLOCKING** — `recoverInstall` (`lymnet/farmlisten/deploy.go`), F2's "call startAndCheck on the kept release's serial; if that fails, run swapBack". It can downgrade or falsely condemn a healthy farm.
   - **Newer release from another machine:** the farm runs release 35, deployed by another machine, and this machine keeps 30. `keepServed` keeps only releases this machine holds. A deploy of 40 is refused before the login stops the server, for example on a failed payload hash or a lock or SSH failure.
   - **What happens:** `startAndCheck(link, 30, false)` finds `link.running == 35` on a connection that is still up, so no new Hello arrives. It times out, and `swapBack` installs 30 over the healthy 35 and posts a failure.
   - **Persistent refusal:** with openssl missing or the wrong key, and the farm running anything but the kept serial, the swap back is refused too. The orch is told to run the setup script although the farm serves.
   - **SSH down for `Start`:** `startAndCheck` returns the start failure without looking at `seen`, even when the farm already reports the kept release. It then goes on to `swapBack`.
   - **Way out:** before swapping back, pass when the farm is still connected and reporting a release at least as new as the kept one. Also pass when `seen` is already closed.

2. **MEDIUM** — `checkDeploy` with `installed == false`, F3's "on failure swap back without writing failed.json". The farm can end up marked down with no deploy to follow.
   - **Case:** the listener dies before the install of N reaches the farm. `resumeDeploy` checks for N while the farm runs the kept K, fails, and swaps back to K.
   - **What happens:** the Hello from the swapped-back server arrives while `link.busy` is set. N is not recorded as failed, so `report` calls `deployRelease`. It starts nothing, marks the farm down with "takes this machine's release N by a deploy … wait for it to connect again", and withholds the Provision.
   - **Result:** `resumeDeploy` then ends, and nothing closes the connection or starts the deploy, so the farm stays down until it happens to reconnect. This is F11's defect on a new path. `installFailure` covers only `recoverInstall`, and even there the cause stays until a reconnect.
   - **Way out:** call `closeFarm` after `endDeploy` when an unconfirmed check was swapped back. `busy` must be cleared first, or the next Hello hits the same branch.

3. **LOW** — `startAndCheck`, F7's "start the bound's timer ahead of the first Start". The one bound now covers both the start retries and the wait for the Hello.
   - A `Start` that succeeds late in the 2 minutes leaves only seconds for the server to connect.
   - The release is then written to `failed.json` for good, which is the outcome F7 set out to prevent.

I found nothing wrong in the other proposals carried out as proposed.

Tool calls: none. No throwaway repositories were created.
