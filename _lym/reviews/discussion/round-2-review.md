---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:91
    summary: D4's token-scoped exemption leaves every whole-file allowlisted fabricengine file exempt from the new delete token, so D4's bound, its guard criterion and the PATTERN-fabric-boundary Review bullet claim a guard the design does not build.
    fix: "In D4 (decision-record.md:91-93), after the sentence on the token-scoped exemption, add: the new delete token is checked in every scanned file, the whole-file allowlisted ones included, ahead of the `allow.Allowed` early return in `TestNoDestructiveBypass_FabricengineProductionSource` (cmd/lym/destructiveguard_test.go:217-219), and housekeeping.go's token row is its only exemption. Today `destructiveGuardAllowlist` holds whole-file `scankit.Entry{Key, Why}` rows (destructiveguard_test.go:87-118) for destroy.go, boltsquash.go and the other listed files, and the scan returns before the banned-token loop for each of them. Leave D4's Rationale bound (line 96) as it stands, since it then holds. Extend the D4 guard criterion (line 187) to say the test also fails on the new delete token in a whole-file allowlisted file such as `internal/fabricengine/boltsquash.go`. In the PATTERN-fabric-boundary Review bullet (lines 201-202), say the token-scoped exemption is the only file that may hold the new token, allowlisted files included."
prior:
  - id: F1
    status: resolved
    answer: D4 no longer allowlists housekeeping.go whole; it gets a token-scoped row and stays scanned for every other banned token. The remaining gap, the other allowlisted files, is the new F16.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
    answer: The fixer's wider match, a records branch whose name without its records suffix ends in the slug, covers a prefix with no trailing slash, and a longer name ending in the slug only over-keeps. Accepted.
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: Reproduced with git 2.53.0 in a scratch repository; the stderr lines and exit code match the Constraint word for word.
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
    answer: The fixer's condition, that this machine holds no local copy, matches RecordsArchiveTags listing local tags before origin's (snapshotrecords.go:224-243) and covers a machine that never held one. Accepted.
  - id: F15
    status: resolved
---

### [BLOCKING] D4's guard exempts every whole-file allowlisted file from the new delete token

**Location:** `_lym/discussion/decision-record.md:91`

**Issue:** Round 1's fix replaced a whole-file allowlist row for `housekeeping.go` with a token-scoped row, so housekeeping stays scanned for every other banned token.
But the scan in `TestNoDestructiveBypass_FabricengineProductionSource` returns early for any file on `destructiveGuardAllowlist` (`cmd/lym/destructiveguard_test.go:217-219`) before it checks any banned token.
Those rows (`:87-118`) cover `destroy.go`, `boltsquash.go` and a dozen other fabricengine files.
D4 adds the new token to the banned list and gives housekeeping its own row, but says nothing about those files, so any of them may call the new irreversible origin delete with no guard failing.
Three statements in the record are therefore false of the design:

- the Rationale's bound that housekeeping is the one file in the package that may call the operation (line 96);
- the D4 guard criterion that the test fails on the new token in any fabricengine file but `housekeeping.go` (line 187);
- the PATTERN-fabric-boundary Review bullet that the exemption lets housekeeping, and only housekeeping, call the new delete (lines 201-202).

The interactions, walkthrough and bound-breaker forks raised this independently, and the handler found it from the focus directive's first entry.
It sits on hunks the round-1 fix changed.

## Rejected

- bound-breaker 2 (a local-mode removal's archive tag is the only copy and D5 drops it): `RemoveLocal` puts a `set-aside/<slug>/<sha>` tag on the records tip in place of the archive tag (`internal/fabricengine/remove.go:92-93`), and `removalWorktreeActions` makes `Local: true` tags in local mode (`internal/fabriccore/removal.go:300-308`). D5's added rule matches only `archive/` tags, so the counterexample's tag is not one D5 reaches.
- bound-breaker 3 (an empty but successful origin listing drops every past-retention copy): LOW, and in an incremental round a new finding must be BLOCKING. It also falls under D5's stated bound that a tag past the retention no machine pushed is lost.
- existing-paths 1 (the added records-branch listing has no deadline in the removal's foreground): LOW, below the incremental round's bar.
- existing-paths 2 (the clone check's origin read ignores the one-repository namespace): LOW, below the incremental round's bar. The fork itself judges the impact small, since origin's branch holds the same commits.

## Focus departures

- "In decision-record.md, the Decision that lets the new archive-tag delete past the destructive guard: is the stated bound true of how cmd/lym/destructiveguard_test.go applies its allowlist (destructiveGuardAllowlist holds scankit.Entry rows), and do its Rationale, its acceptance criterion and the PATTERN-fabric-boundary background change describe the same exemption the code would have?" No departure. All three describe the same exemption, and all three are false for the same reason (F16).
- Directives two to seven were driven, with verdicts as listed above or held: the leased multi-ref delete's git behaviour was reproduced, the prefix keep holds as an over-keep, and the per-tag dating and day rules agree between D2 and D3. No departure.
- The handler's own scratch repository from the git check, `.scratch/gitpush`, is still on disk: its removal with `rm -rf` was denied in this session, and it lies outside this round's write surface.
