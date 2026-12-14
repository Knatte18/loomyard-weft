Fixed `TestOverview_RealFilePassesCheck`: the `PATTERN-agent-addressing` and `PATTERN-tent-exits` entries in `PATTERN.md` were over the 280-character rule text cap.
Both are reworded shorter with the same requirements.
The background files are unchanged.
Committed as `fix: keep two PATTERN entries within the rule text cap`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass, and no failure is left.
