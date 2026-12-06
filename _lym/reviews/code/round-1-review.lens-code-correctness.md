```yaml
lens: code-correctness
outcome: reported
```

Fork for the code-correctness lens: I traced each function and branch the diff adds or changes through concrete inputs.

**Functions and branches, the case run, and the result**
- `SectionBullets`, blank then indented paragraph: `- a\n\n  later\n- b` gives `["a\n\nlater","b"]`. Correct.
- `SectionBullets`, blank then an unindented line: `- a\n\nprose` flushes `a`. Correct.
- `SectionBullets`, two blank lines then indented text: they collapse to one empty line, as the doc says. Correct.
- `SectionBullets`, blank then an indented fence: the fenced branch flushes, the same as before the diff. Correct.
- `renderBullets`: `"a\n\nlater"` renders as `- a`, an empty line, then `  later`, and reads back unchanged. Correct.
- `coverage`, cut branch:
  - `"D1: first"` against `"D1: first holds."` gives `criterion-cut`. Correct.
  - `"a\nmore"` against `"a\nmore\n\nlater"` gives `-cut`. Correct.
  - An empty text gives `-unknown`. Correct.
  - `"D1"` against `"D10: …"` is reported as cut instead of unknown. It is still refused, but the message is wrong. NIT, not filed.
- `dependencies`, landed branch:
  - A dependency on a done task while not filing gives `depends-landed`. Correct.
  - A landed task pruned from the board but listed in `board_checked` passes silently, because the earlier rule treats a gone entry as landed. Handler's scope call, not filed.
- `missingDependencies`:
  - A part depending on draft X, where X changes the same package, passes. Correct.
  - Path `internal/a/sub/x.go` against package `internal/a` does not match, as designed. Correct.
  - Package `.` against `go.mod` matches. Correct.
  - A part depends on board task X, and X depends on task T, which changes the part's package. T is still reported, because `reachable` follows only the proposal's parts' edges and `BoardEntry` carries no `depends_on`. Finding 3.
- `slugNamed`: `"draft-elsewhere's overlap"` matches, and `"foo-bar"` does not match slug `foo`. Correct.
- `partSizes` and `changedLinesPattern`:
  - `"2,001 changed lines"` gives 2001. Correct.
  - `"0.1 hundred lines"` gives no match and the no-count finding. Correct.
  - A count too large for an integer fails `Atoi` and is reported as stated but wrong. Correct.
  - `"12,34 changed lines"` reads as 34. NIT, not filed.
  - Darn sums: 2000 passes and 2001 is refused. Correct.
- `partSizes` at Raddle-File: an approved proposal whose `cost_line` lacks the new form is refused at filing. Finding 4.
- `checkMergeKeepsDecisionIDs`:
  - Removing `plan-b` (D2) into `plan-a` (D1) is refused. Correct.
  - The same merge with sibling `plan-c` also holding D2 passes. Correct.
  - Merging `plan-b` of Sketch `plan` into an entry of another Sketch whose own record has a different, unrelated D2 passes, so D2 is lost. Finding 1.
  - A store.json that cannot be decoded refuses every merge, raddle-related or not. Finding 5.
  - A record that cannot be read refuses the merge with the error. Correct.
  - A kept slug that is not a string skips the check, and `Store.MergeTasks` then errors anyway. Correct.
- `recordDecisionIDs`: a missing file or an entry not flagged discussed gives none. Correct.
- `raddleBoardContext` building `Paths`:
  - A task whose run is in flight but whose worktree is absent, or whose merge base fails, gets `readPeerLine` `Unreadable` and no paths. Nothing is logged or returned. Finding 2.
  - With filing set, the paths are still built, including git reads per run. Wasted work, not filed.
- `storedPartPackages` and `readStoredProposal`:
  - A proposal that fails to parse is logged and gives nil. This is documented. Correct as designed.
  - A store directory with no `proposal.yaml` logs a warning on every check. Noise only.

**Findings**

1. MEDIUM, design. `internal/boardengine/raddlestore.go:107` (`checkMergeKeepsDecisionIDs`, the holder loop): the kept entry's record counts whatever Sketch filed it, so a same-named id from an unrelated record masks a lost id. Example: merging `plan-b` (Sketch `plan`, D2) into another Sketch's part whose record holds its own D2 passes, and `plan-b`'s D2 reaches no run. The summary's claim that ids are compared "only within one Sketch, since `D1` of one record is unrelated to `D1` of another" (`_lym/landing/summary.md:42`) contradicts the code here and `internal/boardengine/doc.go:451`.

2. MEDIUM, design. `internal/loomcli/raddlecontext.go:59-60`: `readPeerLine(...).ChangedPaths` is taken and `Unreadable` is dropped. A run in flight whose worktree is absent (another machine) or whose git read fails contributes no paths, with no log and no error, so `depends-missing` passes a part that overlaps it. The stored-proposal failure next to it is logged, which makes this path inconsistent. Evidence: `internal/loomcli/peers.go:352-356` and `peers.go:386-403`.

3. LOW, design. `internal/raddleparser/check.go:172` (`missingDependencies`) through `reachable` (`check.go:380`): the depends_on path follows only the proposal's parts. A part that depends on open board task X, which itself depends on task T, is still refused for T, although the board orders it after T. `BoardEntry` (`check.go:89-97`) carries no `depends_on`. The writer can work around it with a direct edge or a slug named in `cost_line`.

4. LOW, design. `internal/raddleparser/check.go:221-247` (`partSizes`) runs at filing, per `contracts/specs/raddle-proposal-spec.md` ("Raddle-File runs every check but …"). A proposal approved before this change, with a `cost_line` like "one tapestry part", fails at Raddle-File (`internal/loomshed/raddlefile.go:226-232`). It is sent back after approval with a way forward that names `raddle-propose`.

5. LOW, design. `internal/boardengine/raddlestore.go:92-95`: `ReadRaddleStore` runs for every `lym board merge` that has a kept slug, before checking whether any removed slug is a filed part. One store.json that cannot be decoded refuses merges of entries that have nothing to do with raddle.

Tool calls:
1. `internal/loomshed/raddlefile.go:215-245`, `internal/discussionparser/partsplice.go:44-95` and `internal/raddleparser/check.go:428-478`. My context lacked how Raddle-File handles check findings, the fence and skip branch of the bullet loop, and the `dependencies` switch before the new case.

I created no throwaway repository.
