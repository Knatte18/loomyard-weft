---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/testkit/lymbin/farm_linux.go#startFarmProcess
    summary: The shared start failure message tells a StartUnprivilegedFarm caller that the host must allow an unprivileged user namespace, though that start clones none.
    fix: "In startFarmProcess, keep the clause `; the test needs a host that allows an unprivileged user namespace` only when attributes.Cloneflags has syscall.CLONE_NEWUSER set; otherwise call tb.Fatalf(\"lymbin: start %v: %v\", argv, err). StartFarm's message stays exactly as it is."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: consistency
    location: internal/testkit/lymbin/lymbin.go:6
    summary: The lymbin package doc still bounds its os/exec exemption to a farm start in an unprivileged user and mount namespace, while the diff widened the same bound in pattern/PATTERN-test-isolation.md to a start as the test's own user with no capability.
    fix: "In the package doc of internal/testkit/lymbin/lymbin.go, change `and the start of a built `lymfarm` or its start script in an unprivileged user and mount namespace, ended at cleanup.` to name both starts, matching pattern/PATTERN-test-isolation.md: `and the start of a built `lymfarm` or its start script, ended at cleanup: in an unprivileged user and mount namespace, or as the test's own user with no capability.`"
    origin: lens:code-affected-set
---

### [LOW] Unprivileged farm start's failure message names a namespace it never makes

**Location:** `internal/testkit/lymbin/farm_linux.go#startFarmProcess`
**Issue:** `StartUnprivilegedFarm` passes `&syscall.SysProcAttr{Setsid: true}`, but the `tb.Fatalf` it shares with `StartFarm` says the test needs a host that allows an unprivileged user namespace.
A failed start there, such as a missing `bash`, points the reader at a cause that cannot apply.
The code-correctness and code-affected-set lenses both raised this; it is kept once.

### [LOW] lymbin's package doc keeps the narrower exemption bound

**Location:** `internal/testkit/lymbin/lymbin.go:6`
**Issue:** The diff widened the `os/exec` exemption in `pattern/PATTERN-test-isolation.md` to cover a start as the test's own user with no capability, and the `farm_linux.go` header names it too.
The package doc that states the same bound still names only the user and mount namespace start, so the two documents disagree.

## Holistic review

- `startInNamespaces` returns exactly what it returned before on the success path and on a non-refusal error.
  Only when the fallback fails too does it return the two-`%w` error.
  `probeNamespaces` wraps it under the unchanged prefix, and `startRunner`'s caller only logs it.
  No caller applies `refusesUserNamespace`, `errors.As` or text matching to the combined error.
- Scope: the parent's `No test seam` entry asks for the error that names both starts and for the probe row to stay as a passing guard.
  `StartUnprivilegedFarm`, the `PATTERN.md` and background edits, the `doc.go` line and the `StartInNamespaces` export are each forced by those two changes.
  The goal's two other points, a passing probe on septim and a test that fails before the fix, are replaced by that entry, which wins.
- `Root-Cause:` on 764762e41 names the defect the diff removes: the nested start's error was replaced by the fallback's.
  `TestStartInNamespaces`'s `AFailedFallbackNamesBothErrors` row fails against the base code, and the summary's claim that it does holds.
- Test economy: `TestStartInNamespaces` is one tier0 table test, and its rows are cheap corners of pure code.
  The no-capability probe row reaches the nested start with no capability to fall back on, which `SeptimsSetupPasses`, started through `lymbin.StartFarm`, never does.
- `StartFarm` keeps its attributes, cleanup, log line and failure text after the `startFarmProcess` refactor.
- `PATTERN.md`'s one-line entry agrees with the background file, and no changed doc or comment names the tooling that wrote the change.
- Merge danger: `two-way` holds, since the diff changes only an error message and test support, and `farm` covers what it can break.

## Rejected

- The code-tests lens noted that the no-capability probe row would fail on a host whose AppArmor policy strips capabilities from unprivileged user namespaces: such a host fails `lymbin.StartFarm`'s rows too, since they start in a user namespace from the same unconfined test binary, so the row adds no new host requirement.
