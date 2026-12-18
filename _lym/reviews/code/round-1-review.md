---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/testkit/lymbin/lymbin.go:81
    summary: compile's new comment puts the host difference in what gets counted, but a host whose module root is not in a git checkout makes no stamping build and starts no git at all
    fix: "In the doc comment of compile in internal/testkit/lymbin/lymbin.go, replace the line `// a stamping build runs git in the module root, which a host whose tree is a git checkout counts and another does not.` with two lines: `// by default a build whose module root lies in a git checkout stamps VCS information and starts git to read it,` and `// and a build from any other root starts none, so the build's cost would differ by host.` Keep the line before it, which names the -buildvcs=false flag, as it is."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:7
    summary: the change description says the starts went uncounted on the other host, which contradicts its own line 13 and the record's ruling that go stamped nothing there
    fix: "In _lym/landing/summary.md, replace the line `So the same package cost 20 processes and 12 git calls on a host whose test tree is a git checkout, against 8 and 0 on a host where the starts went uncounted.` with `So the same package cost 20 processes and 12 git calls on a host whose test tree is a git checkout, against 8 and 0 on a host whose build stamped nothing and started no git.`"
---

### [LOW] compile's comment misstates why the cost differs by host

**Location:** `internal/testkit/lymbin/lymbin.go:81`

**Issue:** The added sentence reads "a stamping build runs git in the module root, which a host whose tree is a git checkout counts and another does not."
It says a stamping build runs on both hosts and only the counting differs.
With the default `-buildvcs=auto`, go stamps only when the module root lies in a version-controlled checkout; elsewhere it stamps nothing and starts no git.
The record's ruling says the same: Neve's tree "is not one go stamps from".
The package-doc sentence at line 8 is accurate and needs no change.

### [LOW] Change description says the git starts went uncounted on the other host

**Location:** `_lym/landing/summary.md:7`

**Issue:** Line 7 says the other host's lower count came from starts that "went uncounted".
Line 13 of the same file says "elsewhere go stamps nothing either way", and the decision record's ruling says Neve's tree is not one go stamps from.
So no starts happened there to go uncounted, and line 7 claims something the diff and the record do not support.

## Focus verdicts

- Consumers of `Build`, `BuildInto` and `BuildWithLDFlags`: no test depends on a lymbin-compiled lym carrying a VCS identity.
  `hubreconcile`'s stamp, `configengine`'s newer-build check and `lymrelease.RunProbe` already ran on unstamped builds on hosts that do not stamp.
  `gatecli`'s `prebuiltCarriesTheCallersIdentity` reads the gate's prebuilt binary, not a lymbin compile.
  Not a defect.
- Same cost on every host: all three builds in lymbin's tests go through `compile`, and all three now pass `-buildvcs=false`.
  The prebuilt builds in `internal/gaterun/prebuild.go` and `cmd/testtiming/prebuild.go` run outside the test binary, so costkit does not count them in the package's cost.
  The package-doc claim holds.
  The compile comment's account of the cause is F1.
  The commit message is accurate.
- The new build-info assertion runs only on the compiled path, because the subtest clears `PrebuiltLymEnv`.
  It catches a regression only on a host whose module root lies in a git checkout, as the record's `No test seam` ruling accepts.
  The case name states what it checks.
  Not a defect.
- Added comment sentences: the package-doc sentence is accurate. The compile sentence is F1.

## Rejected

- Baseline not lowered in the diff: the baseline lives in `_bolt/.lym/gate/package-baselines.json`, outside the repository, and it holds a `raise` entry for this slug that resets the earlier raise. The committed diff cannot carry it.
- `cmd/testtiming/prebuild.go` still builds with the default VCS setting: that build runs outside the test binary's costkit count, and the record's ruling limits the fix to lymbin's build.
