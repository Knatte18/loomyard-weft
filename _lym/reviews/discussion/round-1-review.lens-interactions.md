```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. For each pair of decisions in the record that act on the same state, I checked whether both decisions still hold.

**Pairs checked**
- D4 × D10 (git-output parsing and the new PATTERN-gitrepo-client-boundary line): **broken**
- D3 internal × PATTERN-fabric-core execution rule × destroy.go tokens (where ownership tokens live): **broken**
- D1 fabric target × D1 engine target × D4 moves into gitrepo × D5 core growth (line budget): **broken**
- D1 × Auto-mode assumption × Rejected alternative (40,000 vs 40,442): **broken**
- D1/D2 in-process hooks and config reads × Constraint "existing go-git reads" × D8 files a verb leaves: **broken**
- D10 PATTERN-fabric-core line × D2 `Reread` and per-tip fetch: **broken** (wording only)
- D2 re-read under lock × D1 pull cap of 10: held. Pull asks only `PhasePreLock` and `PhaseOrigin`, so no field is read twice. Its two `FieldWeftDirty` asks fall on exclusive branches.
- D2 one ahead/behind count × pull's `FieldWarpFastForward` and `FieldWarpOwed`: held
- D2 × D3 (runner-produced facts in snapshot fields vs one read function per field): held
- D2 `gitrepo.New` in the reader only × D2 detached child and exported reads built for the call: held
- D2 dotgit fallback × D4 git only through gitrepo: held
- D3 merged action kinds × D8 mutation record kind for kind: held
- D3 destructive kinds × D4 destroy.go exception × Constraint PATTERN-fabric-boundary: held
- D4 keeps gitexec predicates × D8 refusal classes and error types: held
- D5 refusal wording as core data × D8 message wording may change: held
- D7 tests on both sides × D9 API stays × D1 before side: held
- D7 cap set to the measured total × Constraint cap 2,001 held at every card: held
- D7 parser tests × D4 parser move: held
- D6 doc.go cut × Constraint PATTERN-code-conventions × destructiveguard allowlist entry for doc.go: held
- D8 tests outside fabric × out-of-scope list: held

**Findings**

1. **BLOCKING · consistency** — `decision-record.md` D4 (line 98) against PATTERN changes (line 262) and D10 (line 207)
   - D4 lets `destroy.go` and `housekeeping.go` run gitexec and parse git output, and the D4 criterion (line 251) allows it too.
   - The declared PATTERN-gitrepo-client-boundary line says, with no exception, "fabric parses no git output".
   - `destroy.go` parses output today: `strings.Split` of porcelain and NUL lists at `internal/fabricengine/destroy.go:979`, `:1127`, `:1528`, `:1886`, `:2390` and `:2779`.
   - So the landed tree breaks its own declared PATTERN line.
   - Fix: either the PATTERN text names the destroy.go and housekeeping.go exception, or D4 moves those parsers into gitrepo typed reads and the exception covers only the destructive and `gc` calls.

2. **MEDIUM · consistency** — `decision-record.md` D3 (lines 80–86)
   - Bullet 1 says an action carries every input its runner needs, ownership tokens included.
   - Bullet 5 says the token stays in the run's mutation record and an inverse action names the creation it undoes.
   - Actions are `fabriccore` values. `fabriccore` imports only stdlib and fabriclayout (Constraints, line 220).
   - The tokens are destroy.go-private types (`createdToken`, `createdBranchToken`, `destroy.go:120-133`). The guard keeps them unforgeable by banning their literal outside destroy.go (`cmd/lym/destructiveguard_test.go:66-67`).
   - Bullet 1 therefore cannot hold alongside bullet 5 or the leaf constraint.
   - Fix: drop "ownership tokens" from bullet 1 and say the action names the creation, and the runner looks up its token in the mutation record.

3. **MEDIUM · design** — `decision-record.md` D1 table (line 32) against D4 (line 102) and Notes (line 268)
   - The fabric figure counts the net growth of gitrepo, dotgit and gitexec.
   - The other fabric packages hold 20,101 lines at `0e4f21e36` (fabriccore 12,874, fabriclayout 2,297, fabriccli 4,930). Notes add about 600 lines to the core for D5.
   - With the engine at its 19,000 target, fabric reaches about 39,700. That leaves about 300 lines for everything D4 adds to gitrepo: the ahead/behind read, plus typed reads replacing the parsers of porcelain status, worktree list, `ls-remote`, `ls-tree`, `diff-tree` and numstat.
   - Nothing estimates that growth, so the two line targets agree only if the engine lands well under 19,000.
   - The Open risk covers the engine target alone.
   - Fix: estimate D4's gitrepo growth and set the two targets so they agree.

4. **MEDIUM · design** — `decision-record.md` D1 (line 45) and D2 (line 63) against Constraints (lines 218–219) and D8 (line 177)
   - D1 says config, remote URL and hooks path reads run in-process. The Constraint says D2's in-process reads use gitrepo's *existing* go-git reads.
   - gitrepo has no config-key or hooks-path read. Only `RemoteURL`, the refspec read and `repo.Config()` in `refreads.go:113`, `blobread.go:398` and `pushdestination.go:48` exist, all reading go-git's local config (`internal/gitrepo/remote.go:45`).
   - The engine asks `rev-parse --git-path hooks` because that answer honours `core.hooksPath` (`internal/fabricengine/hook.go:59-63`). A local-config go-git read does not, which would move where the hook lands, a file D8 says stays.
   - Fix: state the new reads and the `core.hooksPath` resolution, or keep the hooks-path read as a git spawn and count it in pull's 10.

5. **LOW · consistency** — `decision-record.md` Auto-mode assumptions (line 231) against `support-log.md` Rejected alternatives (lines 91–92)
   - Both say 40,000 rather than 40,442 "leaves room for the core's growth".
   - A lower target leaves less room, not more. The reason given is inverted, and D1's rationale holds no correct one.
   - Fix: state the real reason, or set the target at 40,442.

6. **LOW · consistency** — `decision-record.md` PATTERN changes (line 261) and D10 (line 202) against D2 (lines 61 and 64–66)
   - The declared PATTERN-fabric-core line says the engine "reads a field once a phase".
   - D2 re-reads a field within a phase when an answer's `Reread` names it, and keeps per-tip fetches as a separate read.
   - Read literally, the PATTERN line forbids D2's own `Reread` path.
   - Fix: add "unless the rule asks it again", or similar, within the cap.

Tool calls:
1. `internal/fabriccore/pull.go` field list: to check D1's pull cap of 10 against the fields pull's rule asks. The context had no pull rule.
2. `internal/fabriccore/pull.go` `PullRule` ask sequence: to see which phases pull uses, for D2's re-read-under-lock rule against D1's cap.
3. `internal/fabriccore/pull.go` second `FieldWeftDirty` ask and `snapshot.go` phases: to tell whether pull asks a field twice within one phase.

No throwaway repositories created.
