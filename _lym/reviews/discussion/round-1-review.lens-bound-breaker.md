```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: each bound, guarantee and claim about existing code in the decision record, attacked with a concrete counterexample.

**Claims attacked**
- D4 says no engine file but `destroy.go` and `housekeeping.go` parses git output, and the declared PATTERN line says "fabric parses no git output": **broken.**
- D4 says `cmd/lym/destructiveguard_test.go` still sees every destructive primitive once no new `gitrepo` method is added: **broken.**
- D3 says an action carries ownership tokens: **broken.**
- D2 and D1 say config and hooks path reads run in-process through go-git: **broken.**
- Constraints say D2's in-process reads use `gitrepo`'s *existing* go-git reads: **broken.**
- D2's fetch bound under the remote-refs lock, which the origin judge must hold from its origin read to its verdict: **broken** (the record is silent).
- D1 says fabric below 40,000 is reachable beside engine at most 19,000, and Auto-mode says 40,000 "leaves room": **broken.**
- D1 says per-verb-call git process counts are measurable over D7's tests on both sides: **broken.**
- D2 says in-process ref and `HEAD` reads hold on any repository, with a fallback only for `dotgit`: **broken** (LOW).
- D2 says the fetch is bounded per phase and per `Reread`, including the origin judge's backoff loop: held, because the core's loop length bounds it.
- D4 says `rev-list --left-right --count` second count 0 means B is an ancestor of A: held (reproduced on git 2.53.0: `2 1`, `1 0`, `0 1`).
- D4 says the engine keeps `gitexec` error predicates: held, since `gitexec.IsTransportFailure` parses inside `gitexec`.
- D7 says it asserts through `fabriclayout` mutation kinds that exist on the before side: held (`internal/fabriclayout/mutation.go:114`).
- The Constraint that the builder cap is 2,001 at `0e4f21e36`: held (`internal/fabricengine/builderbudget_test.go:24`).
- D2 keeps the `dotgit` ref-storage fallback: held for `ListWorktrees`.

**Findings**

1. **BLOCKING, consistency.** `decision-record.md:98-99` and `:262` (D4 and the PATTERN changes).
   D4 lets `destroy.go` keep parsing git output, but the declared `PATTERN-gitrepo-client-boundary` text says "fabric parses no git output". Once landed, the PATTERN line is false.
   Counterexample: `destroy.go` splits git output at lines 979 (porcelain), 1127, 1528, 1886, 2390 and 2779. D4's exception keeps all of these in the engine.
   Evidence: the `strings.Split` grep over `internal/fabricengine/destroy.go`.

2. **MEDIUM, design.** `decision-record.md:100` (D4) together with D3.
   The guard's ban on `ResetHard` is spelling-based. It bans only `code.ResetHard(` and `records.ResetHard(`, not `.ResetHard(` itself.
   D3 merges action kinds that run the same git effect, so one shared runner serves both sides through a side-neutral handle. A spelling such as `repo.ResetHard(` or `side.ResetHard(` in a runner file would pass the guard.
   `DropRemoteTracking` is not banned at all. So "no destructive method added to gitrepo" does not keep "every destructive primitive" visible to the guard. D4 needs to bound the runner registry's handle spelling, or have the guard ban `.ResetHard(`.
   Evidence: `cmd/lym/destructiveguard_test.go:17-19` and `:69-82`.

3. **MEDIUM, consistency.** `decision-record.md:80` against `:85` (D3).
   "An action carries … ownership tokens" cannot hold.
   - The tokens are `createdToken` and `createdBranchToken`, types in `fabricengine`.
   - Their literal is banned outside `destroy.go`, because the guard, not the type system, keeps them unforgeable.
   - `fabriccore` imports only the standard library and `fabriclayout`.

   So a core action cannot carry one, and the bullet contradicts D3's own later bullet that the token stays in the mutation record.
   Evidence: `internal/fabricengine/destroy.go:120-134`; `cmd/lym/destructiveguard_test.go:66-67`.

4. **MEDIUM, design (unpinned tool fact).** `decision-record.md:45` (D1) and `:63` (D2).
   The claim that hooks path and config reads run in-process through go-git is broken. go-git's `repo.Config()` reads the repository's local config only: no global or system layer, no includes.
   `InstallPostCheckoutHook` deliberately asks `git rev-parse --git-path hooks` because it honours `core.hooksPath`.
   Counterexample: an operator sets `core.hooksPath` globally, and an in-process read then places the hook where git never looks. That breaks D8's promise that the files a verb leaves stay the same.
   The record states no observed result or pin for which config keys go-git resolves the same as git.
   Evidence: `internal/fabricengine/hook.go:59-65`; `internal/gitrepo/refreads.go:113` (`repo.Config()`).

5. **LOW, consistency.** `decision-record.md:219` (Constraints).
   "D2's in-process reads use internal/gitrepo's existing go-git reads" is false for config keys and the hooks path.
   `gitrepo` has no config-key or hooks-path method; only `Upstream`, `UpstreamSHA` and `RemoteURL` read config in-process. Meanwhile the engine runs `git config --get` and `--get-regexp` at `cleanup.go:316`, `pushclassified.go:370`, `recordsgit.go:261`, `recordslayout.go:86` and `recordsreads.go:258`.
   Evidence: those grep results.

6. **MEDIUM, design.** `decision-record.md:64-65` and `:218` (D2 and Constraints).
   The rule that the origin judge holds the remote-refs lock from reading origin to its verdict, across the core's wait-and-`Reread` loop, is not carried into the reader design.
   Counterexample: the reader's per-phase fetch takes and releases the lock inside `gitrepo`, and the core then decides outside it. A concurrent push's tracking-ref write lands between the read and the verdict.
   Today `originreconcile.go:535` holds it explicitly through `gitrepo.New(dir).HoldRemoteRefs()`. That is also a `gitrepo.New` outside the reader, which D4's "only in the reader" must absorb.
   Evidence: `pattern/PATTERN-gitrepo-client-boundary.md:74-76`; `internal/fabricengine/originreconcile.go:535`; `internal/fabriccore/originjudge.go:101`.

7. **MEDIUM, consistency.** `decision-record.md:32-33` (D1) and `:231` (Auto-mode).
   The two line targets do not fit together:
   - The engine at 19,000 means a cut of 15,584, which puts fabric at 39,101.
   - Adding the core's estimated 0.6k gives about 39,700, so roughly 300 lines are left for the net growth of `gitrepo`, `dotgit` and `gitexec`.
   - D4 moves into `gitrepo` the parsers of porcelain status, worktree list, `ls-remote`, `ls-tree`, `diff-tree` and numstat, and adds the ahead and behind read. The engine files holding them include `pushclassified.go` (1,187 lines), `refscanner.go` (675), `remoteleftover.go` (344), `worktreelist.go` (187), `linechange.go` (125) and `dirtiness.go` (91).
   - The Notes' estimates leave out the client packages' growth.

   So meeting the engine target does not come close to meeting the fabric target.
   The Auto-mode line says 40,000 rather than 40,442 "leaves room for the core's growth". A lower target leaves less room, so the reasoning is inverted.
   Evidence: the `wc -l` of those engine files; `decision-record.md:268`.

8. **MEDIUM, design (deferred fact).** `decision-record.md:37` (D1, git processes per verb).
   The record gives no way to attribute trace2 processes to one verb call.
   Counterexample: Remove's remote-teardown child and `SpawnPairPush` are detached processes that run after the verb returns. Their git processes have no parent SID, because lym is not git, so they look top-level and are not tied to the call.
   Moving work from the parent into the child would then pass "no verb call above its before figure" while total work is unchanged. Parallel tests writing one `GIT_TRACE2_EVENT` directory interleave as well.
   The method for counting a call's processes, and whether a child's processes count toward its call, has to be settled in the record.
   Evidence: `pattern/PATTERN-fabric-boundary.md:79-85`; `docs/research/speed/fabricengine-spawns-2026-11-09.md` (top-level means a session id with no `/`).

9. **LOW, design.** `decision-record.md:63` (D2).
   The ref-storage fallback is stated only for `dotgit`, yet D2 moves ref, `HEAD`, upstream and branch reads onto go-git too. go-git reads the `files` ref backend.
   Counterexample: a hub cloned under a global `init.defaultRefFormat=reftable` gets missing or wrong in-process ref answers, and no fallback is named for them.
   Evidence: `internal/dotgit/doc.go:18-19`; D2's in-process read bullet.

I created no throwaway repositories.

Tool calls:
1. `cmd/lym/destructiveguard_test.go:55-86`, the banned-token list. My context had only the header and the allowlist.
2. Remote-refs lock sites, the `Mutations` type locations, `gitrepo.Upstream`'s config read, the engine's `git config` reads and the parser file sizes. None of these were in the manifest.
