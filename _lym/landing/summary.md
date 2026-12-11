# Delegate pane scopes and refuse git_check tents without one

tenter's planned `git_check` design runs a session whose policy holds a `git_check` section in a child cgroup of its own cgroup.
tenter would freeze and kill that child through `cgroup.freeze` and `cgroup.kill`.
This change prepares lym's side; it adds nothing to tenter itself.
The parent cgroup is the transient scope reed starts for the pane (`lym-pane-<pid>.scope`, or `lym-area-<hub>-pane-<pid>.scope` in a closed area).
Before this change the scope was not delegated, and systemd forbids a process from making child cgroups in a scope without `Delegate=`.
A pane whose scope failed to start also launched uncapped, in the tmux server's cgroup, which may be a login session scope the user cannot write.

## What changes

- The pane scopes lym starts now set `Delegate=yes`.
  `proc.CapScope` takes a `delegate` flag, and the closed-area supervisor passes it for `KindPane` only.
  `proc.CapProcessMemory`, the pane path outside an area, always delegates.
  Run scopes and `proc.StartScope` stay undelegated.
- `tenting.Confinement` gains `GitCheck`, set when the policy's grants file holds a non-null `git_check` section.
  `DeclaredPlaceholders` becomes the unexported `readGrantsSections`, which answers the declared placeholders and the `git_check` flag from one read of the file.
  `tenting.ForAgent` is now the parser's one entry, and `pattern/PATTERN-sole-parsers.md` says so.
- shuttle marks a launch `ScopeRequired` when it runs inside tenter under a `GitCheck` policy.
  The revival rewrite (`RevivalWrap`) also answers the mark, computed from the policy read at that moment.
- reed stores `ScopeRequired` on the strand (`scopeRequired`, omitted when false).
  A strand that carries it is refused when its pane scope does not start: the fresh pane is killed, nothing is typed into it, and the strand keeps no pane binding.
  The error wraps the new `reedengine.ErrPaneScopeRequired`, names the cause, and names the way forward.
  Every other strand launches uncapped as before, with the same Warn, or Info on a host with no user bus.
- A resume or relaunch through an installed revival rewrite replaces the stored mark with the one the rewrite answers.
  A policy that gained or lost `git_check` since the strand was added therefore takes effect on the next revival.
  With no rewrite installed the stored mark stays.
  An account relaunch takes the mark from `reedengine.RelaunchSpec`, not from the rewrite.
- `Engine.Resume` refuses a strand whose required scope does not start, logs it at Warn, and still launches the remaining strands.
  It returns the refusals joined as its error beside the result of the strands it launched.
  `lym reed resume` prints that error with the resumed and dropped counts, and still ensures the watchdog is running.
- Nested tenter starts carry no `git_check` and are unchanged: they are frozen and killed with the outer start's cgroup.

## Design decisions

- The refusal sits in reed's launch, not in shuttle, because only reed knows whether the scope start succeeded.
  reed reads the mark and never what it means.
- The rewrite `SetRevival` takes gains a `bool` result, and `RevivalWrap`'s return type follows it.
  A caller that passes `RevivalWrap`'s result to `SetRevival` needs no edit; only a caller with its own rewrite does.
- Exported signatures change: `proc.CapScope` gains `delegate`, and `tenting.DeclaredPlaceholders` is removed for `readGrantsSections`.
  `shuttleengine.Launch`, `reedengine.AddSpec` and `reedengine.RelaunchSpec` gain `ScopeRequired`.
- A refused resume holds back that strand alone, since a failed scope start usually fails for the whole host, and strands without the mark can still run.

## To check by hand

- Not run here: a real tenter start under a `git_check` policy inside a delegated pane scope.
  Check that the child cgroup is made, and that `cgroup.freeze` and `cgroup.kill` work on it, on a host with systemd user sessions.
- Not run here: the refusal on a host whose user manager is down.
  Check that `lym reed resume` and a fresh tented launch print the way forward.
- `reedengine.Engine.Resume`: a refused strand no longer aborts the resume loop.
  Check that the strands after it launch, that their panes are tracked, and that the refused strand stays in the state file, marked and unbound.
- `reedengine.launchRevivedLocked`: the stored scope mark is replaced before the launch.
  Check that a revival whose rewrite fails leaves the mark as stored, and that a resume of a refused strand keeps the mark the rewrite answered.
- `proc` tests: the `Delegate` property check in `TestCapProcessMemory_KillsARunawayChildInTheScopeAndTheProcessLivesOn` reads it over `busctl`, so it needs a user bus.

## Merge danger

**Door:** two-way
**Blast radius:** panes

The radius is the pane scope of every strand, which now sets `Delegate=yes`, including each pane scope the closed-area supervisor makes.
It also reaches reed's persisted strand state, which gains `scopeRequired`, and the exported signatures named above.
