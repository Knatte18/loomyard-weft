---
round: 3
entries:
  - key: hand-written-proc-fixtures-no-recording
    status: closed
    finding: F23
    reason: "9772056c3 copies the operator's cgroup recordings byte for byte into internal/testkit/prockit/testdata (cmp clean), lists them in SOURCES.md, drops every cgroupOf* constant and v1-only row from inside_test.go, and reads them through prockit.Recording; the hubregistry line is the recorded cgroup-hubregistry-pane-scope.txt."
  - key: hubregistry-second-proc-stand-in
    status: closed
    finding: F24
    reason: "9772056c3 and ec1874138 add internal/testkit/prockit (package doc, stdlib-only imports, WriteEntry, embedded Recording); areaengine and hubregistry's TestAreaOff use it, no other package writes a fake proc tree, and go vet of the three packages is clean."
---
