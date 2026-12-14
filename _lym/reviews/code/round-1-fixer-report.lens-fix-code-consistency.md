```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1/F2/F3/F5 change set against its siblings.

Findings whose set I left unchecked: none of F1, F2, F3 or F5. I did not look at F4 (held by the parent) or F6 (not changed).

- **LOW** — `checkStart` (the F3 change in `internal/shuttleengine/tenter.go`): `docs/overview.md:812-813` still gives the approval as the way forward for every start tenter refuses.
  - The text reads: "a start tenter refuses, such as one on a policy a pull changed and no one approved yet, fails the launch with `lym tenter approve` as its way forward".
  - In the prime, a launch or revival that tenter refuses now names the host shell or `shuttle.tenting` off, and no approval line.
  - The fix updated the matching sentences in the `launchWithTenter` and `checkTenterStart` doc comments, but not this one.

- **LOW** — the F3 change to the prime rule in `pattern/PATTERN-tent-git-writes.md`: its twin in `internal/shuttleengine/doc.go` was left as it was.
  - The PATTERN line now reads "refused whatever the probes find, and however tenter's check start fails".
  - `doc.go` still reads "A launch or revival in the prime is refused whatever the probes find:". This is not false, but it says nothing about the failed-check case.

The rest agrees:
- **Policy readers:** `internal/autorunfiles/agentpolicy_test.go` and `fittedAgentPolicy` in `internal/creelcli/smoke_broker_test.go` do not depend on the removed grants.
- **F5 caller:** `OutdatedAgentPolicyWayForward` has one production caller, `checkStart`.
- **Version pins:** my search of Go, Markdown and YAML files outside `docs/research` found no other tenter pin than `go.mod`.

Tool calls (no throwaway repositories created):
1. `grep` for agent-policy references: my context did not list the files that read or describe the policy.
2. `grep` for statements about code-store writes: my context held no repo-wide list of them.
3. Read `fittedAgentPolicy` and grep `docs/overview.md`: I had seen neither.
4. Read `docs/overview.md:786-817`: the grep showed only fragments.
5. `grep` for version pins and read `internal/shuttleengine/doc.go:80-104`: my context held neither.
