```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set (lens fix-code-consistency).

Findings whose set I left unchecked: none (F2 was not fixed, so it is out of scope).

1. **MEDIUM**: `docs/gate-farm.md`, "Settings the Windows script leaves alone" (F1 is only half applied).
   - The line "`memory` is the operator's own above that target: a larger value stays, and the RAM root grows with it." was not rewritten.
   - F1's `fix` asked for it: a set `memory` stays the operator's own, larger or smaller than the target, and the RAM root follows it and never goes below its least size.
   - The only edit to that section replaced the four lines under the heading. The old sentence still implies that a `memory` below the target is not the operator's own, against the new "never changes one that is present".

2. **LOW**: `docs/gate-farm.md`, "Moving machines an earlier build linked", step 2 (F9).
   - The new text says "On a WSL machine whose Windows script lags, the join restarts nothing."
   - The code skips the restart only while `!setup.FeedsStatus()`, that is, the script is missing or below `statusFeedRevision` (4).
   - A script at revision 4 can still lag, on port, farm setup or RAM root size (`LackingRootSteps`). That join names the Windows script and does restart the service, so neither of the step's two sentences covers it.

3. **LOW**: `internal/peercli/start.go`, `lackingRootSteps` (twin of F5, and it touches F4).
   - It does `distro, _ := d.wsl()`, so in an sshd login with no `WSL_DISTRO_NAME` it passes "" to `LackingRootSteps`, which reads that as a machine outside WSL.
   - `lym peer list` and the verbs' root-step note there omit the missing Windows script, the same defect F5 fixed for `lym farm watch` alone.
   - F4's new `status_feed` text then says to run `lym peer start`, which refuses in that session with `errUnnamedDistro`. That refusal does name the way forward.

4. **LOW**: `lymnet/peerservice/discovery.go:352` (twin of F4).
   - On `tailnet.ErrStaleFeed` the peer service still logs `FeedWayForward(...)`, which names the `lym tailnet feed` task, with no check for whether a Windows script registered it.
   - This is reachable when `lym peer start` starts the service on a joined machine before the script has run. It shows in the log only.
   - I did not check whether a feed file that is absent also yields `ErrStaleFeed`.

5. **LOW**: `docs/overview.md:308` (twin of F10).
   - It still describes `lym farm watch` as the view of "whether that machine's farm runs, which peers are connected and what it runs for them".
   - The three sibling comments now also name the missing setup step.

6. **LOW**: `internal/peercli/cli.go`, `join` help (the trim made for F8).
   - "and releases, mail and tier runs then pass both ways over sessions this machine opens" was deleted to fit the 2000-byte cap.
   - The cap's message says to move long text into the package doc. The `join --ssh` paragraph of `internal/peercli/doc.go` does not say this, so the statement was dropped, not moved.

No throwaway repository was created.

Tool calls (4):
- grep for memory-raise wording: my context held only parts of the docs and packages (F1's set).
- grep for ask-the-tailnet, takes-effect and release-key-pin wording: the other statements of F3, F7 and F8 were not in context.
- grep for the feed way forward and `farm watch`: the other sites of F4 and F10 were not in context.
- read of `FeedsStatus` and the revision constants, `discovery.go` and `farmserve/doc.go`: none of these bodies was in context.
