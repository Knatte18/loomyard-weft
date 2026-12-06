verdict: fixed

## Parent changes

## Fixes

- `869fd1629` — `TestOverview_RealFilePassesCheck` failed because the `PATTERN-hub-events` entry's rule text in `PATTERN.md` had grown to 314 characters on the task branch, over the 280 cap. The commit cuts the wording to 280 characters and makes the same change to the opening line of `pattern/PATTERN-hub-events.md`. It still covers the event record and the web log, Bolt, the write lock, the choke points, failure tolerance and replay or pruning. `lym gate test --tier 2 ./internal/pattern` now passes 70 of 70.
