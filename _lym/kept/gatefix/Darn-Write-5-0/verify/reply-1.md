# Fixer reply

Fixed: `PATTERN.md` past its headroom line.
The `PATTERN-test-speed` entry is condensed from 15587 to 15561 bytes, under the 15564-byte line, with the same rule.
The entry's background file already states the detail, so it is unchanged.
Committed as `fix: bring PATTERN.md back under its headroom line`.

`lym gate test --gate darn-write` then passed (tier1: 17748 passed, 0 failed, 144 skipped).
It lints no comments, and this fix changes none.

Left: nothing.
