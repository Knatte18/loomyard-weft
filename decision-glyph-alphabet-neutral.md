## Goal

No named glyph alphabet outside the alphabet registry and the plan kinds, and a TypeScript lens set

Takes: The record as it stands.
Delivers: D5 whole: the glyph-malformed hint names every other row whose alphabet parses the entry, read from the table; checkRenameNamespacePair runs for a plan kind whose entry says a slash-free self glyph names no path; the batcher's re-sign filter reads resignsMembers alone; ParseMintedCSharpID moves into the csharp plan kind's code, with targetdirs.go's fallback behind the plan kind and resign.go reaching it through the csharp kind; the tier0 alphabet scan in internal/planglyph over non-test Go files under internal/ and cmd/, with its exempt files listed by path. The PATTERN-language-table rule text in PATTERN.md and the alphabet scan in its background. D16 whole: internal/lenses/sets/typescript.yaml over the neutral base.
Exports: the plan kind entry's minted-id parse and slash-free-self-glyph flag, called by planparser validate.go and targetdirs.go, batcher boundary.go and planglyph resign.go in this part; the lens set typescript, picked by lenses' embedded set loader through a hub's lenses.lens_set.

## Scope

The part changes these packages:

- internal/planparser (about 130 changed lines)
- internal/batcher (about 15 changed lines)
- internal/planglyph (about 120 changed lines)
- internal/lenses (about 45 changed lines)
- pattern (about 10 changed lines)

## Decisions

### D5 — No named glyph alphabet outside the alphabet registry and the plan kinds

Every branch on a named alphabet other than Go moves behind the plan kind that owns it or `alphabetCodes`:

- the `glyph-malformed` hint names every other row whose alphabet parses the entry, read from the table, not C# alone;
- `checkRenameNamespacePair` runs for a plan kind whose entry says a slash-free self glyph names no path, today `csharp`;
- the batcher's re-sign filter reads the plan kind's `resignsMembers` alone, dropping its comparison with quarry's C# alphabet;
- `ParseMintedCSharpID` moves into the `csharp` plan kind's code.
  It has callers in `internal/planparser/targetdirs.go` and `internal/planglyph/resign.go`.
  The `targetdirs.go` fallback, which runs for every glyph-language plan, goes behind the plan kind
  as a parse of a minted id that the csharp kind supplies and other kinds lack;
  the `resign.go` callers reach it through the csharp plan kind's re-sign code.

A tier0 scan fails on a reference to one of quarry's alphabet constants other than Go's
in a non-test Go file under `internal/` or `cmd/`,
outside `internal/planglyph/alphabet.go` and the files implementing a plan kind, each exempt file listed by path in the test.
Bound: the Go alphabet constant stays unscanned, because quarry spells every path in the Go unit alphabet whatever the language,
so a Go-only branch keyed on it is caught by review, not the scan.

### D16 — A TypeScript lens set ships

`internal/lenses/sets/typescript.yaml` (new) is the TypeScript language layer over the neutral lens base,
beside the Go, C# and Python sets, picked by a hub's `lenses.lens_set` as they are.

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

## Acceptance criteria

- D5: the tier0 alphabet scan fails on a fixture reference to quarry's C# alphabet constant outside the exempt files,
  and passes on the repository.
- D16: a tier0 lenses test loads `lens_set: typescript` over the neutral base.

## PATTERN changes

- `PATTERN-language-table` — changes: Choosing behaviour by a hub's language: only `langtable`'s rows, from its one shipped file; code only behind a kind a row names, one registry per concern, each covering every kind its concern declares; no row's file-name literal or named glyph alphabet elsewhere.
