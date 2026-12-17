```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals that the fix carried out as proposed (F1, F3–F7).

1. **MEDIUM**: `internal/shellguard/straylymdirs.go`, the `word` and `destination` patterns (F3). A move or copy out with a single-quoted source is still denied, although the doc comment says such a move or copy passes.
   - Case: `mv '<root>/_lym/x' /tmp/y`.
   - The bare alternative `(\\"|')?dir(/...)?(\\"|')?` accepts an opening `'` and may leave the closing one unconsumed. The terminator `'([[:space:];&|()<>"]|$)` then matches that closing quote plus the following space.
   - The new allow rows quote only the destination (`move_out_to_a_*_quoted_path`), so no row catches this. The old pattern denied it too, but this change rewrote the terminator to stop that class of false deny.
   - Possible fix: drop both `(\\"|')?` from the bare alternative, since the two quoted alternatives cover quoted words. A single quote closing a `-c` script is still handled by the terminator. Add an allow row with a quoted source.
   - I reasoned this from the regex and did not run it.

2. **LOW**: `internal/landingshed/straylymdirs.go`, the `top ==` comparison (F7). On a case-insensitive filesystem (Windows, default macOS), `_LYM/x` at the root is lym's own directory, and a committed `_LYM/...` path now lands. The old `EqualFold` halted it. The reviewer's premise, that it is a different directory, holds only on case-sensitive filesystems.

3. **LOW**: `destination` (F3). The redirect tail `[[:space:]]*[0-9]*[<>]` needs no space before the digits, so `cp a <root>/_lym2>log` is denied, although `_lym2` is a different directory. Requiring whitespace before a file descriptor digit (`([[:space:]]+[0-9]+)?[[:space:]]*[<>]`) avoids it.

I built no breaking case for F1, F4, F5 or F6.

Outside my lens: `cp -t /tmp <root>/_lym/x` (a copy out) is denied because the source is the last word. This predates the fix, and the new redirect tail extends it to the `... 2>/dev/null` form.

Extra tool calls:
- `grep` for `diffNames` in `internal/fabricengine`: its body was not in context, and I needed to see how the paths passed to `PathsAt` are produced.
