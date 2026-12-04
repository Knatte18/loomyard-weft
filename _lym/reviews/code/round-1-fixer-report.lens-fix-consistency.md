```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1 fix agrees with its sibling comments, docs and tests.

**Findings**

- **LOW:** `internal/farmserve/provision.go`, the doc comment on `toolBelowFloor`. It says `failure` "says how the farm came to hold that tool", but neither argument does.
  - The callers pass `"still fails lym's floor after the install"` and `"fails lym's floor, and the farm has no package tool"`.
  - Each is the failure predicate after the tool's name, plus whether an install was tried or could be. Neither says where the tool came from.
  - Wording that matches: "failure is the clause that follows the tool's name there, and says that it fails the floor and what install was or could not be done."

I found no other disagreement. The `provision` comment, the `Options.AptGet` comment, the `doc.go` provisioning paragraph and the change description all state the no-package-tool floor refusal. The `-test-apt-get` line in `cmd/lymfarm/main.go` and the farm-install section of `docs/gate-farm.md` do not contradict it. The only tests asserting the old "after the install" wording are the two install-path rows, which that path still produces.

**Tool calls**

- One Bash call: read the `-test-` flag comment in `cmd/lymfarm/main.go`, the farm-install section of `docs/gate-farm.md`, searched the repo for the refusal wording and `toolBelowFloor`, and re-read the changed `doc.go` span. My context held none of the first three, and it held `doc.go` only as it was before the edit plus the edit itself.

I created no throwaway repositories.
