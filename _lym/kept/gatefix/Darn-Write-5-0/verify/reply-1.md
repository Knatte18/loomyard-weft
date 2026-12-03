# Gate fix reply

Fixed every comment-wrap and line-length finding in the report, across the files it lists, by rewrapping or rewriting the comments.
Only comments changed.
Committed as `29575087f` (`fix: rewrap comments broken at a fixed column or over 120 characters`).

`lym gate test --gate darn-write` ran after the edits: tier1 and the tier0 guard run both reported 0 failed.

Left unfixed: none.
