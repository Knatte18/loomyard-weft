```yaml
lens: bound-breaker
outcome: reported
```

Lens bound-breaker: I tested each claim and bound in the decision record against concrete paths that could break it.

**Findings**

1. **MEDIUM — D7 (and the Constraint that cites `update.go`).** The claim that the hub's table and the farm's are always the same file is broken.
   - The hub does not send its own build. `update` sends the `lymfarm` binary installed next to `lym` (`selfexec.FarmBinary`) and compares hello's build id with that file's digest.
   - Counterexample: an operator rebuilds `lym` with a new python farm block but does not redeploy `lymfarm` next to it. The farm's hello matches the stale `lymfarm`, so no update is sent. The hub's table then names a farm block the farm server doesn't have. Today that gives the error "is no language the farm runs" inside provisioning, not a clean "stays local" route.
   - Also, when `FarmBinary` is empty, `update` sends nothing ("An empty FarmBinary sends nothing"), so a farm on any build is accepted.
   - Fix: say the tables match only while `lym` and `lymfarm` come from one deploy. Keep a route reason for a language the farm's hello doesn't list (hello already carries `Toolchains`), or say the farm's refusal is the outcome.

2. **MEDIUM — D6 and its acceptance criterion.** The scan as written cannot pass on any realistic tree.
   - `"none"` appears as a string literal in 70 non-test files under `internal/` and `cmd/`. It is a value in many unrelated config keys and plan states.
   - `"go"` appears in 25 files, many as the program name passed to exec. `".go"` appears in 22, including non-`_test.go` support under `internal/testkit/scankit`.
   - Banning row names as literals makes the criterion "passes on the tree this task leaves" either false or dependent on a huge exempt set.
   - Fix: limit the scan to source extensions and build-config names, or to literals compared against a language or plan-language value. Leave the `none` row name out. Name `internal/testkit` in the scope or the exempt set.

3. **MEDIUM — D5, the shell guard.** The record says the pattern is "built from every row's source extensions and build-config names", but `sourceFilePattern` also covers `md|ya?ml|toml|sh|ps1`, which belong to no row. Built from rows alone, the guard would stop refusing shell edits of `.md`, `.yaml`, `.sh` and `.ps1` files. That weakens a guard with no bound stated, against D5's own "every … shell guard … result stays what it is today."
   - `fixcap.go`'s `buildConfigNames` has the same issue: `Makefile` and `gate.yaml` are not language facts.
   - Fix: the row-derived set joins a fixed set of language-neutral extensions and names.

4. **MEDIUM — D2, D5 and D7 on the `none` row.** Today `none` has `FarmLanguage: farmwire.LanguageGo`: a `none` hub's tiers run on the farm as Go. D2 gives a row either its own farm block or none. It has no field for "farm runs as another row's language."
   - Giving `none` a copy of Go's block makes it a farm language of its own. Then `farmwire.Language("none")` goes over the wire, the farm server gets toolchain and cache directories under the name `none`, and Go's data is duplicated.
   - Giving it no block sends `none` hubs local, which changes behaviour against D5 and against the D5 acceptance criterion's old-values test.
   - Fix: a row's farm block may name another row's farm language.

5. **LOW — D1, plan language aliasing.** "A row by its name or by its glyph alphabet's name" is ambiguous when one row's glyph name equals another row's name. A future `csharp` row next to `dotnet` would hit this.
   - Fix: the parser refuses a glyph name that equals another row's name, or that two rows share. Add this to D1's refusal list.

6. **LOW — Constraints, PATTERN-leaf-packages.** The record calls `internal/langtable` a leaf, but the leaf-packages background is a closed per-package list. Joining it needs a PATTERN change, which `## PATTERN changes` does not list. Otherwise drop the word "leaf" and keep the import bound in D1.

7. **LOW — the D3 acceptance criterion (extra-row test).** Consumers read the embedded table directly, so a test that adds a row needs a way to inject a table. Under PATTERN-test-only-code, that seam must be reachable from a `main` package or live in testkit. The record doesn't say which, which risks a test-only production function.

8. **LOW — D3's "only `none`/`whole` kinds needs no Go change" next to the Notes on cache directories.** The claim holds for a row with no farm block. A farm-capable row always needs code: there is no `none` toolchain kind, and the Notes require cache directory names to be `lymdirs` constants. D10's doc should say this so "one entry" isn't oversold.

**Claims tested**

| Claim | Result |
|---|---|
| D1: `gate.scoper` values unchanged, so no reinterpretation | held |
| D1: `csharp` plans still resolve | held |
| D1: alias uniqueness | broken (5) |
| D1: no new setting a hub can change | held |
| D3: one registry per concern keeps package boundaries | held |
| D3: a `none`/`whole` row needs no Go change | held, with the caveat in 8 |
| D4: counters tier-level, `farmBar` counter checks unaffected | held |
| D5: behaviour unchanged, shell guard and `fixcap` | broken (3) |
| D5: behaviour unchanged, `none` farm language | broken (4) |
| D6: the scan passes on the left tree | broken (2) |
| D7: one table on hub and farm | broken (1) |
| D8: quarry's parse refuses names other than `go`/`csharp`; extension map not exported | held |
| Constraint: `langtable` is a leaf | broken (6) |

**Extra tool calls**
- Grepped for `FarmBinary` to learn where the binary `update` sends comes from. My context had `update.go` only.
- Read the PATTERN-leaf-packages background to check whether the leaf list is closed. My context had only the index line.
- Counted files holding language literals and read the shell guard's `sourceFilePattern` line, to test D6's and D5's claims. My context had only a summary of them.
