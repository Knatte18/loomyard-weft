## Goal

```markdown
The operator plays on the farm machine while gates run.
Gaming mode knows one limit, and it applies only while a listed program runs.
The operator wants to choose in the farm window how hard the farm is held back, and to see there how the CPUs are shared at that moment
(operator, 2026-12-26).

## What it must do

### Levels

- A machine holds an ordered list of levels. Each names the CPUs the farm may use, and optionally the most run slots.
  "Every CPU" is always there as level 1 and needs no setting.
- The levels are set per machine with `lym peer gaming`, which refuses a strand as today. Nothing in lym is fitted to one machine or CPU model.
- The operator's own levels, as an example for the docs and the tests, on a machine with 32 threads and two CCDs:
  all 32; `8-31` (24 threads); `16-31` (16 threads); `24-31` (8 threads).
- A program or folder on the list may name the level it wants. One that names none gets the machine's gaming level, which the operator chooses.
- Settings made before this change keep their meaning: the `cpus` and `slots` stored today go on working with no step by the operator.

### Choosing in the farm window

- A digit key in the farm window picks that level at once, and `0` goes back to automatic, where the program list decides.
- A level picked by hand holds, whatever programs start or stop, until another key is pressed or the farm is turned off.
  The farm starts in automatic.
- A pick takes effect within a few seconds, also for runs already going: both the CPU sets of `vmmemWSL` on Windows
  and `AllowedCPUs` on the farm user's slice in Linux follow it. A lower slot count holds back new runs only, as gaming mode does today.
- Also when the program list is empty, the window's keys work.
- Only the person at the farm window can pick. No agent, run or peer gets a way to change the level.

### What the window shows

- The share as it is right now, read back from the machine and never only the level that was asked for:
  which CPUs and how many threads the farm may use on Windows, how many in Linux, and which CPUs are left to everything else.
- When what is read back differs from the chosen level, or cannot be read, the window says so plainly.
- Why it is so: picked by hand, or automatic with the name of the program that has gaming mode on, or automatic with none running.
- How many of its threads the farm uses at the moment, and the run slots in use out of those offered.
- The keys with their levels, the current one marked.
- The view follows a change within a few seconds.

## Where it stands today

- `lymnet/peerengine/gaming.go` holds the settings and the report, and `lymnet/peerengine/windowshost.go` the Windows script:
  `Update-Preference` sets the CPU sets, and `Update-LinuxCpus` the hold in Linux.
  With an empty program list the script looks only once a minute, which is too slow for a key.
- `cmd/lym/farmwatch.go` draws the window through `internal/statuspane`, and `farmserve.WatchLines` writes the lines. It reads no keys.
- `docs/gate-farm.md`, "Gaming mode on a WSL farm", and `pattern/PATTERN-peer-join.md` describe gaming mode.

## Known from the machine

- Setting default CPU sets on `vmmemWSL` and `AllowedCPUs` on the slice by hand worked for 24 threads:
  Windows read back 24 sets, and Linux `EffectiveCPUs=0-23`.
- `GetProcessDefaultCpuSets` reads the sets back. The process's affinity mask does not show them.
- The CPU numbers in Linux are not those of Windows, so Linux holds a count and Windows the choice of CPUs.

## Left out

- The run has no Windows machine. It states in its change description which steps on Windows are to be checked by hand.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-26): The farm has one remembered thread count, chosen in the farm window

Decision: This replaces the task body's ordered list of levels, the levels per program and the rule that the farm starts in automatic. The farm has one thread count: how many of the machine's threads it may use. The operator changes it by hand in the farm window at any time, to any count the machine allows, every thread included; the window offers at least all threads, three quarters, half and a quarter as single keys, and takes another count typed in. On a machine with 32 threads those keys are 32, 24, 16 and 8. The choice takes effect within a few seconds, also for runs already going, on both the Windows CPU sets and the Linux hold. It is stored on the machine and is in force again each time the farm starts, after WSL or Windows restarts too, until it is changed. A machine where none was ever chosen gives the farm every thread, as today. The same count can be set with `lym peer gaming` or a verb beside it, which refuses a strand.

Rationale: The operator decided it on 2026-12-26: a steady 24 of 32 threads suits everyday use on their farm machine, they must be able to go down to one CCD and up to the whole CPU from the farm's console, and the farm must remember between its runs what was last configured.

### Added after Discussion (operator, 2026-12-26): lym picks which threads a count means, by whole CCD and whole core

Decision: The operator names a count, and lym picks the CPUs from what Windows reports of the machine: groups that share a last-level cache, and cores with their sibling threads. It fills one cache group before it takes from the next, starting with the group that holds the highest CPU numbers, and takes whole cores from the highest number down. On a 32-thread machine with two CCDs, 16 so means exactly CPUs 16-31, 24 means 8-31, 8 means 24-31 and 32 every CPU. A machine whose order should differ can have it set. No CPU model or machine name stands in the code.

Rationale: The operator must be able to hold the farm to CCD1 alone and thinks in thread counts, and whole cores left free help the programs they use more than single sibling threads.

### Added after Discussion (operator, 2026-12-26): Gaming mode stays automatic and only ever lowers the count

Decision: Gaming mode keeps its program list and its one limit, and an empty list means it does nothing. While a listed program runs, the farm goes down to gaming mode's limit by itself, and back to the remembered count when the program ends. It never raises the farm above the remembered count. A count picked in the window while a listed program runs is in force at once and wins until that program ends, and it is remembered as any other pick. The window shows the share right now, read back from Windows and Linux, the remembered count, and whether gaming mode has lowered it and for which program. The other demands on the window in the task body stand.

Rationale: The operator wants throttling to be automatic for the games that need it, and a choice by hand beside it.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - pick-during-program-lifts-slot-limit (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-c42725 -->
- Ruled by arbiter on 2026-12-26, on finding F3, at round 1 at Code-Bouncer of run farm-window-levels: Keep gaming mode's slot limit while the listed program runs, also after a thread count was picked: the pick overrides gaming mode's CPUs only. Take the finding's second choice: \`policyOf\` in \`lymnet/peerengine/policy.go\` sets \`policy.Gaming.Slots\` whatever \`Overridden\` says, the \`--threads 0\` row with \`game.exe\` running in \`internal/peercli/cli_test.go\` wants a pool of 1, and every text that says a pick lifts the slot limit or that gaming mode then changes nothing is corrected, in \`docs/gate-farm.md\`, \`lymnet/farmserve/doc.go\`, the comment of \`GamingState.Overridden\`, \`gamingLine\` and its doc, and the description of \`overridden\` in \`internal/peercli/doc.go\` and the verb's help in \`internal/peercli/cli.go\`.
<!-- /lym:ruling arbiter-r1-c42725 -->
