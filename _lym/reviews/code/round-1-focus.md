---
round: 1
focus:
  - "internal/planparser/csharpseed.go `CardCSharpSeeds`: the diff drops the `plan == nil` guard and calls `plan.kind()` on the receiver. Settle whether `Plan.Row`/`Languages` tolerate a nil `*Plan`, and whether any caller can pass nil."
  - "internal/gatecli/scopekind.go `deriveDotnetScope`: the unseeded branch returns `scope{form: call.form, whole: true}` without going through `dotnetScope`. Settle whether skipping it drops behaviour a whole dotnet scope normally carries, such as the green-record handling, `--main-packages`, or the unreached-project stderr lines."
  - "The unseeded fallback prints through `printLine(call.request.stderr, ...)` while the new integration test asserts on `g.stdout`. Settle which stream the line really reaches, and whether the test checks the path it claims."
  - "Whether a csharp plan whose cards yield an empty seed list still reaches `dotnetScope` as before, and whether `seeded` true with no seeds keeps the old behaviour."
  - "internal/planparser/csharpseed_test.go and scopes_integration_test.go: whether the added cases (go plan, no-language plan, go card plan on a dotnet hub) duplicate coverage or fit the test-economy rule."
  - "Doc comments in doc.go, scopekind.go and csharpseed.go: whether each claim matches the diff, and whether `planparser/doc.go` and the langtable or spec docs that describe seeds or plan kinds need the same update."
  - "Commit message claims against the diff, including the statement that a dotnet --card scope runs whole when the plan kind seeds nothing."
---

Single-commit range. The change is small and centres on the nil-plan guard, the early whole-scope return that bypasses `dotnetScope`, and the stream the fallback line is printed to.
