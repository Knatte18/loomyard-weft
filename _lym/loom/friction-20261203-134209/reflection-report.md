# Reflection report — farm-language-seam

The one note, `loom-halt.md`, records a Darn-Write halt on a gate that did not pass.
Its trace, verify logs and gate fixer records show three distinct lym problems, each filed.

- https://github.com/Knatte18/loomyard/issues/383 — the run halted on a comment lint finding the timed-out cold fixer had fixed but not committed.
- https://github.com/Knatte18/loomyard/issues/384 — a cold fixer's passing `lym gate test` did not cover loom's comment lint, whose rejections spent gate attempts.
- https://github.com/Knatte18/loomyard/issues/385 — gate findings do not say tests ran on a farm host, so farm-only failures could not be reproduced.

Not filed: the test failures in the task's own farm code that the fixers and the resumed session mended.
