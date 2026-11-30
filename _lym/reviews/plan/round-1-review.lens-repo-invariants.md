```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over cards 1–12.

**Per card, each invariant checked**

- **Card 1**
  - Reflective seam test over `Runner`: held. No `//lym:seam` marker names `shuttleengine#Runner`.
  - Doc text: held. `internal/shuttleengine/doc.go` never mentions `inputSleep` or pacing; its only "sleep" (line 90) is about an API-error sleep.
  - New test files: none.
  - Card order: held.
- **Card 2**
  - Seam test over `Runner`: held.
  - Doc text: held. `shuttleengine/doc.go` says nothing about how run ids are minted.
  - The new test sits in an existing `tier0` file: held.
  - Card order: held.
- **Card 3**
  - Seam test over `claudeengine#Claude` or `Seams`: held. No marker exists.
  - Doc text: held. Card 3 edits `claudeengine/doc.go`, whose config-directory text (lines 107–108) the seams change.
  - Card order: held.
- **Card 4**
  - Seam test: held.
  - Doc text: held. Card 4 edits `claudeengine/doc.go`, whose lines 118 and 127 say the stamp uses hook-side time and `date`. It also edits `pattern/PATTERN-test-isolation.md`'s pre-start list (line 147).
  - New test function: it sits in the existing `tier1` file `hookcmd_integration_test.go`. Held.
  - Card order: held. It edits `Seams` after card 3 creates it.
- **Card 5**
  - Seam test over `shuttleengines#LaunchSeams`: held. No marker exists, and `envkit.NilSeams` is reached only from loomcli, battencli, shedrecipe and battenshed.
  - Doc text: held. Card 5 edits `shuttleengines/doc.go`, whose lines 19–21 ("New and every other builder pass the zero seams") the new entry point changes, and it extends `PATTERN-shuttle-provider-seam.md` line 25.
  - Card order: held. It uses `StampTimeEnv` and `NewForWorktreeWithSeams` from cards 3 and 4.
- **Card 6**
  - Seam test: held.
  - Doc text: held. Card 6 rewrites the `tmuxrec.go` package doc's standard-input sentence (lines 12–13).
  - Card order: held.
- **Card 7**
  - New test package needs a `TestMain` calling `tmuxkit.Main`: **broken** (finding 1).
  - Tier tags: held. One `tier0` internal test file.
  - Card order: held. It uses `shuttleengines.ProjectDir` from card 5.
- **Card 8**
  - Tier tags: held. `tier0` internal tests.
  - `TestMain`: broken, through card 7's gap (finding 1).
  - Kit import ban: held. `fswatch` and `envconfig` are not in `kitDeniedImports`.
- **Card 9**
  - Kit import ban: held. Card 9 widens `TestEnforcement_TestkitInvariant` for `os/exec` in the same card that adds the import.
  - Doc text: `internal/testkit/doc.go` line 9 is edited. Held.
  - Doc text in `PATTERN-test-isolation.md` lines 208–211: **broken** (finding 2).
  - Card order: held.
- **Card 10**
  - Tier tags: held. The `tier0` external test package shares card 7's binary.
  - `TestMain`: broken, through finding 1.
  - Card order: held. The loop has no case before card 12.
- **Card 11**
  - Hermetic git: held. `TestMain` gains `gitkit.HermeticGitEnv()`, which takes no arguments (`internal/gitkit/hermetic.go:32`).
  - Tier tags: held. The support file is untagged and holds no test; the `_llm_test.go` file is all `tier3`.
  - The mergeresolve import allowlist covers production files only, so the test-only imports are held.
  - Tree-sitter link: held. Neither `hubforge`, `shuttleengines` nor `fswatch` links tree-sitter.
- **Card 12**
  - Tier and platform: held. `_linux_test.go` is a platform suffix, not a tier tag, and the untagged `testmain_test.go` compiles on every platform.
  - Card order: held.

**Findings**

1. **BLOCKING, scope**
   - Location: `_lym/plan/07-llmrec-recording-format.md` (Create list). Cards 8, 9 and 10 add test files to the same package.
   - Summary: card 7 creates the new test package `internal/testkit/llmrec` (`TestApplyConfig_SetsEachKeyThroughTheModulesSpec`, internal tests), but no card creates `internal/testkit/llmrec/testmain_test.go` calling `os.Exit(tmuxkit.Main(m))`. Every test package must run through `tmuxkit.Main`, and nothing on the cards says why this one could not.
   - Evidence: `cmd/lym/tmuxisolation_test.go:2`, `:235`, `:267–274`; `pattern/PATTERN-test-isolation.md:22–26`. The sibling kit has one: `internal/testkit/tmuxrec/testmain_test.go`. A kit's test file may import tmuxkit, since `kitDeniedImports` binds non-test files only (`internal/testkit/enforcement_test.go:21–31`).
   - Fix: add `internal/testkit/llmrec/testmain_test.go` to card 7's Create list, with a `TestMain` calling `tmuxkit.Main`.

2. **BLOCKING, consistency**
   - Location: `_lym/plan/09-llmrec-world.md`, `**Extends:** pattern/PATTERN-test-isolation.md`.
   - Summary: the world kit asserts. It fails the test at cleanup naming each unanswered call, and it fails a failed or overrunning hook spawn with `t.Errorf`. The background says "A kit asserts nothing beyond `t.Fatalf` on its own setup, with two exceptions", naming `shedfake` and `envelope`. Card 9 only Extends the file with a Testkit bullet, so that sentence becomes false. Rewriting it is not an add-only change, so it cannot sit under Extends.
   - Evidence: `pattern/PATTERN-test-isolation.md:208–211`.
   - Fix: move `pattern/PATTERN-test-isolation.md` under card 9's `**Edit:**`, and rewrite the exceptions sentence to name `llmrec`'s unanswered-call and hook-spawn failures as a third exception. The other route is for the world to return those failures to the test instead of asserting them.

Tool calls:
1. Grep of `//lym:seam` markers and `envkit.NilSeams` users, the mergeresolve import guard, and the `tmuxisolation_test.go` rule. The manifest held no seam-marker or isolation-guard reads.
2. `go list -deps` over hubforge, shuttleengines and fswatch, the tree-sitter allowlist, and `HermeticGitEnv`'s signature. Needed to check card 11's link and hermetic invariants; the manifest lacked them.
3. Greps of the shuttleengine, claudeengine, testkit and shuttleengines `doc.go` files for the behaviour the cards change. The manifest had not read those docs.
