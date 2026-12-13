```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's Goal points and the record's Added-after-Discussion entry.

**Decisions**
- G1 — a boolean `gate.format`, on by default, read through the layered config like every other `gate` key.
- G2 — off, the format step runs neither before a verify gate nor after a build row and makes no formatting commit; everything else about the gates stays as it is.
- G3 — `lym loom fmt` works whatever the key says. The Added entry below replaces this point.
- G4 — `lym config gate` lists and documents the key, and `docs/languages.md` and the gate docs name it where they describe the step.
- G5 — out of scope: a per-language skip list.
- A1 — Added after Discussion (parent, 2026-12-13): remove the `lym loom fmt` verb and its code, tests and docs, and keep what the format step itself uses, such as the in-process go-format kind.

**Changes, each with the decision it traces to**
1. `gate.format` in `internal/gateslot`: the `Config.Format` and `configFile.Format` fields, the `decodeConfig` copy, the `formatKey` constant in `keynames.go`, `ConfigSpec`'s `CategoryCrossPair` entry, the `template.yaml` line `format: true` with its comment, and the `TestLoadConfig` row plus `templateDefaults` `Format: true`. Traces to G1 and G4: the template line documents the key in `lym config gate`, and the test edits follow from the change.
2. `switchedByGateFormat`, wired into `formatStepOf` in `internal/loomcli/formatstep.go`, and `TestSwitchedByGateFormat`. Traces to G2, with a fresh config load at each call per G1.
3. Docs naming the key: `docs/languages.md`, the `internal/sourceformat` row of `docs/overview.md`, `internal/gateslot/doc.go`, and the "Format step" section of `internal/loomcli/doc.go`. Traces to G4. The overview row is a place that describes the step, so it is inside G4's reach.
4. Verb removal:
   - deleted `fmtverb.go` and `fmtverb_test.go`;
   - removed the `fmtCmd()` registration in `cli.go:589`;
   - dropped `"fmt"` from `verbUsesLightweightWiring` (`cli.go:375`), `resolveRunID` and `verbActsOnWorktreeFiles` in `arm.go`;
   - removed the verb's rows from `arm_seed_test.go` and `wiring_test.go`;
   - cut `wiringfamily_pairhub_test.go` down to the lint-comments case;
   - removed the verb from the loom verb list in `docs/overview.md` and from `internal/loomcli/doc.go`.

   Traces to A1.
5. `sourceformat.InProcess` removed (`format.go:60`). Forced by change 4: its only caller was `planFormat` in the deleted `fmtverb.go`. The go-format kind itself stays in the `formatters` map, which `format.go:127` uses, as A1 asks.
6. `formatStepOf` moved from `fmtverb.go` to `formatstep.go`. Forced by change 4, because the verb's file is deleted.
7. `pattern/PATTERN-cwd-resolution.md:9` no longer cites `lym loom fmt` as its example. Forced by change 4, since the citation would go stale.
8. Commit 8bb17137 ("Format the changed source files") only reformats the closing `}` of the table in `arm_seed_test.go`. Forced by change 4's edit of that table.

**Each decision and the changes that build it**
- G1: changes 1 and 2.
- G2: change 2. Every format site goes through `env.FormatStep`, which is set only from `formatStepOf` (`wiring.go:959`).
- G3: no change builds it, and none should; A1 replaces it.
- G4: changes 1 (template line and `ConfigSpec`) and 3.
- G5: correctly absent.
- A1: changes 4, 5, 6 and 7.

**Findings**
None. Every change traces to a decision or is an edit that a traced change forces. Every decision still in force has a change that builds it. G3 is left unbuilt deliberately, because A1 replaces it, so it is no gap.

**Tool calls**
1. `git show --stat` of the three commits, plus the body of 8bb17137. My context had the combined diff but not which commit made which change, and change 8 needed tracing.
2. `internal/gatecli/doc.go:570-592`. My context held only a grep hit at line 580. I needed the passage to judge whether it describes the step in a way G4 asks to name the key. It describes only the formatted-trees carry, so it needs no key mention.

I created no throwaway repositories.
