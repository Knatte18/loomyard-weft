```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines they touch.

**List: change → affected set → covered?**

| Change | Set found | Covered? |
|---|---|---|
| Move into `internal/gaterun` | `gatecli` callers and tests, `unboundedWaitFiles`, daemon-wakeups list, `gatecli` and `gaterun` package docs | Yes. The only other old-name hits are historical research and inventory docs and unrelated same-named functions. |
| Move into `internal/gaterun` | `docs/overview.md` package tree | No (F4) |
| New packages `farmwire`, `farmserve`, `farmlisten`; program `cmd/lymfarm` | daemon-wakeups list, test-only allowlist, `PATTERN-cli-cobra` | Yes |
| Same new packages and program | `docs/overview.md` tree | No (F4) |
| Stored pairing format and its sole parser | `PATTERN-sole-parsers` list | No (F1) |
| Farm token file format | its two readers | No, they disagree (F3) |
| Farm path constants and the `wsl` command line | every spelling of them | No (F2, F6) |
| `gate.farm.enabled` and `gate.farm.listen` | template, `ConfigSpec`, decode, configreg test (gate is hub-wide, so no local-denied row is needed), `gateslot` doc, overview machine-key examples | Yes |
| `lym gate farm`, `listen`, `pair` | `gatecli` doc, `Long` texts, overview gate section | `pair` is missing from overview (F5) |
| `farm` object in `lym gate status` | `statusCmd` `Long`, `gatecli` doc, existing envelope readers (they read named fields only) | Yes |
| `RoleFarmListener` | `runproc` docs, spared list, its test; no other role enumeration found | Yes |
| Deploy installs `lymfarm` | deploy scripts, which delegate to `tools/deploy`; its tests and package comment | Yes, except `docs/sandbox-howto.md` (F7) |
| `lymbin` farm functions | package comment, testkit doc (defers to the package doc), enforcement test | Yes |
| `PATTERN-test-isolation`'s new "only through `StartFarm`" sentence | the tests that start a server | No (F8) |
| Declared PATTERN changes | `PATTERN.md`, both background files | Both landed |
| Commit messages | no trailers to judge | n/a |
| Stencils | none changed | n/a |

**Findings**

- **F1. BLOCKING, design.** `pattern/PATTERN-sole-parsers.md` ("Formats and their sole parsers").
  - The diff adds an on-disk format, the farm's stored `pairings/<hub>.json`, with `DecodePairing` as its declared sole parser, but does not add it to the list.
  - The entry says "A format another task adds joins this list with its sole parser."
  - Evidence: `internal/farmwire/pairing.go:29-31`, `internal/farmwire/doc.go` ("DecodePairing is the one parser of a stored pairing"), `internal/farmserve/pairings.go:233-260` (diff-piece numbering), and the background file as read.

- **F2. BLOCKING, design.** `internal/farmserve/serve.go:129` (`runningError`).
  - It spells `wsl -d Ubuntu -u root --` as a literal, while `internal/gatecli/pair.go:50-53` declares the same command line as `wslProgram` and `wslAsRoot`.
  - A distro change would leave the refusal's `kill` step stale. This breaks `PATTERN-code-conventions` "Named constants": declared once, never a repeated literal.

- **F3. MEDIUM, design.** `internal/gatecli/farm.go:109-110`.
  - The farm token file has two readers with different rules. `listen` accepts any non-empty hex, so a truncated file such as `11` serves the farm under a 1-byte token.
  - `ensureFarmToken` (`internal/gatecli/pair.go:204-205`) refuses anything but 32 bytes.

- **F4. LOW, consistency.** `docs/overview.md:313` and the package tree around it.
  - The tree has no entry for `internal/farmwire`, `internal/farmserve`, `internal/farmlisten` or `cmd/lymfarm`.
  - The new `internal/gaterun` entry names only "the tied child shell and low-priority commands". The package also holds the CPU watchdog, memory guard, process cap, cap lines, prebuilt `lym` and stray-file check (`internal/gaterun/doc.go`).

- **F5. LOW, consistency.** `docs/overview.md:1008`.
  - The gate section describes `lym gate farm listen` but never names `lym gate farm pair`, the operator-facing farm verb.

- **F6. BLOCKING, consistency.** `internal/gatecli/pair_integration_linux_test.go:98,104,206`.
  - The test spells `"start-hub"`, `"lymfarm.pid"` and `"lymfarm-bin"` although `lymdirs` declares `FarmStartScriptPrefix`, `FarmServerPidName` and `FarmServerBinDirName`. This breaks "Named constants", and card 1's "no other package spells one".
  - If the pid file is renamed, line 104's "no server started" check passes without checking anything.

- **F7. NIT, consistency.** `docs/sandbox-howto.md:66`.
  - It says the dev deploy "Rebuilds `lym` … and installs it into … `.dev-bin`", but the deploy now also builds `lymfarm`, first.

- **F8. MEDIUM, consistency.** `PATTERN.md:60` and `pattern/PATTERN-test-isolation.md` ("A test starts a farm server only through `lymbin.StartFarm`").
  - The diff's own tests start the server in-process through `farmserve.Run`, outside any namespace (`internal/farmserve/serve_test.go:144` `storeOnly`, and the `TestRun` rows).
  - The rule as written is false on the day it lands. It either needs to be bounded to a built `lymfarm` or its start script, or the tests break it.
  - The sentence is not in the declared change text; card 12 asks for it.

**Tool calls**
1. Grep for old moved names and `gatecli` paths: stale references outside the diff were not in context.
2. Grep of `pattern/PATTERN-cli-cobra.md` for output rules: its background was not in the manifest.
3. Grep of overview, README and `internal/testkit/doc.go`: the package tree and kit sentence were not in context.
4. Grep for role consumers, `gate status` readers and configreg denied-key checks: one hop beyond the changed role, output and keys.
5. Grep for deploy docs and scripts: consumers of the deploy's new output were not in context.
6. `sed` of `PATTERN-cli-cobra.md` lines 15–45 and a look at `docs/logging-inventory.md`: needed the rule text, and whether that hit is a historical record.
