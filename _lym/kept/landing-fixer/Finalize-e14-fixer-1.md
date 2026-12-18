verdict: fixed

## Parent changes

## Fixes

- a749febf9 — `TestCLIForm_EveryCommand`: the `lym fabric remove` Long help was 2121 bytes, past the 2000-byte cap, after the task added the idle-at-a-question clause; reworded it to about 1964 bytes, keeping every behaviour it states. The test passes in tier 2.
