# Ship lym's agent tenter policy and test it against tenter's test data

tenter's escape tests run against a copy of lym's agent grants, `cli/testdata/lym-agent/grants.yaml` in the tenter repository.
lym held no policy of its own, so a change to the policy an operator runs lym under could not be told from a drift in that copy.
tenter's tests could then prove a policy lym does not ship.

This change tracks lym's agent policy in the repository and fails a test when it differs from tenter's copy.

## What changes

- `internal/tenting/agentpolicy/grants.yaml` is new.
  It is the policy for an agent session in a hub: placeholders, path grants, `read_only` entries, `env` and the proxy `network` section.
  The operator copies it into `_tenter/` in the hub's Bolt checkout and approves it with `lym tenter approve`.
  Its header comment lists what a session can still reach beyond what each grant says.
- `TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting/agentpolicy_test.go` parses the shipped file and tenter's `cli/testdata/lym-agent/grants.yaml` with `tenter.ParsePolicy`, and fails when the two policies differ.
  Comments and layout do not count.
  It finds tenter's file through `go list -m -f {{.Dir}} github.com/Knatte18/tenter`, so it reads the tenter version `go.mod` requires from the module cache.
  On a difference it reports each differing section (`required`, `placeholders`, `grants`, `read_only`, `env`, `network`) as indented JSON of both sides.
  A change to the shipped policy then goes with the same change in tenter's copy.
- `internal/tenting/export_test.go` exports `GrantsFileName` for the test.
- The package comment of `internal/tenting` and `docs/overview.md` name the shipped policy.
- `docs/tenter-network.md` now says to merge the network block's `env` and `network` entries into the shipped policy once it is in `_tenter/`, and to skip the block's `placeholders` key, since the shipped policy declares `account_dir`.

## Design decisions

- lym ships the policy as a template and writes nothing into `_tenter/`.
  Only the operator writes that directory, so a writer would cross that rule.
  Shipping the file is the only way tenter's escape tests can prove something about lym.
- The comparison is semantic, over the parsed `tenter.Policy`, so a comment edit or a reordered key does not fail it.
  The whole-policy `reflect.DeepEqual` decides, and the section list only names where the policies differ.

## To check

- `go test` for `internal/tenting` was not run by hand here.
  It needs the tenter module in the module cache at the version `go.mod` requires, else it fails with the hint `go mod download github.com/Knatte18/tenter`.
- The test's section list in `internal/tenting/agentpolicy_test.go` is hand-listed.
  A field added to `tenter.Policy` is still caught by the whole-policy comparison, but the failure then reports only that a field the list does not name differs, until the list gets the new section.
  Whether to derive the list instead is open.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
