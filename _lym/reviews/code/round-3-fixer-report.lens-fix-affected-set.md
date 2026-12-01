```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun the F23 and F24 set searches (hand-written cgroup lines, fake `/proc` writers, `testdata` references) and check the fix covers every member.

- **F23, hand-written lines:** the only `0::/` hit in Go tests is the `unifiedLine` regexp in `internal/areaengine/inside_linux_test.go:31`. No `cgroupOf*` constant, `writeProcEntry` or `areaengine/testdata` path remains in `internal/areaengine` or `internal/hubregistry`.
- **F23, other `cgroupOf` hits:** `internal/proc/memorycap_linux_test.go` has its own `cgroupOf` helper, which reads the real cgroup file and writes no fake line. It is a different boundary, outside the review's premise.
- **F24, fake `/proc` trees:** the only tests that build an `areaengine.Proc` root are `internal/areaengine/inside_test.go` and `internal/hubregistry/area_test.go:154,165`. The `area_test.go` uses go through `prockit.WriteEntry`.
- **F24, other `cgroup` writers:** `internal/proc/memorylimit_test.go:75` and `tasklimit_test.go:79` write a `cgroup` file under their own root, and `internal/gatecli/tierrun_memorycap_linux_test.go:77` does the same. They fake `proc`'s `SelfCgroupFile`, a different reader and not the `areaengine` `/proc` layout, so the review did not name them. I did not read their bodies to rule out a shared layout.

Calls made:
1. `grep` for hand-written cgroup lines, `cgroupOf`, `writeProcEntry`, and `testdata` references across `internal` and `docs`. I needed to know whether any leftover or other-package fake remained.
2. `grep` in `_test.go` files for `areaengine.Proc{`, `Seccomp_filters` and `HostProc`. I needed to know whether any other consumer of the stand-in lacked `prockit`.
