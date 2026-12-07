Fixed `internal/planglyph.TestGlyphChain_TypeScript/scope_guard/its_directory_self_glyph_covers_it`.
The test input `src/shop/#` has an empty path segment, so no alphabet parses it.
It is now `src/shop#`, the directory self glyph, with the same assertion.
No product code changed.

Nothing is left unfixed.
`lym gate test --gate darn-write` exited 0.
It reported some tests skipped for missing programs or host capabilities, such as `node` not on PATH.
