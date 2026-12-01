---
round: 4
focus:
  - "Look in internal/areaengine/inside_test.go, inside_linux_test.go and internal/hubregistry/area_test.go#TestAreaOff for any cgroup or status content the fake /proc trees answer that is a hand-written constant rather than a recording of the host kernel read from a testdata file. Settle whether each such line is admitted by an added decision-record entry."
  - "Look at every package under internal/ whose tests write a fake /proc tree. Settle whether exactly one stand-in serves them, shared through a kit under internal/testkit, and whether the kit imports only the standard library and testing so the kit enforcement test's denied-import list accepts it."
  - "Look at the recordings under the testdata directory that holds them and its SOURCES.md. Settle whether every recording has its own row naming the command, date and versions that produced it, and whether a host-reading test covers each recording against /proc/self/cgroup."
  - "Look at the tests of areaOff in internal/hubregistry and ScopeHoldsProcess in internal/areaengine. Settle whether removing the skip or the call each guards makes some test fail."
---
