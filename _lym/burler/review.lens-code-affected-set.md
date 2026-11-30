```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, checking what the diff forces outside the lines it touches.

**Per change: the set found, covered or not**

| Change | Set | Status |
|---|---|---|
| `PassageReader`, `Standing`, `Passages`, `StandingPassages` signatures | install in `cmd/lym/main.go`, both Prepares, `Show`, heddle and engine tests, package docs | covered |
| `Target.Engine` set on the file rows | `promptTargetsFor`, `promptReach` (prompt targets only; file titles use `File`), `passagesOf`, `FileEntries`, doc comment | covered |
| `passageItems` name `heddle passage <slug>` | Codex size refusal and its test | covered |
| `skillListing` result, `ListedSkills`, `Plugin` and `Hook` fields | callers, tests, field docs | covered |
| `constructor` takes `LaunchSeams`, `NewWithSeams` | all constructor calls and literals, `shuttleengines/doc.go`, `PATTERN-shuttle-provider-seam` | covered |
| Driver prompt moved to `loomengine`, watch code to `battenwatch.go` | `start.go`, `drivewiring.go`, three stencil comments, `driverStrandDisplayName`, stale path references (none found) | covered |
| `manifest.json`, the `manifests/` copies | orphan sweep, strand lookup, other run-root scans (skip a directory with no `run.json`), `shuttleengine/doc.go` | covered |
| Manifest keys and instruction file names | both engines' `manifest.go`, `claudeengine/capabilities.go` | **not covered** (findings 1 and 2) |
| `lym shuttle manifest` | `cli.go` docs, cobra annotations, arg-validation test, `docs/overview.md` | covered |
| `internal/shuttleparity` | overview package tree, `doc.go`, `testmain_test.go` | covered |
| `testOnlyCodeAllowed` | `seatengine.Prompts` entry removed, interim entries gone | covered |
| Declared PATTERN change | `PATTERN.md` line matches the declared text, background file exists | landed |
| `PATTERN-engine-parity` background | card 9's content list | **partly** (finding 3) |
| Commit trailers | `Pattern-Departure` names an entry that forbids the way taken; the `Loosened-Check` entry is gone from the net diff | covered |

**Findings**

1. **BLOCKING, consistency.** `internal/shuttleengine/codexengine/manifest.go:19-29` and `internal/shuttleengine/claudeengine/manifest.go:24-34`
   - The cross-engine manifest keys are declared twice, once per engine: `prompt-engine`, `hand-written`, `question-deny`, `batching-nudge`, `deny-notice`, `creel-trust`, `subagent-passage` and `heddle-file/`.
   - The two engines must agree on these for the comparison to work.
   - This breaks `PATTERN-code-conventions`, "one named constant, declared once and referenced everywhere". `shuttleengine` already holds `WebsterForkDenyKey` for the same purpose.
   - Evidence: both const blocks as shown in the diff; `pattern/PATTERN-code-conventions.md:11`.

2. **BLOCKING, consistency.** `internal/shuttleengine/claudeengine/manifest.go:36`
   - The diff adds `localInstructionFileName = "CLAUDE.local.md"`, but `capabilities.go:35` in the same package still repeats the literal `"CLAUDE.local.md"`.
   - This breaks the same named-constant rule.
   - Evidence: `claudeengine/capabilities.go:34-35`.

3. **LOW, consistency.** `pattern/PATTERN-engine-parity.md:55-60`
   - Card 9 asks for "`lym shuttle manifest` and its bounds", but the background states only that no lasting copy is kept.
   - It omits these bounds:
     - the verb starts no session and runs no plugin hook or sandbox probe;
     - it writes the Codex home outside its temporary directory;
     - plugin contexts are listed unrun;
     - the developer-instructions size check leaves out plugin contexts, so a seat it passes can still be refused at launch.
   - Evidence: `_lym/plan/09-pattern-engine-parity.md:20`; the verb's `Long` in `internal/shuttlecli/manifest.go`.

**Tool calls**

1. Grep for driver-prompt and batten-watch references: the manifest covered only the moved symbols, not docs and stencils repo-wide.
2. Grep for `.Engine` readers in heddle and for shuttle verb lists: neither set was in context.
3. Printed `overview.go` and `target.go` spans: they read `Target.Engine` and were not in context.
4. Grep for stale `loomcli` driver paths in tests, yaml and docs, and for shuttle verb mentions: test files and docs were not searched before.
