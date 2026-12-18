```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens, covering F1's set of host-capability skip sites and F2's doc set.

**Sets unchecked:** F3 (decision-class, not the fixer's) and F4 (a single site). I checked F1 and F2.

**Findings**

1. LOW — `internal/gatecli/counters.go` `missingCapabilitySkip` still leaves some host-property skips unmatched.
   - `internal/proc/memorycap_linux_test.go:314` skips with "this kernel does not list a process's children in /proc".
   - `lymnet/farmserve/provision_integration_linux_test.go:87` skips with "this host keeps no dpkg status at %s".
   - Symlink skips are also host properties: `internal/landingshed/finalize_integration_test.go:481`, `internal/cliwire/cliwire_test.go:341` and `:397`, `internal/standalonestate/standalonestate_test.go:341`, `internal/standalonegeom/reedgeom_symlink_test.go:38`.
   - F1 named no phrase for these, so the fix follows the review.
   - On a farm peer lacking one of these, the test stays skipped with no local rerun, the same gap F1 set out to close.
   - I did not check whether `/proc` children listing or symlinks are ever missing on a farm peer.

2. No finding on the other sites. These all match the new alternatives or the earlier ones:
   - `internal/creelengine/peer_netns_linux_test.go:28`
   - `lymnet/farmlisten/tentpeer_linux_test.go:102`
   - `internal/shuttleengine/claudeengine/resume_linux_test.go:32`
   - `internal/proc/memorycap_linux_test.go:178`
   - `internal/gatecli/tierrun_memorycap_linux_test.go:98`
   - `internal/proc/processscope_state_linux_test.go:77` and `:126`
   - the "no systemd user manager" skips
   - `lymnet/farmserve/serve_test.go:819` ("does not resolve on this machine")
   - the Landlock skip at `internal/creelcli/smoke_broker_test.go:263`

3. No finding on the docs set. The only non-test files that name these skip reasons are `counters.go`, `farmdoc.go` and `docs/gate-farm.md`, all three updated. The other hits only mention uv-managed CPython or the approval store in unrelated contexts.

**Throwaway repositories created:** none.

**Tool calls**
1. grep over `_test.go` files for `t.Skip`/`t.Skipf` with host-property wording. My context did not hold the repo's skip sites beyond those the review named.
2. grep over non-test `.md` and `.go` files for the matched phrases, to find doc twins. My context did not hold the other files that name them.
