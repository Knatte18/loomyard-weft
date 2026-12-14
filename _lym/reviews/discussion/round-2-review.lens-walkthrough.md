```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: for each decision I ran one concrete case step by step through its mechanism and checked the end state against the decision's purpose.

**List — each decision, the case run, purpose met or not**

- **D1, purpose not met.** Case: Neve signs R1 and OSL46 installs it, with Neve's umask at 0002 and OSL46's at 022. The plugin listing's "mode" is never defined, so the two machines' trees need not match (W1).
- **D1, met.** Case: Neve's release directory is lost. The farm offers its running release to Neve, Neve installs the same bytes, every step is skipped and the release directory is written again. That restores the last serial.
- **D2, met.** Case: Neve builds `lym` statically. The rest is the handler's evidence question; I ran no build.
- **D3, met.** Case: Neve runs `key`, OSL46 runs `trust neve &lt;pub&gt;`, and the farm takes the first linked listener's pin. All three hold the same key.
- **D4, met.** Case: migration with a pre-change farm. Neve's listener holds R1 and sends R1's `lymfarm` over the old frames. The restarted farm then takes the pin, stores a release it already runs, and removes the non-release previous binary.
- **D4, met.** Case: the farm refused s2 and restored s1. The farm then offers s1 to Neve, which holds s2. Neve declines because the serial is lower, and its down reason names the refusal.
- **D4, purpose not met.** Case: R1's `lymfarm` passes the update probe but fails its swapped start, and no earlier release is kept (W3).
- **D4 repin, met** for the stated effects (pin, stored release, refused records). The plan writer still has to decide when the repin frame goes on a live connection.
- **D5, met** for hubs on this build. Case: the farm holds s1, the hub's `lymfarm` differs and it holds no release. The listener sends nothing, the start script fetches nothing, and the down reason names both builds.
- **D6, met.** Case: a crash after step 3. Next offer: the probe runs, steps 2 and 3 are skipped, then steps 4 and 5 run. The machine settles.
- **D6, met.** Case: two hubs on OSL46. The second listener finds every hash matching and writes nothing.
- **D6, purpose not met.** Case: a release that bumps the `ly` plugin's version (W2).
- **D7, met.** Case: a signed deploy while Neve's old listener has no active run. Its record has no binary identity, so it counts as differing, is ended and restarted on the new `lym`. It pushes R1, and the farm offers R1 once it runs R1's `lymfarm`.
- **D8:** nothing to run.

**Findings**

- **W1 — MEDIUM, design, `_lym/discussion/decision-record.md#D1`.**
  - Summary: the plugin tree hash holds each file's "mode" without saying which mode, so a matching machine does not settle.
    The permission bits on disk follow the umask of whoever mirrored the files.
    Neve's cache files are 0664, written under umask 0002, while git records 100644.
    A receiver with umask 022 mirrors them as 0644.
    If the listing holds permission bits, that receiver never matches the manifest, never holds a verified release and so never carries the release on.
    The farm then offers it the release at every connection, and step 2 runs `os.RemoveAll` on the plugin cache and copies it again each time.
  - Evidence: `tools/deploy/main.go:316` (`RemoveAll`) and `main.go:356` (`OpenFile` with `info.Mode().Perm()`).
    `stat`: `plugins/ly/skills/INDEX.md` and the cached copy are both 664; `git ls-files -s` shows 100644. lym sets no umask (no `Umask` call under `cmd/` or `internal/`).
  - Fix: in D1, define the mode in the listing as git's file mode (regular, executable or symlink). The receiver maps its on-disk file to that, so the umask never enters the hash.

- **W2 — MEDIUM, design, `_lym/discussion/decision-record.md#D6`.**
  - Summary: a release that bumps the `ly` plugin's version is never mirrored on a receiver, and nothing tells the operator.
    The receiver has only the old version's cache directory, so the plugin counts as "not installed" at the manifest's version and step 2 skips it.
    The machine still holds a verified release, so it is never offered again.
    It runs the new `lym` with the old plugin indefinitely.
    The listener has no pane, so the deploy's "Skipped (not installed)" hint never reaches anyone.
    This misses the board entry's "`lym`, `lymfarm` and the plugins alike".
  - Evidence: `tools/deploy/main.go:293-296` (a missing version directory is skipped with an install hint); D1 and D6 (a plugin not installed counts as matching).
  - Fix: in D6, either have the listener write a hub event and name `/plugin install` in its down reason or status when the manifest's plugin version is not installed but an older version of the same plugin is, or state this as a known hand step.

- **W3 — MEDIUM, design, `_lym/discussion/decision-record.md#D4`.**
  - Summary: D4 records a release as refused only when it fails the farm's update probe or a start rolls back from it.
    A release whose `lymfarm` passes that probe but fails its swapped start with no earlier release kept fits neither case.
    The previous binary was removed under D4's own rule, and `restorePrevious` returns before it records any refusal when no previous binary exists.
    Nothing then names that build refused, so the rule that the script "stops with the way forward" when the starting hub's build is the refused one never fires.
    Each linked hub on that build runs the failing installed server again at every background start.
  - Evidence: `internal/farmserve/update.go:484-489` (the missing-previous return comes before the `refuse` call); `internal/farmserve/serve.go:243-250`; `internal/gatecli/pair.go:756-760`.
  - Fix: in D4, state that a swapped start whose probes fail with no previous binary also records the release's build and serial as refused before it exits.

Tool calls:
1. Read `marketplace.json`, the `ly` cache file counts and `copyEntry` (`tools/deploy/main.go:335-372`), to check what the plugin mirror writes. The manifest did not cover `copyEntry`.
2. Grepped for umask handling in `cmd/` and `internal/`, the shell umask, cache modes and git's index modes, to see what "mode" can mean on each machine. Not in the context.
3. Ran `stat` on worktree and cache plugin files to confirm the 664 on-disk mode. Not in the context.

No throwaway repository was created.
