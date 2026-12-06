verdict: fixed

## Parent changes

## Fixes

- f3eed8ded fixes `TestCLIForm_EveryCommand`: the `lym gate farm pair` help text was 2074 bytes, over the 2000-byte cap.
  It drops the second mention of a reboot, which the run-again line already covers, and shortens the scheduled-task line.
  The test passes in tier2.
