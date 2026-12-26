```yaml
lens: code-correctness
outcome: reported
```

Task: trace the correctness of every function, branch and error path the diff adds or changes.

## Cases run

| Function or branch | Case | Result |
|---|---|---|
| `Tier.Billed`, `Config.BillsTier` | undeclared tier3; zero `Tier`; `Unbilled` | correct |
| `decodeTier`, billed checks | `false` on tier0; `false` without `{args}`; key absent | correct |
| `hardenLiveKey`, `CheckCampaign` | tier3 absent, billed, unbilled | correct |
| `gateKeyRefusal`, `tierDeclaration` | billed and unbilled tier3 | correct |
| `OneTestCall` | absent config; billed; unbilled | correct. A declared counter is guaranteed at load, so `named` and `words` are never nil |
| `oneTestRefusal` | operator; orch; `--upto 3` with a manual tier3; `--tier 0,3` | correct |
| `refusedInProcess`, `cappedCall` | config that does not load; `--wait`; detached runner | correct. The runner reports the load error |
| Go-side verify reruns with several names | `FailedTestsCall` under a strand | correct. `internal/verifytree/verify.go:562` strips the strand name |
| The recommended call past the refusal | tier with no `{targets}`, empty diff | **wrong (1)** |
| `nextestOneTest.words` / `.named` | tier with `{targets}`, no target | **wrong (1)** |
| `nextestOneTest.named` | `-Etest(/./)` attached; tier command with its own `-E` | **wrong (2)** |
| `nextestOneTest.named` | same test path in two binaries of one crate | **wrong (5)** |
| `nextestOneTest.named` | `--run-ignored all` | **wrong (4)** |
| `pytestOneTest.named` | command with its own path and no `{targets}` | **wrong (2)** |
| `pytestOneTest.named` | `-k x`; class node | correctly refused |
| `pytestOneTest.named` | `-p no:cacheprovider` | **wrong (4)** |
| `goOneTest.named` | `-run` last with no value; two `-run`; `-skip`; `-bench`; `./...`; `^a/b$` | correct |
| `goOneTest.named` | target `all`; command with no `{targets}` | **wrong (5)** |
| `vstestOneTest.named` | trailing `--filter`; two filters; `\|`; `~`; MSBuild filter property; escaped parentheses | correct |
| `vitestOneTest.named` | target `.ts` | **wrong (5)** |
| `takeOption`, `soleTarget`, `positionalWords` | empty args; name as last word | correct |
| `RefusesRunAgentCall` | quoted value with spaces; call in prose | **wrong (3)** |

## Findings

**1. MEDIUM, design: the recommended one-test call can run no test and exit 0.**
- **Location:** `internal/gatecli/onetest.go`, `OneTestCall`, `vstestOneTest` and `nextestOneTest`; used at `darn-fragment-make-change-gated.md:22`.
- **Cause:** a call with no target takes the computed diff scope. An empty or inert-only diff gives the dotnet scoper an empty `Scope` (`internal/dotnetimpact/narrow.go:56-57`). `scopeInvocations` then returns no invocation (`internal/gatecli/tiers.go:422-423`), and the gate prints "the scope is empty, so tier3 runs no command" (`run.go:659`). A diff that selects no test class on a `shared_build` tier runs only the build (`tiers.go:418-419`).
- **Effect:** item 1 of the darn list orders exactly this run "on your base", before any edit, so the diff is empty. The issue's hub has no `{targets}`, so it cannot name a project instead.
- **Nextest:** its form names no target even when the command holds `{targets}`. The run then covers the crates the diff reaches, not `<crate>`.
- **Unaffected:** a call made after a `.cs` change that selects a test class runs whole under the filter.
- **Fix:** put `--all` in the rendered call where no target is named, or skip the diff scope for a call accepted as naming one test.

**2. MEDIUM, design: a call accepted as one test can run many, because the check misses other selectors.**
- **Location:** `internal/gatecli/onetest.go`, `nextestOneTest`, `pytestOneTest`, `takeOption`.
- **Nextest, attached form:** `takeOption` reads only `-E x` and `-E=x`. In `-E 'package(=a) & test(=b)' '-Etest(/./)'` the second word starts with a dash and is ignored. As I know nextest, several filtersets are a union, so every test runs.
- **Tier's own selector:** nothing looks at the tier's command. A nextest command with its own `-E 'test(slow)'` joins the call's filter the same way. A pytest command such as `pytest tests {args}` with no `{targets}` runs all of `tests` beside the node id.
- **Precedent:** vstest has a guard for this case at `tiers.go:200`; the other kinds have none.
- **Basis:** the runner semantics are from knowledge, not from a run.

**3. LOW, design: `RefusesRunAgentCall` rejects written calls that the real gate accepts.**
- **Location:** `internal/gatecli/cli.go:215-234`.
- **Cause:** its words come from `strings.Fields` (`internal/boardengine/outsidesteps.go`, `gateCallWords`), and quotes are stripped after that split.
- **Quoted values with spaces:** `-E 'package(=rig) & test(=x)'` becomes `package(=rig)`, `&`, `test(=x)`, so it is judged refused. So is `-t '^scores holds$'`. The nextest case is the form the refusal itself recommends.
- **Calls outside a code span:** `gateCallWords` stops at the value of `--filter`, which is not in `gateValueFlags`, so a correct vstest call is judged as having no filter.
- **Effect:** a false board warning only. No call is blocked.

**4. LOW, design: ordinary one-test calls are refused when an option's value is a separate word.**
- **Location:** `internal/gatecli/onetest.go`, `positionalWords`.
- **Cases:** nextest `--run-ignored all`, which slow `#[ignore]` tests need, and pytest `-p no:cacheprovider`.
- **Effect:** the refusal says the call "names no single test in full", which is untrue, and never says that the `=` form works.

**5. LOW, design: some accepted names are not unique.**
- **Location:** `internal/gatecli/onetest.go`, `goOneTest`, `vitestOneTest`, `nextestFullName`.
- **Go:** the target `all` passes the `...` check. A command without `{targets}` runs a same-named test in every package.
- **Vitest:** the target only needs an extension, so `.ts` or `rig.test.ts` matches several files.
- **Nextest:** `package(=x) & test(=y)` matches the same path in each test binary of the crate. No accepted form can add `binary(=…)`.
- **vstest, unverified:** the NUnit adapter may also treat an equality on a class's full name as the whole class, and the check accepts `Ns.Class`.

**Outside my lens:** `gatefix-body-card.md:36` tells a card fixer to use `FullyQualifiedName~`, which is now refused on an unbilled tier3 listed on the card key.

## Tool calls (6)

1. `scopeInvocations`, the rest of `dotnetscope.go` and `DecideFilteredShare`: what an accepted call then runs; only the callers were in context.
2. `FailedTestsCall` and every reader of `StrandNameEnv`: whether Go-side reruns count as a run agent; not in the manifest.
3. `computeScope`: the scope of a call with no target; not in the manifest.
4. `dotnetimpact` `Scope` and `DeriveDiff`, and the callers of `shareUnderTierFilter`: what an empty diff yields.
5. A search for `noTests` and the filter text in `gatecli/doc.go`: the documented behaviour of an empty scope.
6. `narrowTiersByDir`, `diffBaseGroups`, the empty-scope line, the runner's environment and `gatefix-body-card.md`: to confirm finding 1 and the detached path.

I created no throwaway repository.
