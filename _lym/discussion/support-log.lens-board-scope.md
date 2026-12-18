```yaml
lens: board-scope
outcome: reported
```

Task: board-scope review of the decision record and support log against the board, peers and touching entries.

**Findings**

1. **MEDIUM (`scope`): D1 conflicts with the tenter release plan and with its own "no second bump" claim.**
   - D1 wants one tenter release that carries D4–D8, D10 and D11, and says "this design adds no second bump".
   - The tenter board's `release-v0-13-0` brief says it carries only "the nested start private temp dir". `tenter-bump-v0-12-0` waits for that tag and then bumps to it, per its Added-after-Discussion decision.
   - So this design's fixture changes need a later tenter release and a second lym bump, which no entry owns.
   - Fix: say the policy changes land in a later tenter release, and put the bump to it inside this design's change, not inside `tenter-bump-v0-12-0`.

2. **MEDIUM (`scope`): D2 and the plan notes claim work that `tenter-bump-v0-12-0` owns.**
   - D2 says "lym keeps no `${tmpdir}` placeholder, no `TMPDIR` it sets". The plan notes say "D2 removes that" about the reuse of `TMPDIR` in `internal/gatecli/tenting.go`.
   - The bump task's body already says to "Remove any lym-side grant or workaround the private /tmp and home make needless". Taking tenter's fixture also drops `tmpdir`, and the policy test forces lym's copy to match.
   - Fix: state D2's removal as something the bump task delivers before this change, not as work this change does.

3. **MEDIUM (`decision`): D5 and D2 contradict what the note `trial-step3-rerun-cs-sbone` records as decided for NuGet.**
   - The note's "Decided" says NuGet's http-cache writes land in the scratch (private) home. It says tenter's policy grants read-only `~/.nuget/packages`, and the scratch home carries its own `NuGet.Config`.
   - D5 moves `NUGET_HTTP_CACHE_PATH` and `DOTNET_CLI_HOME` into the per-hub agent cache.
   - D5 also changes tenter's fixture from binding `~/.nuget/packages` as the global folder to a fallback folder.
   - That note's rerun of trial step 3 on `cs` would then test a different NuGet setup from the one it states as decided.
   - Question for the parent: does this design replace the note's NuGet decisions? If so, the note's "Decided" text must be revised before its trial runs.

4. **LOW (`consistency`): D10 and tenter's `nested-start-private-tmp-dir` record fit together, but the record does not say so.**
   - tenter's record leaves a non-nested start without `namespaces` as v0.12.0 has it. D10's `required: true` refuses that start.
   - D10 also relies on a nested start counting `namespaces` as provided by the outer start (tenter `docs/running.md`). Neither point is stated in the record.
   - No conflict; it is worth stating in Constraints.

**Goal points of the entry**

- 1, tenter v0.12.0: met by D1, but finding 1 applies.
- 2, nested start writes: met by D2, matching the parent decision on `tenter-bump-v0-12-0` and tenter's task. Finding 2 applies.
- 3, query or default path: met by D3.
- 4, kind 2 strict: met by D4.
- 5, uv and npm: met by D5.
- 6, fourth kind for toolchains: met by D6.
- 7, `/etc`: met by D7.
- 8, git config grants: met by D8.
- 9, budgets and credentialed feeds: met by D9.
- 10, refuse without `namespaces`: met by D10.

**Entries, peers and commits checked**

- `tenter-bump-v0-12-0` (peer and touching task, with its Added-after-Discussion decision): findings 1 and 2.
- `trial-step3-rerun-cs-sbone`: finding 3.
- `closed-area` project aim: no conflict.
- tenter `nested-start-private-tmp-dir` record: no conflict; finding 4.
- tenter `release-v0-13-0`: finding 1.
- `pattern-md-at-headroom`: no conflict, since no PATTERN entry is added.
- Other peers, all unrelated (gate, burler, dobby, peer service): none.
- Parent commits: `lym loom peers` lists none.

**Decision notes**: the board has no `Decision for tent-grants-by-c0d30c-decisions:` note.

**Tool calls**

- I read tenter's `nested-start-private-tmp-dir` decision record and grepped `lym board list` for decision notes. My context had only a summary of that record and no decision-note check.
