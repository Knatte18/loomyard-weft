## Goal

Plans cite TypeScript through quarry v0.6.0

Takes: quarry's v0.6.0 tag (second Open risk); the typescript row from typescript-scope-row and D4's seeding by path. The part reads quarry's changes from v0.5.0 to v0.6.0 when it bumps the pin and adapts to any it finds.
Delivers: D15 whole: go.mod and go.sum's quarry pin from v0.5.0 to v0.6.0, alphabetCodes' entry for quarry's typescript alphabet whose units are file paths and whose self glyph is the file, with no minted ids and no re-sign, the typescript row's plan.glyph_alphabet (the last D2 value), and docs/languages.md's row naming the alphabet.
Exports: alphabetCodes' typescript entry, read by planglyph's codeOf through the row's plan.glyph_alphabet in this part.

## Scope

The part changes these packages:

- internal/planglyph (about 90 changed lines)
- internal/planparser (about 40 changed lines)
- internal/langtable (about 5 changed lines)
- docs (about 5 changed lines)

## Decisions

### D15 — Plans cite TypeScript through quarry v0.6.0

`internal/planglyph/alphabet.go` gains `alphabetCodes`' entry for quarry's `typescript` alphabet,
whose units are file paths and whose self glyph is the file, as quarry's glyph doc describes;
TypeScript has no minted ids and no re-sign, as Python has none.
lym's quarry pin rises from v0.5.0 to v0.6.0, the tag quarry sets on its TypeScript alphabet after its real-checkout round trip;
v0.5.0 to quarry's `548bf08` only adds the TypeScript alphabet constant and the `unit_extension` parse reason,
with no change lym adapts to; that claim covers `548bf08` alone,
and the alphabet part reads the changes from v0.5.0 to v0.6.0 when it bumps the pin.
The pin bump, the row's `plan.glyph_alphabet` and the `alphabetCodes` entry form one part, the first filed once the tag exists,
as the entry says; the parts that need no alphabet need no tag.

### Added after Discussion (parent, 2026-12-07): Unobserved npm and vitest facts stay unpinned

Decision: Choice B for F1: the four tool facts (npm ci --offline fetching registry metadata, skipping an absent foreign-platform optional tarball, platform fields in real lock entries, vitest JUnit output for a test file that fails to load) stay unpinned until the D11, D13 and D14 tests run. The record states, for each fact, what the design does if it is false. No Node distribution is installed on this machine for the Discussion.

Rationale: Installing Node on the operator's machine is a step outside lym the motif does not need; the later tests observe the facts, and a stated fallback per fact keeps the design sound either way.

### Added after Discussion (arbiter, 2026-12-07): F1: the four npm and vitest facts stay unpinned until the D11, D13 and D14 tests run

Decision: Take review round 1's Choice B. The Discussion does not observe the four facts now; the acceptance tests of D11, D13 and D14 pin them once the parent has arranged the official Node 20+ distribution before the Weave row, as Open risks already says. The fixer states in the record, for each fact, what the design does if the fact proves false, and names the test that pins it: (1) if `npm ci --offline` over a content-only per-run cache fetches registry metadata, the D14 test fails, and npm-lock's farm side keeps TypeScript tier runs local with a cause naming the missing metadata, while D13's hub side, the row and every other decision stand; (2) if `npm ci` fails on a foreign-platform optional entry whose tarball is absent, D13 stops skipping foreign-platform optional entries and the hub sends their tarballs too, at the cost of more tarballs per lock; (3) if real lock entries carry no `os`, `cpu` or `libc` fields (pinned by D13's recorded lock), D13 skips no entry by platform and sends every entry's tarball, the same path as (2); (4) vitest's JUnit record of a test file that fails to load (pinned by D11's recording) is already covered by D10: a failing testsuite or testcase reads red by step 2, and a file vitest records neither way reads unjudged by step 3, the stated bound. Constraints names these four facts in place of its present two, each with its fallback and its pinning test.

Rationale: The record already defers these observations to its acceptance tests and leaves Node's install on this machine to the parent before the Weave row; the board entry runs this as a motif now and calls TypeScript not urgent. Choice A needs a machine-wide Node install that no run agent makes. Each fallback keeps the task inside its goal: a run kept local through a named cause is the record's existing bound pattern (D12, D13, D14), sending more tarballs changes only npm-lock's selection, and the vitest case is D10's stated bound.

## Constraints

- PATTERN-language-table: every new behaviour sits behind a kind a row names, in its concern's one registry,
  with the registry's tier0 coverage test; D3 adds the counter concern under the same rule.
- PATTERN-language-table literals: `.ts`, `package.json` and the row's other file-name facts appear in Go only in
  kind code and registry files; `internal/typescriptimpact` (new) and `internal/importimpact` (new) implement a scope kind
  and join the literal scan's exempt set as the scope kinds' packages do.
- PATTERN-gate-farm: the build's `npm ci` runs offline on the farm, inside the run, from the tree and dependencies the hub sent;
  nothing on the farm fetches from a network.
- PATTERN-lym-files: D6's directories are named only in `internal/lymdirs`.
- PATTERN-sole-parsers: `package-lock.json` gains one parser, in the npm-lock kind; its background lists it.
- PATTERN-config-layers: D3 keeps every existing `counter` and `results` value, so no reinterpretation or move ships;
  the TypeScript hub's own `gate` config is the operator's or that hub's orch's to write, never this run's.
- PATTERN-test-stand-ins: vitest JUnit files and `package-lock.json` fixtures are recordings from real vitest and npm,
  named with their tool versions in a sources file, as `internal/gatecli/testdata/junit/sources.txt` does.
- The farm machine shares the hub's architecture, since the toolchain sent from the hub runs there
  (`internal/farmlisten/uvlock.go`'s machine rule).
- npm facts no doc settles are pinned by D14's real-npm acceptance test:
  `npm ci --offline` fetches no registry metadata when every entry has its URL and integrity,
  it skips a foreign platform's optional entry whose tarball is absent,
  and it writes `node_modules/.package-lock.json`, which D2's install guard reads.

## Auto-mode assumptions

- npm with vitest is the one supported setup (D1).
- Type checking uses the existing `gate.build` step rather than a new gate extras kind (D2).
- The closure is shared (D8) rather than written again for TypeScript.
- Red-first judges TypeScript per file, not per test (D10).
- The documented build installs with scripts off, on the farm as locally (D2, D14).

## Open risks

- quarry has not tagged v0.6.0 yet (tags end at v0.5.0); D15's part waits on it.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - typescript-decorator-rename-swap (class design, severity MEDIUM, open in rounds 1)
  - typescript-dollar-identifier-rename (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D15: `alphabetCodes`' coverage test passes with the `typescript` row's alphabet,
  a glyph chain test over a TypeScript fixture resolves a class member and a file self glyph through quarry,
  and D4's planparser test seeds a `none`-kind plan on the `typescript` row from a glyph target's file.
