```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and the record's `Added after Discussion` entry.

**Decisions**
- **G1 (Goal):** match `gitexec.Run` as a whole identifier (word boundary after `Run`) or by AST, "so `gitexec.RunGit` is judged on its own".
  - Built by C1 and C2. C3 extends it.
- **G2 (Goal):** the guard should flag calls that can spawn a process, "not a longer identifier that shares a prefix".
  - Built by C1, C2 and C3.
- **A1 (Added after Discussion, parent):** red-first is waived. `TestTierPurityFailures` and `TestFirstBannedToken_MatchesWholeNames` pin the fixed matcher and stay in `cmd/lym/tierpurity_test.go`.
  - Built by C5.

**Changes**
- **C1:** `containsWholeName` and `isIdentifierByte` are added, and `firstBannedToken` now calls `containsWholeName` in place of `strings.Contains` (`cmd/lym/tierpurity_test.go:242-272`). The `unicode/utf8` import comes with them.
  - Traces to G1 and G2.
- **C2:** `bannedTokens` gains `gitexec.RunGit`, `RunStdin`, `RunWithin`, `RunWithEnv` and `exec.CommandContext` (`cmd/lym/tierpurity_test.go:75-88`).
  - Forced by C1: whole-name matching would otherwise unban spawning names that the base banned through the prefix.
  - The base text of `pattern/PATTERN-test-speed.md` bars `RunGit` and `CommandContext` by name. Under G1, banning `RunGit` by its own token is `RunGit` being "judged on its own".
- **C3:** whole-name matching now covers every token, not only `gitexec.Run`: `exec.Command`, the `hubforge` tokens and `DeltaGit`. A trailing dot keeps a package-wide ban (`lymbin.`).
  - Traces to G2's general statement, which covers any longer identifier that shares a prefix, not only `gitexec`.
- **C4:** the file-head comment, the `bannedTokens` doc, the `TestTierPurity_UntaggedTestsSpawnNothing` doc and the `firstBannedToken` doc are reworded from "raw substring" to "whole name".
  - Forced by C1, since the old text would be false.
- **C5:** two rows are added to `TestTierPurityFailures`. `TestFirstBannedToken_RecognizesDeltaGit` becomes `TestFirstBannedToken_MatchesWholeNames`, with three new rows and a new `testtiming:keep` note.
  - Traces to A1, which names both tests by their new names.
- **C6:** the `pattern/PATTERN-test-speed.md` tier0 bullet is reworded ("a `gitexec` run function", "matched whole").
  - Forced by C1 and C2, because the background describes the guard's matching and it is the rule document for this change.

**Verdict on the goal's motivating case:** a tier-0 test that references `gitexec.RunGit` but spawns no git still fails the guard, now under its own token. Not a scope finding:
- G1's literal remedy, "judged on its own", is built.
- `RunGit` can spawn git (`internal/gitexec/gitexec.go:447`).
- The base `pattern/PATTERN-test-speed.md` tier0 section bars `RunGit` by name, and a constraint outranks the fasit.
- The change description discloses this choice under Design decisions (`_lym/landing/summary.md:20-24`).

**Findings:** none. Every change traces to a decision or is forced by a traced change, and every decision has a change that builds it.

Tool calls: none. Throwaway repositories created: none.
