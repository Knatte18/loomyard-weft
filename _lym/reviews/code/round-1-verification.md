---
round: 1
entries:
  - key: wsl-ram-root-stuck-at-least-size
    status: closed
    finding: F1
    reason: "d2fe17e97: step 1 in windowssetup.go sets WSL memory to the larger of {wslgb} and the host memory less windowsReserveMB, raising a lower or missing setting; rem lines, gate-farm.md, the ram-root Long text and the test are updated."
  - key: meminfo-path-literal-in-windows-script
    status: closed
    finding: F2
    reason: "d2fe17e97: step 3 reads {meminfo}, rendered from netdirs.MemInfoFile, and the test lists the placeholder; the second read added by d8d807fdf uses {meminfo} too."
---
