---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed divisor, the time the key was active, double-counts when launches of one key run side by side, since D8's burn adds the rate once per active launch: two launches over a 16-point hour would rate 16 each, a burn of 32. The rate divides by the summed active time of the key's launches instead, giving 8 per launch."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
---

# Round 1 fixer-report — claude-accounts-design

F15 is `decision`-class and left to the parent; no ruling reached this round.

## Changes

All changes are in `_lym/discussion/decision-record.md` unless the support log is named.

- F1: D9 gives the row a pin marker that only `lym claude account set <letter>` in a task worktree writes.
  A launch and the usage-limit relaunch write only the pick record, and a row without the marker, an older build's included, is read for display only.
  The usage-limit relaunch decides `auto` from the resolved setting.
  D11's lookup cites the marker, and D9's tier0 criterion adds the older-build row case.
- F2: D7 records when Claude Code runs the status line, with its source: code.claude.com/docs/en/statusline, read 2026-12-02, Claude Code 2.1.334 installed.
  The page says event triggers can go quiet while the main session waits on background subagents.
  So every launch sets `refreshInterval` to the sample spacing, and activity comes from a signal that forks also move.
  That signal is the run's activity stamp, which every tool call (a fork's included) touches, passed as `--activity`.
  A launch with no stamp falls back to the newest write time of its transcripts, found from the payload's `transcript_path`.
  D8's share rule counts launches active by that signal, and the Auto-mode assumption "An idle session burns nothing" is dropped.
- F3: in D8 the forecast check always applies. A key gives a rate only once its launches' active time reaches a 15-minute minimum, a named constant, and the cap of 2 applies when no key reaches it.
  The tier0 criterion adds the rise-of-0 case and the 95% case. The minimum's default is listed as an Auto-mode assumption.
- F4: D10's reservation records the kind and model of the run's first row, and the first launch takes the reservation id as its `--launch` id. D7's command form is unchanged.
- F5: D10 reads, decides and writes the reservation in one hold of the ledger lock. The tier1 criterion adds the interleaved admissions case.
- F6: the run's first launch renews the reservation when it starts. The lapse runs 10 minutes from the write or the last renewal, and D9 takes the reserved account only while the reservation is open.
- F7: fixed differently, as the frontmatter says. The rate divides the key's summed share by its launches' summed active time.
- F8: D6 takes the newest per-hub reading once from every hub the hub record names, and reads every such hub's block.
  D9 sorts an account with no seven_day reading after those with one, and both cases are in the D6 and D9 criteria.
- F9: a resume of a run recorded on `default`, or on an unregistered number, relaunches with a resume on a freshly resolved account. It is in D9 and in its criterion.
- F10: in D7, a call without `--launch` merges the reading and appends no sample. D8 attributes a rise only between samples that both hold an active launch.
  Open risks states the bound on pre-change sessions and what rebuilds their status line.
- F11: D13's bound states both effects, and the tier1 criterion covers the inheriting beam.
- F12: D13 hands the relaunch to a detached child, started as `orchcli` starts its detached watcher (`internal/orchcli/spawn.go:37`), and the verb returns once the child has started. The tier1 criterion covers this.
- F13: D1 and the Constraint extend the walk's value-rename step to board entries' `account` field, committed with the `run_settings` rename.
- F14: the seven_day clause of the D8 criterion is replaced with the worked 60%/70%/290% case.
- F16: D9 names every resume that moves.
- F17: D1 reads legacy 1 to 26 as letters, resolved through the machine's map. A legacy number above 26 is refused, naming the letter list, and the walk leaves it as it is. The D1 criterion covers `27`.
- F18: D2's seed skips a directory resolving to `~/.claude`, and so does its criterion.
- F19: D2 places the registry in its own directory, a sibling of the hubs directory.
- F20: in D8, a rate_span over the pruning age is refused at config load.
- F21: the seam Constraint names `lym machine start`, `orchcli` and the overview.
- F22: in D7, `<account>` is the number, and a call from outside a hub writes to the machine-wide store and stamps its launch with no hub.
- F23: D1 states the `.claude.json` reason and pins it to `accountenv.go` on `accountEnv.unset`.
- F24: support log entries Q4, Q6 and Q12 are updated and marked as revised. Q2 and Q16 are updated for F19 and F9/F16.
- F25: three Review bullets are added. The plan writer's note on PATTERN-config-layers now points at those bullets instead of restating them.
- F26: the D8 note moves from Rejected alternatives to the Turn 1 facts in the support log.

No test is red-checked: the target is a decision record, and this round runs no gate.

## Self-check

- fix-consistency, MEDIUM, D13's bound wrongly says inheriting orchs move under `auto`: fixed. The bound now says D12 relaunches only an orch that fails its check under the new setting, and the tier1 criterion adds the `set auto` case. Merged with fix-proposal 3.
- fix-consistency, LOW, Q8 and Q10 were stale: fixed in the support log.
- fix-consistency, LOW, the Notes and a Review bullet both stated the PATTERN-config-layers background change: fixed, the note now points at the bullet.
- fix-claims, MEDIUM, a launch with no activity stamp (an orch, D4's sessions) went uncounted while its forks ran: fixed.
  Every launch now sets `refreshInterval`, and a launch with no stamp counts activity from its transcripts' newest write time, found through `transcript_path`.
  That `transcript_path` is in the status line payload comes from the documentation page; the fetched part did not quote it.
  The support log's rejected alternative about payload fields is updated to match.
- fix-claims, LOW, "says nothing of a long foreground tool call" rested on a partial read of the page: fixed, the claim now covers only the part read.
- fix-proposal, MEDIUM, the rate double-counted launches of one key running together: fixed by dividing by the launches' summed active time. A tier0 row checks two launches over 16 points.
- fix-proposal, MEDIUM, an account-level rate of 0 with enough active time still admitted without bound: fixed.
  A key's rate is never below one point divided by its active time, and a tier0 row checks 20 minutes with no rise rating 3 points an hour.
- fix-proposal, LOW, D13's bound under `auto`: merged into fix-consistency's MEDIUM above.
- fix-proposal, LOW, the Open risks line left out the overstated rates of launches active beside a pre-change session: fixed.
- fix-way-forward, MEDIUM, nothing cleared a pin: fixed. `set auto` in a task worktree clears the marker and returns the task to the chain, as stated in D9 and D13 and covered by the D9 criterion.
- fix-way-forward, LOW, the D13 criterion needed a live orch pane: fixed, it now checks that the detached child completes the relaunch after the calling process exits.

## Disputed

None.

## Deferred

None.

## Rulings

None.
