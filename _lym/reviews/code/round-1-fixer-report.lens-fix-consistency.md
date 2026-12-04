```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F7 change set against its surrounding text.

1. **LOW**: `_lym/landing/summary.md`, "What changes" → **Docs.** bullet. The F6 fix changed `docs/gate-farm.md` (kept builds count toward the cache bound; only the call's first farm run builds), but the bullet's list of changed docs still omits it. Evidence: the bullet names `internal/gatecli/doc.go`, …, `docs/dotnet-hub.md`, `docs/overview.md`, the gate template and `pattern/PATTERN-gate-slot.md`, while `git diff 1ea5f5647 --stat` lists `docs/gate-farm.md`. The fixer edited this file for F1 and F5 and left the bullet as it was.

2. **LOW**: the F3 Bound lines in `internal/gatecli/doc.go` ("That build got that run's tier `env` for each variable the env sets and the call lacks"), and their twin in `docs/dotnet-hub.md` ("A later run starts from a build made with the tier `env` of the run that built…"). Both leave out that `gate.build.env` overrides those variables. Evidence: `farmRunRequest` builds the build's env as `slices.Concat(callEnvEntries(env, names), renderBuildEnv(build.step))`, so the build's own entry comes last and wins. `doc.go` says so two sentences earlier ("the build's own `env` wins over them"), so the unqualified Bound is wrong only for a variable that `build.env` also sets.

3. **LOW**: `docs/gate-farm.md`, the rewritten "A `shared_build` tier's run goes to the farm too." The added "too" follows "A vstest tier that asks for a TRX results file, or runs more than one invocation, stays on the hub's machine too.", so it reads as agreeing with a sentence that says the opposite.

The other siblings agree with the change: `internal/farmwire/doc.go`, the `BuildKey` comment in `runmessages.go`, `pattern/PATTERN-gate-slot.md`, `docs/overview.md`, the gate template, the `internal/farmserve/doc.go` copy-failure sentences, and the `run`, `layOut` and `keepBuild` comments.

Tool calls:
- `git grep` for kept-build and once-per-call wording, plus `git diff 1ea5f5647 --stat`: my context lacked the sibling statements in `overview.md`, the pattern, the template and `farmwire`, and the final list of changed files.
- `sed -n` spans of `internal/farmwire/doc.go`, `pattern/PATTERN-gate-slot.md` and `runmessages.go`: my context showed none of these passages.

I created no throwaway repositories.
