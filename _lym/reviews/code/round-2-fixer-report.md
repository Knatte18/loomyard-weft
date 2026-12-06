---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `967cc7ef0`: `TestRunToolchainAdmission` in `internal/farmlisten/run_test.go` calls `waitState` until the listener's record names one farm, between `serveRuns` and `askLease`.
  `hub.hold` sets `h.held` before it writes the record, so the record is the signal that the hold happened.
  The Provision frame is not used, as the review advised.
  Not red-checked: the defect is a race that depends on load, and removing the wait does not fail the test deterministically.
  The package ran green in four tier0 runs through `lym gate test` after the change; three of them ran `./internal/farmlisten ./internal/farmserve` together.
- F2, commit `8ff440a30`: every hand-written `uv.lock` in `internal/farmlisten/uvlock_test.go` is gone, together with `registryPackage`, `extrasLock` and `lockWithOneWheel`.
  - New recording `testdata/uvlock/pydantic.uv.lock`, a cut of github.com/pydantic/pydantic at commit 10737eebc71a7d079cbd8f8522315c912e89a029, named in `testdata/uvlock/README.md`.
    Every non-blank line of it appears verbatim in the downloaded original, checked with a script.
    It holds the project's own `[package.optional-dependencies]` and `[package.dev-dependencies]` tables, `coverage` asked with `extra = ["toml"]`,
    and `markdown-it-py`, whose extras `linkify` and `plugins` nothing asks for.
  - The extras row `TheProjectsGroupsAndAnAskedExtraAreReachedAndAnUnaskedExtraIsNot` now runs on this recording with CPython 3.11.0, since tomli's marker `python_full_version <= '3.11'` holds on that version alone.
    It asserts the reached set and, by omission, that `linkify-it-py` and `mdit-py-plugins` are unreached.
  - Of the two pyNM rows, `APy38WheelFitsACPython312` and `APy313WheelDoesNotFitACPython312`, the review named neither source nor existing recording.
    The tree-sitter-analyzer lock holds no pyNM wheel, but the pydantic lock does: `backrefs 6.1` has `py39` to `py314` wheels.
    The extras row therefore also holds the pyNM rule, with `py39`, `py310` and `py311` fitting and `py312` to `py314` not.
    Both hand-written rows are removed, since the one row asserts both sides of the rule.
  - `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` now reads the recorded tree-sitter-analyzer lock and rewrites its wheel host to the httptest server.
    The test serves substituted bytes for `mcp-1.17.0-py3-none-any.whl` and asks `Archive` for `mcp`.
    The recorded hash stays, so the served bytes cannot match it.
    The `good` wheel is dropped: no assertion used it, and a matching hash cannot come from a recording.
  - Red-checks, each by breaking the code in `internal/farmlisten/uvlock.go`, running the test through `lym gate test --tier tier0` with a `-run` filter, and restoring the text; `git diff` on `uvlock.go` was empty afterwards:
    - `TestReachedWheels/TheProjectsGroupsAndAnAskedExtraAreReachedAndAnUnaskedExtraIsNot`, `reachedPackages` extra enqueue removed: failed, `tomli==2.2.1` missing.
    - Same row, project's optional and dev group edges removed: failed, `backrefs`, `coverage`, `email-validator` and more missing.
    - Same row, the default branch also following a registry package's optional groups: failed, `linkify-it-py` and `mdit-py-plugins` reached.
    - Same row, `pythonTagFits`' pyNM branch returning true for every tag: failed, `backrefs-6.1-py312-none-any.whl` and newer included.
    - `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks`, the SHA-256 comparison replaced by a condition that never holds: failed with `Archive() error = <nil>`.
- The comment lint ran clean after one wrap fix in `uvlock_test.go`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW: the Archive test has no wheel whose hash matches, so a defect that rejects every wheel would pass it. Disputed, `every fix worse`.

## Disputed

- fix-proposal LOW on `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks`, ground `every fix worse`.
  A wheel that passes needs a lock hash equal to the sha256 of the served bytes.
  A recorded lock holds the hash of the real wheel, so a match needs either a hand-written hash in the lock, which `PATTERN.md`'s stand-in rule and review finding F2 forbid,
  or the real wheel served from PyPI, which makes the test depend on live external state.
  Evidence: `internal/farmlisten/uvlock_test.go:133` (the lock is the recording with its host replaced) and `internal/farmlisten/uvlock_test.go:141-144`.

## Deferred

None.

## Rulings

None.
