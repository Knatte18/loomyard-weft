# Delegate pane scopes; refuse a git_check pane whose scope fails

tenter's `git_check` design runs the program of such a start in a cgroup v2 child below tenter's own cgroup.
It freezes and kills that child through `cgroup.freeze` and `cgroup.kill`.
A tented session's own cgroup is the transient scope a strand pane runs in:
`lym-pane-<pid>.scope`, or `lym-area-<hub>-pane-<pid>.scope` in a closed area.
systemd requires `Delegate=` on a unit before a process makes child cgroups in it, and these scopes set none.
When the scope does not start, the pane used to launch uncapped in the tmux server's cgroup,
which can be a login session scope the user cannot write.

## What changes

- **Pane scopes are delegated.**
  `proc.CapProcessMemory` starts its scope with `Delegate=yes`.
  `proc.CapScope` takes a `delegate` flag, and the area supervisor sets it for pane scopes alone.
  Run, attach and supervisor scopes stay as they were.
- **tenting reads the `git_check` section.**
  `tenting.ForAgent` sets the new `Confinement.GitCheck` when the hub's grants file holds a non-null `git_check` section.
  The read shares the parse that already reads `placeholders`, so the grants file keeps one parser in `internal/tenting`;
  `PATTERN-sole-parsers`' background names it.
- **shuttle marks such a launch.**
  `launchWithTenter` sets the new `Launch.ScopeRequired` from `Confinement.GitCheck`.
  Start, Open and the account relaunch pass it to reed through `AddSpec.ScopeRequired` and `RelaunchSpec.ScopeRequired`.
- **reed refuses rather than launch uncapped.**
  The strand record stores `ScopeRequired`.
  When the pane's scope does not start for such a strand, `launchStrandLocked` kills the fresh pane before anything is typed into it,
  clears the strand's pane binding, and returns an error that names the cause and the way forward.
  Any other pane still launches uncapped with the old Warn or Info line.
  The no-cap log line now carries every cause in its `cause` field, the pid-read failures included.

## Design decisions

- Nested tenter starts carry no `git_check` section and are untouched: they freeze and die with the outer start's cgroup.
- The mark sits on the strand record, so a resume of the strand refuses the same way.
  A revival rewraps the stored line from the current policy but keeps the mark from the strand's latest launch.
  A policy that gains `git_check` after a launch therefore marks the strand at its next launch or relaunch, not at a revival.
- No `git_check` section is added to the policy shipped in `internal/tenting/agentpolicy/` here.
  Until a hub's policy holds one, no launch is marked and behaviour is unchanged apart from the delegation.

## Tests

- `TestCapProcessMemory_KillsARunawayChildInTheScopeAndTheProcessLivesOn` now also asserts that the user manager reports `Delegate` as `b true` for the scope.
- `TestForAgent` gains rows for a `git_check` section and for a null one.
- `TestRunner_StartsSessionsInTenter` gains a row whose Bolt policy holds `git_check`, asserting that the strand is added with `ScopeRequired`.
- `TestLaunchStrandLocked_AScopeRequiredPaneThatCannotBeCappedIsRefused` asserts the refusal, the killed pane, nothing typed and the cleared binding.
  It covers both an unreadable shell pid and a failed cap.

## Merge danger

**Door:** two-way
**Blast radius:** reed
