```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. Checked pairs of decisions in the TypeScript decision record that act on the same state, and the acceptance criteria against them.

**Findings**

1. **MEDIUM — D1 × D13 (workspaces).**
   - D1 claims npm workspaces are supported.
   - D13 skips only the root entry, `link: true` entries and `inBundle` entries, and demands an `https` `resolved` for "each other entry".
   - In a lock v3, each workspace package also has its own `packages/&lt;name&gt;` entry with no `resolved` and no `link`. D13 would give it a local cause.
   - Result: every workspaces hub's farm runs stay local, which contradicts D1. D9 already runs Whole for `workspaces`, so narrowing is consistent; the farm is not.
   - Fix: skip entries whose key is not under `node_modules/`.

2. **MEDIUM — D10 × D11, and D10 × the shared helper it reuses from `python-checkout`.**
   - D10 says red when "the run exits non-zero". It also says unjudged when "no testcase of the changed files ran".
   - D11, and Python's existing rule that "a run that judged none of its tests exits 1, as one that wrote no readable JUnit file", make a non-zero run with no readable JUnit file a failure (exit 1), not red.
   - A file that fails to load, with exit 1 and no testcase recorded, meets both "red" and "unjudged" and the helper's "unread → 1".
   - The record gives no precedence among the three. D10 sharing the helper with `python-checkout` makes the conflict concrete.
   - Fix: state the order, for example: no readable JUnit → failure; non-zero exit with a readable JUnit file but no failing testcase → red; and so on.

3. **MEDIUM — D10 × D11 (path base).**
   - D10 matches JUnit `classname` against the diff's changed paths.
   - D11 says `classname` is "the file's relative path", but vitest makes it relative to the vitest root (the config directory or the tier `dir`), not to the worktree.
   - When the tier `dir` or vitest root is not the worktree root, no testcase matches and every run reads unjudged.
   - Fix: D10 should name the base it rebases the paths onto.

4. **MEDIUM — D5 × D5's own `ParseMintedCSharpID` keep.**
   - The scan exempts only `internal/planglyph/alphabet.go` and "files implementing a plan kind".
   - `ParseMintedCSharpID` stays in `internal/planparser/glyphref.go`, which is not a plan-kind file and references quarry's C# constant. The scan would fail on the repository, against D5's acceptance bullet "passes on the repository".
   - Evidence: grep shows `glyph.CSharp`/`glyph.Python` non-test references only in `glyphref.go`, `validate.go`, `boundary.go` and `alphabet.go`.
   - Fix: move the function into the csharp kind's file, or list `glyphref.go` as exempt.

5. **LOW — D4 acceptance × D15 ordering.**
   - The D4 test seeds a `none` plan on the `typescript` row "from a card's path and glyph targets".
   - Glyph targets parse only once the row has `glyph_alphabet: typescript`, which D15 holds back until quarry v0.6.0 is tagged.
   - The D4 part cannot land that test before D15. Either split the glyph half into D15's criterion or say so.

6. **LOW — D2 × D10 (`gate.build` in red-first).**
   - D2 sets `shared_build: true` on the vitest tiers and `red_first_shared_build: false`.
   - The record does not say whether a red-first tier run in the base checkout triggers the tier's shared build (`tsc`).
   - If it does, `tsc` fails on the base for any test that names a new member. D10's exit rule then reads red for a type error rather than a behaviour, as C# counts a non-building test.
   - Acceptable, but D10 should state it.

7. **LOW — D3 × D11 (conflicting call words).**
   - D3's registry entry lists building the counter, writing the word, and reading results. It omits the check that refuses a call's own words that already set the results file.
   - Today that check is `conflictingResultsWord` in `trx.go`, with a per-format switch.
   - vitest needs it to refuse `--reporter`/`--outputFile` after `--`. Without it in the entry, the switch stays per-format outside the registry.

8. **LOW — D14 × D6 (shared npm cache).**
   - `npm_config_cache={dependencies}` points every concurrent run at one kind directory.
   - npm may write under its cache: `_npx` when `npx` resolves a package not in `node_modules`, and lock or tmp dirs.
   - The record does not say whether runs may write the farm dependency directory, or whether it is read-only to them.
   - The farm has a `Steps.ReadOnly` mount mechanism, but I could not confirm which paths it covers. If the directory is read-only, a stray npm write fails runs. If it is writable, runs share mutable state.
   - D14 should state which, and its real-npm test should run against that mode.

9. **LOW — D14 × the hub's tier commands.**
   - `npm_config_ignore_scripts=true` in `run_settings` applies to every farm command, not only `npm ci`.
   - A tier command `npm test` then skips `pretest`/`posttest` on the farm but runs them locally, per npm's documented `ignore-scripts` behaviour.
   - This divergence should be scoped to the install step or named as a bound.

10. **LOW — D3 × D6/D13 (wire bump).**
    - D3 bumps `farmwire.ProtocolVersion` once.
    - If D6's renamed dependency layout or D13's new kind travels as a separate raddle part that changes wire shape, that part needs its own bump.
    - The record ties the bump only to D3.

**Pairs checked**

| Pair | Result | Note |
|---|---|---|
| D2 × D14 | held | The install step precedes the first command, including the build on the farm. |
| D2 × D10 | held, with LOW 6 | |
| D2 × D9 | held | Test suffixes, `own_as_diff`, no narrowing. |
| D2 × D8 | held | `tool_paths` skip `node_modules` in the scan. |
| D3 × D10 | held | Tier selection by counter. |
| D3 × D11 | held, with LOW 7 | |
| D3 × D6/D13 | held, with LOW 10 | Protocol bump. |
| D4 × D9 | held | Neutral seeds feed the shared closure. |
| D4 × D5 | held | Both reshape `planKinds`; compatible. |
| D4 × D15 | broken, LOW 5 | Test ordering. |
| D5 × D5 (ParseMintedCSharpID) | broken, MEDIUM 4 | |
| D5 × D15 | held | `alphabetCodes` is exempt. |
| D6 × D14 | held for the path; LOW 8 | Writability. |
| D6 × D2 (python `UV_FIND_LINKS`) | held | |
| D6 × D13 | held | Per-kind fetch root. |
| D8 × D9 | held | D9's package.json Whole duplicates D8's non-source rule; harmless. |
| D10 × D11 | broken, MEDIUM 2 and 3 | |
| D10 × D8/D9 | held | Changed test files come from the row's `test_files`. |
| D12 × D14 | held | npm is kept in the distribution; the `bin/npm` symlink travels. |
| D13 × D14 | held | Foreign-platform skips are pinned by D14's test. |
| D1 × D13 | broken, MEDIUM 1 | |
| D14 × the hub's tier command | LOW 9 | |
| D7 × D5, D7 × D16 | held | |
| Constraint, literal scan × D2 | held | The grep found no existing non-test `.ts`/`package.json`/`tsconfig.json`/`package-lock.json` literals. |
| Constraint, PATTERN-gate-farm × D14 | held | Offline install. |

**Tool calls**

1. Grepped non-test Go for `glyph.CSharp`/`glyph.Python` references, for TypeScript file-name literals, and for shared build in red-first. My context had only a partial grep over a few packages, so I needed this for D5's scan and the literal constraint.
2. Grepped `farmserve` for read-only cache mounts and red-first shared-build use. My context lacked the farm run's mount rules, which D14's shared cache depends on.
3. Located the files using `SharedBuild` and the `farmserve` bind mounts. Call 2 was inconclusive.
4. Read the `farmserve` `ReadOnly` mount sites. I needed to see which paths runs get read-only; this was still inconclusive for the dependency directory.
5. Read the `SharedBuild` uses in `gatecli/tiers.go`, to see whether a tier run triggers the build. It shows `buildOnly` and `noTests` handling only, so I left this as LOW 6.
