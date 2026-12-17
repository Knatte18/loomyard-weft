# Card 1 — module-and-tier-check

**Create:**
- `lymnet/go.mod`
- `plan:lymnet/testkit/tiercheck#EnvVar` -> `const EnvVar = "LYM_TEST_TIER"`
- `plan:lymnet/testkit/tiercheck#Require` -> `func Require(t testing.TB, tier int)`
- `plan:lymnet/testkit/tiercheck#selected` -> `func selected() (low, high int, err error)`
- `plan:internal/impactset#ModuleRequireImportPath` -> `const ModuleRequireImportPath = "github.com/Knatte18/lymnet/testkit/tiercheck"`

**Edit:**
- `go.mod`
- `internal/impactset#RequiredTier`
- `internal/testkit/tiergate_test#TestRequire_FailsOnAMalformedSelection`
- `internal/testkit/tiergate_test#TestRequire_RunsOnlySelectedTiers`
- `internal/tierlint_test#TestFileFailure_FixtureSources`
- `internal/tierlint#WayForward`
- `internal/impactset#RequireImportPath`
- `cmd/lym#TestTierTags_OneTierPerTestFile`
- `cmd/lym#TestTierPurity_UntaggedTestsSpawnNothing`
- `internal/impactset#GuardTest`
- `internal/impactset#OnlyTest`
- `internal/impactset#FileTier`
- `internal/impactset#HoldsTierTest`
- `internal/loomcli#loomCLI.lintTiersCmd`
- `internal/loomshed#testTierWayForward`
- `internal/gatecli#parsedTestTiers`
- `internal/gatecli#testFileTiers`
- `docs/overview.md`

**Extends:**
- `internal/impactset/doc.go`
- `internal/tierlint/doc.go`
- `internal/gatecli/doc.go`
- `internal/gatecli/stepsdoc.go`

**Uses:**
- `internal/loomcli/doc.go`
- `internal/loomshed/doc.go`

**Intent:** Create the network module and its tier check, and make every reader of a test's tier read both checks.

`lymnet/go.mod` declares `module github.com/Knatte18/lymnet` and the `go` line of the root `go.mod`, and requires nothing yet.
The root `go.mod` requires `github.com/Knatte18/lymnet v0.0.0` and replaces it with `./lymnet`.
No `go.work` is committed.

Package `tiercheck` is `tiergate.Require`'s counterpart:
it reads the selection from `EnvVar`, one tier or an inclusive range, with an empty value selecting tier0 alone;
it skips a test outside the selection and fails one when the value does not parse, naming the variable and the value.
It calls `Helper`, `Fatal` and `Skipf` alone on its `testing.TB`, the three the recorder in `tiergate`'s tests implements.
The package comment says why the module has a check of its own, since it cannot import lym's internal packages.

`RequiredTier` accepts a call through either `RequireImportPath` or `ModuleRequireImportPath`,
under whatever name the file imports the kit as, so `FileTier`, `HoldsTierTest`, the tier lint and the tier purity scan follow.
A file that imports both matches either name.
The `internal/impactset` and `internal/tierlint` package docs add that a test of the network module names its tier through `tiercheck.Require`.
The comments of `RequireImportPath`, `TestTierTags_OneTierPerTestFile` and `TestTierPurity_UntaggedTestsSpawnNothing`
name `tiercheck.Require` as the network module's form.
So does every other comment, help text, message and `docs/overview.md` line under this card
that names `tiergate.Require` as how a test names its tier.
`tierlint.WayForward`, which closes every tier finding, adds that such a test opens with `tiercheck.Require` instead;
the per-file lines keep their text, and the one test that reads the constant reads it by name.

Tests, all `tier0`, adding under 1 second to one `tier0` run:
both `tiergate` tests of `Require` run every row against `tiergate.Require` and `tiercheck.Require`,
with `t.Setenv(tiergate.EnvVar, …)` driving both, and assert that `tiercheck.EnvVar` equals `tiergate.EnvVar`.
`TestFileFailure_FixtureSources` gains a row whose file opens its test with `tiercheck.Require` and passes,
and one whose `tiercheck` import has another module path and fails.

**ImpactSummary:** Every tier reader goes through RequiredTier and now accepts a second import path; lym's own test files read as before.
