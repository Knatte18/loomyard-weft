---
round: 1
entries:
  - key: loomcli-stub-driver-waits-on-removed-color-line
    status: closed
    finding: F1
    reason: "060f81341 (comment reflowed in cad87f425) drops the read and second box from both stub drivers and rewrites their comments; the tier-2 TestIntegrationDriverBootstrap and TestSmokeDriverStrand run passes"
  - key: shellguard-rows-file-length-ratchet
    status: closed
    finding: F2
    reason: "c01f75996 moves the computed-rm pattern into internal/shellguard/computedrm.go, leaving rows.go at 1044 lines with its ratchet entry lowered from 1049 to 1044; the file-length ratchet test passes"
---
