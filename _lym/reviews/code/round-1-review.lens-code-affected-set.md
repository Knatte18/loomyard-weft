```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I found everything the diff's changes force outside the lines it touches and checked whether the diff covers it.

**Per change, the set found and whether it is covered**
- `Deps.TenterPolicy` / `TenterPolicyDeps` (new seam field in `internal/dobbyengine/loop.go`):
  - The prime wiring at `internal/beamcli/dobbydeps.go:663` sets it, and `beamcli` sets it nowhere else. Beam dobbies leave it zero, which the nil `Fingerprint` treats as off. Covered.
  - No `//lym:seam dobbyengine#…` reflective test walks `Deps`, so no seam marker is owed. Covered.
- `State.TenterPolicy` (new `tenter_policy` key in the dobby state record):
  - Every rewrite goes through `internal/state`'s `UpdateJSON` (`internal/dobbyengine/state.go:244`). PATTERN-tolerant-records holds: an older binary keeps the key. Covered.
  - `internal/dobbyengine/doc.go` documents the key in its new tenter policy watch section. Covered.
- `tenting.ConfigDirOf` (new; `ForAgent` now uses it):
  - `lymdirs.TenterConfigDirName` is used only in `internal/tenting/tenting.go:226`, so the name lives in one constant. Covered.
- `tenting.PolicyFingerprint` (new):
  - Its one caller is `hubTenterPolicy`, and `TestPolicyFingerprint` tests it. Covered.
- `hubTenterPolicy` and its change line:
  - The approval command comes from `Confinement.ApproveLine` and the config directory from `ConfigDirOf`, the same sources `checkStart` in `internal/shuttleengine/tenter.go` uses. Covered.
  - The `[tenter]` prefix matches `noticeNotEnforced` in the same file. Covered.
  - PATTERN-config-key-names: no message or comment names the key; they say "tenting switch". Covered.
- Prime-only behaviour in the docs:
  - The `internal/beamcli/doc.go` prime paragraph is updated. Covered.
  - `internal/shuttleengine/doc.go:57-59` still holds: a policy a pull changed still stops the next launch. Covered.
  - `docs/overview.md` is **not covered**; see finding 1.
- PATTERN declared changes: the directive declares none. Nothing owed.
- Commit messages:
  - Neither commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
  - No test at the review base is loosened, so no `Loosened-Check:` is owed.
  - The handler owns whether a `Root-Cause:` trailer applies, since that turns on reading the goal as a bug fix.

**Findings**

1. **MEDIUM**, class `consistency`, location `docs/overview.md:991`.
   The overview says nothing of the prime dobby's new tenter policy watch, so three places now describe the prime dobby or tenter approval incompletely:
   - The beam section lists what only the prime's dobby does (intake at 990, build cache trim at 991) and does not list the watch.
   - The repository tree entry for `internal/dobbyengine/` (line 306) lists prime-only duties ("the prime's also starts and concludes the intake agent and trims the hub scoper's build cache") and leaves the watch out.
   - The `shuttle.tenting` paragraph (lines 756-760) presents a refused launch as the only way a policy a pull changed shows up, with no mention of the notice to the orch.

   Evidence: `docs/overview.md:306`, `docs/overview.md:756-760`, `docs/overview.md:990-991`. The package docs this diff changed do describe the watch: `internal/beamcli/doc.go:309-310` and `internal/dobbyengine/doc.go:601-610`.

Tool calls:
- Grepped for users of `TenterConfigDirName`, `//lym:seam dobbyengine#` markers, and the overview's mentions of the dobby's cache trim. My context held none of these.
- Read `docs/overview.md:985-996` (the prime dobby duty list) and grepped `internal/dobbyengine/doc.go` for what it says the state record holds. My context did not have that span or that wording.
- Grepped the `shuttleengine`, `claudecli` and `gatecli` package docs for claims about pulls and tenter approval. My context did not have their wording.

I created no throwaway repository.
