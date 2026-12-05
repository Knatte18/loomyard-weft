---
round: 2
exclude_lenses: []
focus:
  - "D3 and D6: a `results: junit` pytest tier is either kept local by the farm bar or its JUnit file returns from the farm run; check the chosen route against `internal/gatecli/farmroute.go` (vstest tier with a results file kept local) and `internal/gatecli/tierrun.go` (results directory made on this machine), and that the farm acceptance criterion matches it."
  - "D4 red-first: settle which exit codes pytest gives a collection error and a conftest import failure, which files the base checkout keeps (source module versus test helper, non-.py data, pytest settings files), and whether the checkout's shared build runs; check against `internal/gatecli/run.go` (request root and `shared_build` build) and `internal/gatecli/redfirstdotnet.go`."
  - "D6 and D7: settle where the listener resolves its python toolchain (`internal/gatecli/farm.go` anchor path at start), the per-language program seam, and the lock-package and wheel-tag filter, including markers, abi3 and sdist-only packages."
  - "Constraints: every uv and venv fact the record rests on states its observed result or documentation sentence."
---

Round 1 found five BLOCKING and six MEDIUM design findings; every lens ran and none is settled, so none is excluded.
