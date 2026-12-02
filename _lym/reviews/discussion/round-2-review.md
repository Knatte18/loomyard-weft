---
verdict: BLOCKING
findings:
  - id: F27
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:41
    summary: After the upgrade the hub's letter list holds only the default A plus the letters D1's walk writes, so a hub on auto with no legacy number, such as Neve's prime, loses every account but 1 from D9's candidates and D12's usable set; the letters the walk does add are promised in the same commit as beam.yaml renames that commit in other checkouts, and the entry rename rides a step that passes over entries without run_settings
    fix: "In D3 (line 68), replace 'defaults to `[A]`' with: is unset by default; while the hub sets no list, `auto`'s candidates (D9) and D12's usable set are every number the machine registry (D2) holds, each named by its positional letter, and no letter is refused as unlisted; once the hub sets the list, D3's rules apply as written. In D9 (line 166) and D12 (line 220), name that unset-list case beside 'the hub's letters'. In D1 (lines 39-41), replace 'a letter it writes that the hub's letter list lacks is added to that list in the same commit' with: when the hub sets claude.account_letters, every letter the walk's renames will write that the list lacks is added to it and committed in the walk's hub-wide step, before any entry's `account` field or worktree's beam.yaml is renamed; a rename whose letter the committed list still lacks, as when the hub-wide step is skipped, waits for a later walk, and the legacy value keeps loading as D1 reads it. In the same D1 sentence, state that the extended step visits every board entry that holds an `account` value, with or without `run_settings`, since `boardengine.RewriteRunSettings` (internal/boardengine/runsettings.go:42) passes over an entry whose `run_settings` is empty. Add to the tier0 D1/D3 criterion (line 306): with no list set and numbers 1 and 2 registered, `auto` takes its candidates from A and B. Add to the tier1 walk criterion (line 307): the list's commit lands before a worktree's beam.yaml rename to a new letter, the rename is held on a walk whose hub-wide step is skipped, and an entry holding only an `account` field is renamed."
  - id: F28
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:302
    summary: Open risks still holds the config-version-skew bullet that both added entries settle, and the arbiter's entry orders it deleted in full, so the record hands Plan an open choice the parent has already made
    fix: "Delete the `## Open risks` bullet that begins 'D1's walk writes letters that an older build on another machine refuses until it updates' in full, with no replacement line, as the added entries 'Lettered accounts wait for config-version-skew' and 'F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes' state. Leave both added entries untouched."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
    answer: The rebuttal holds; D8 divides the key's summed share by the summed active time of its launches, which rates two side-by-side launches over a 16-point hour at 8 each, as the D8 criterion now pins.
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
    answer: "Settled by the added entry 'Lettered accounts wait for config-version-skew' and by 'F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes'. The stale Open risks bullet they order deleted is still in the record and is raised as F28."
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
  - id: F26
    status: resolved
---

Every round-1 finding the fixer marked fixed is fixed in the record, and F7's different fix holds.
F15 is settled by the two added entries, but the bullet they order deleted is still there.
Two new defects sit on hunks this round changed.

### [BLOCKING] The hub's letter list after the upgrade narrows `auto` to one account, and the walk's list update cannot be atomic

**Location:** `_lym/discussion/decision-record.md:41` (D1), with D3 at line 68, D9 at line 166 and D12 at line 220.

**Issue:** D3 defaults claude.account_letters to `[A]`, D2 retires claude.registered_accounts, and D1's walk adds a letter to the list only when it renames a legacy number.
D9's `auto` candidates and D12's usable set are "the hub's letters".
So a hub whose values are `default` or `auto` keeps the list `[A]` after the upgrade, and every `auto` session and orch on Neve, where today's pick spreads over accounts 1 and 2 (`registeredAccounts` in `internal/shuttleengine/claudeengine/accountconfig.go:78` takes every registered number), moves to account 1 with no warning.
D10 then holds dobby's starts once account 1 is spent, which defeats the Goal's spreading of sessions over the accounts.
The walk cannot seed the list from the per-hub machine file either, since no reconcile reads one (PATTERN-config-layers, Machine layer).
The interactions and walkthrough lenses both raised this, and the four lenses and the handler all found its two companions on the same D1 sentence.
First, "added to that list in the same commit" cannot hold for a worktree's beam.yaml rename.
`reconcileWorktree` commits that rename in the worktree (`internal/hubreconcile/walk.go:346`, `:406`), while the list sits in the hub's tracked claude config, which `walkHub` commits in its hub-wide step first (`walk.go:145-157`).
On a walk whose hub-wide step is skipped, the worktree still receives a letter that D3 then refuses, so every launch there, the orch's included, is refused.
Second, `boardengine.RewriteRunSettings` skips every entry with empty `run_settings` (`internal/boardengine/runsettings.go:42`), so an entry that sets only `account` is never renamed.
It is BLOCKING because the upgrade silently drops accounts from every `auto` hub, and the skipped-step case refuses launches.

### [BLOCKING] The Open risks bullet the parent's decision settles is still in the record

**Location:** `_lym/discussion/decision-record.md:302`

**Issue:** The bullet still says "the parent may order the two or accept the gap".
The added entry 'Lettered accounts wait for config-version-skew' settles that choice and says the line goes.
The arbiter's added entry names the bullet and orders its deletion in full.
The rubric makes an Open risks line that such an answer settles a `consistency` finding whose fix drops the line.
It is BLOCKING here because Plan reads `## Open risks` and would be handed a choice that contradicts a recorded parent decision.

## Rejected

- bound-breaker B4 (the pin marker lives in a never-tracked cache, against PATTERN-lym-files): the declared text binds `.lym` to "a cache a fresh machine rebuilds or starts without".
  A pin belongs to one task worktree's row, and a fresh machine has no such worktree either; without the row the task falls back to the chain, which is starting without it.
  Today's rows and `lym claude account set` already live there (`accountstore.go:17-22`).
- existing-paths 1, interactions F-B, walkthrough 3 and bound-breaker B1 (the "same commit" list update): kept, merged into F27.
- existing-paths 2 (entries without `run_settings` skipped): kept, merged into F27, since its fix edits the same D1 sentence.
- walkthrough 1: kept as F27, the same defect as interactions F-A.

## Sound, but below this round's bar

This incremental round raises a new finding only at BLOCKING.
The items below are sound and below BLOCKING, so they are recorded here for the parent and are not findings:

- D10 removes the reservation at the first status line call, before an activity stamp exists, so until the first tool call the launch counts as neither reserved nor active (walkthrough 2, bound-breaker B6; `settings.go:483-487`).
- D10 names no carrier for the reservation id from dobby's admission to the run's first launch, and the reservation holds no hub or slug to look it up by (walkthrough 4).
- D12 and D13 relaunch an orch found alive while its watcher lives, and `relaunchStrand` spawns no watcher, so the watcher can exit on "strand gone" (bound-breaker B3). D12 is an unchanged hunk.
- D2's one-time seed takes every `~/.claude-account<n>` directory present, widening today's per-hub registrations (walkthrough 5, bound-breaker B2).
- claude.pacing.rate_span has no lower bound against the 15-minute minimum active time (bound-breaker B5).
- `lym claude run` forwards the words after `--`, so a print flag passes despite D4's claim (bound-breaker B7). D4 is an unchanged hunk.
- A status line call naming a number `unregister` removed has no stated outcome (bound-breaker B8).
- An ended launch counts as active for up to the 10-minute span (walkthrough 6).
- D13's bound at line 240 opens a sentence in lower case ("the task_account it writes…"), a fragment left by the round-1 edit.
