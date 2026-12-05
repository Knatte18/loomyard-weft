---
round: 1
entries:
  - key: areaengine-missing-from-degrading-set
    status: closed
    finding: F1
    reason: "Commit 171703aad adds `internal/areaengine` to configStrictnessDegradingSet in cmd/lym/configstrictness_test.go:68 and `areaengine` to the degrading callers in PATTERN-config-layers.md:110."
  - key: tests-skip-by-design-off-linux
    status: closed
    finding: F3
    reason: "Commits 7e2f60b3e and 706fc02f7 drop every t.Skip: inside_test.go:186 continues past a row with an area file off Linux, and hubregistry/area_test.go:171 wraps the switch-on subtest in a GOOS linux check, each with a reason comment."
---
