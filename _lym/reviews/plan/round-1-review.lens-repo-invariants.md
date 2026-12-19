```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over cards 1–20, covering test seams and tier tags, doc text a card falsifies, and card order.

**Per card, each invariant checked:**

- **Card 1 (root-rig)**
  - Seams: held. No field is added to a shared struct. The `//lym:seam` tests cover `internal/shuttleengine#Config` only (`internal/testkit/envkit/envkit_test.go:60`).
  - Tier: held. No test file is added, and the moved types land in support or rig files.
  - Docs: held. The root rows of `shuttle-reed.md` name `fakes_test.go` and "the other run-loop tests" (`docs/research/no-fake-other-modules/shuttle-reed.md:73-74`), so the text stays loosely true until card 9 step 6 rewrites it.
  - The pattern backgrounds name only kept test files and tests (`tenter_test.go`, `tenterreach_test.go`, `brokered_test.go`, `tentcredentials_test.go`), never a moved type.
  - Order: held, since it is first.
- **Card 2 (gate-rules)**
  - Ratchet: held. `wait.go` is at its entry (2153 lines, `cmd/lym/filelength_test.go:52`). The card lowers the entry to the exact new length, which the test requires (`filelength_test.go:85`), and its scope includes `cmd/lym`.
  - New file `gaterules_test.go` is `tier0`: held.
  - D3 scan: held. It reads only the six named files.
  - Docs: held. No behaviour changes.
- **Card 3 (turn-end-rule)**
  - Ratchet: held, After card 2. It must not grow past card 2's entry (`filelength_test.go:83`), it lowers the entry when it shrinks, and it leaves the entry unchanged at an unchanged length. The card says each of these.
  - The `tier0` file is held.
  - `doc.go:457` ("A gated run with an output file missing holds it at once.") is existing text, and the card changes no behaviour, so the card does not falsify it.
- **Card 4 (limit-rule)**
  - `accountrelaunch.go` (468 lines) is not ratchet-listed: held.
  - The `tier0` file is held, and so are the docs.
- **Cards 5–8 (flows)**
  - `flow_test.go` holds only `tier0` functions: held.
  - Order: held. Card 5 is After card 1 for `bareEngine`, and cards 6–8 are After card 5, which creates the file. Card 7 reaches card 1 through card 5.
  - Docs: held.
- **Card 9 (root-cut)**
  - Seams: held. It changes no production code, and the envkit and wire seam tests it Uses see no `Config` change.
  - Docs: held. Step 6 owns the `shuttle-reed.md` root rows. Every test a pattern background names is kept in step 3.
- **Card 10 (claude-rig)**
  - `lines_test.go` is a support file with no test function and no tier, as `pattern/PATTERN-test-speed.md:33` requires: held.
  - Its one hook-payload user, `paddedPayload`, sits in `hookcmd_integration_test.go`, which card 13 tags `!windows`. An unused test helper on Windows does not break the build.
- **Card 11 (claude-slice-rule)**
  - The new `tier0` file is held.
  - `batchingnudge.go` (523 lines) is not listed: held.
- **Card 12 (claude-prepare-flow):** the file stays `tier0`: held.
- **Card 13 (claude-hook-table)**
  - Tier: held. `hookcmd_integration_test.go` keeps only `tier1` test functions. `//go:build !windows` is the allowed platform term (`PATTERN-test-speed.md:30`, `:300`).
  - Helpers: held. Every moved helper (`requireProcessGone`, `pluginHookDeadline`, `cacheDue`, `cacheText`, `writeExecutable`) has its only users in the deleted files. `runHookCommand` is used only by `hookcmd_integration_test.go` and `statusline_integration_test.go`.
  - Registries: held. No registry in `cmd/` or `internal/` outside the package names the deleted files.
- **Card 14 (claude-cut)**
  - Order: held, After cards 10–13.
  - Docs: held. Neither engine's `doc.go` names a test or helper.
- **Card 15 (codex-rig)**
  - Tier: held. `codexengine/fixture_test.go` is a support file with no test function and no `tiergate`. A spawning helper such as `runHook` (`execkit`) is allowed there (`PATTERN-test-speed.md:161-166`).
- **Card 16 (codex-slice-rule)**
  - The new `tier0` file is held.
  - `batchingnudge.go` (582 lines) is not listed: held.
- **Card 17 (codex-sandbox-rule)**
  - `sandboxanswer_test.go` is `tier0` and `TestRunSandboxProbe` stays `tier1`: held.
  - `sandbox.go` is not listed: held.
- **Card 18 (codex-prepare-flow):** the file stays `tier0`: held.
- **Card 19 (codex-hook-table)**
  - Tier: held. `hookcmd_test.go` is all `tier1`.
  - Order: held. It is After card 15, which moves `runHook`, `writeExecutable` and `readText` out of the deleted files first.
  - The `t.Setenv` rows run serially under a non-parallel parent, and the card names that state.
- **Card 20 (codex-cut)**
  - Order: held, After the codex cards and cards 9, 13 and 14.
  - Docs: held. Step 6 owns the codex rows of `shuttle-reed.md`.

**Findings:** none. Every invariant checked holds or is carried by a listed card.

Tool calls:
1. `pattern/PATTERN-test-speed.md` tier-tag lines and `cmd/lym/filelength_test.go` ratchet logic, because the context lacked the tier-file rule and the ratchet failure modes.
2. `PATTERN-test-speed.md` lines 150–170, `codexengine/fixture_test.go` tier and spawn use, and the three `doc.go` files, because the context lacked the spawning-helper rule, the codex rig's tier, and the doc text.
3. A grep of `cmd/` and `internal/` outside the package for registries naming shuttleengine test files, to check whether the deleted files are listed anywhere.
4. A grep of `pattern/`, `PATTERN.md`, the `doc.go` files and `docs/` for moved or removed type and file names, to find doc text the cards could falsify.
5. The `pattern/` lines and `shuttle-reed.md` rows those hits named, to read the exact wording.
6. Export-for-test files and the seam tests that reference shuttleengine, for the reflective-seam check.

No throwaway repository created.
