```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens over the empty-log-path change (commit 7b5795bb8).

**Affected set, per change**

1. `RenderTacklerPrompt` now fills `trace_copy`, `stderr_path`, `trace_dir` and `driver_log` as `none` when empty (`internal/sheddriver/tacklerprompt.go:74-77`).
   - Production caller `settleFresh` (`internal/sheddriver/tackler.go:252`): covered. It passes the paths through and needs no edit.
   - Input builders in batten (`internal/battencli/drive.go:492-498`, `:356`) and loom (`internal/loomcli/drivewiring.go:212-219`, `:338`): covered. Both may now pass empty paths.
   - Sources of empty values: covered.
     - `logger.TraceDir` and `logger.TraceFile` (`internal/logger/sink.go:197-218`)
     - the step loop (`internal/shedverbs/loop.go:410-412`, `internal/shedverbs/loopwait.go:890-895`)
   - `internal/shuttleparity/producers_test.go:157-168`: covered. It passes non-empty stand-ins, so its output is unchanged.
   - `TestTacklerCall_SpawnPath`: covered by the new row. No test in the search results asserts the old refusal of an empty log path.
   - Prompt body (`contracts/stencils/shed/shed-template-tackler.md:54-65`): covered. Line 65, "A path reading `none` is absent.", applies to all five paths.
   - `internal/sheddriver/doc.go:149-153`: covered. Its statement about render failures still holds.
   - `docs/overview.md`, the driver stencil and the driver guide: covered. The search hits describe the loop keys or the tackler's role, not the prompt's empty-path handling.

2. Doc comments on `TacklerPromptInput` and `RenderTacklerPrompt`: covered. Both match the code. `pathOrNone`'s own comment stays true.

3. Stencil header comment (`shed-template-tackler.md:9-14`): covered. "Each of these five" counts the report, trace copy, stderr, trace directory and driver log, which are the five that use `pathOrNone`. "Required non-empty" still describes the filled marker values. The header is stripped before the fill, so the prompt text is unchanged, and no rule of the stencil is dropped or weakened.

4. Test fixture fields `traceDir`, `driverLog`, `traceCopy` and `stderrPath`: covered. The constructor sets defaults equal to the old inline paths, and `deps()` and `settle()` both read them.

5. Rule documents: covered for the entries I hold.
   - `PATTERN-shed-driver.md:108` concerns the status envelope's `trace_dir`, which is untouched.
   - The stencil is still read through `stencilstore`.
   - The directive declares no PATTERN changes, so none are missing.

6. Commit message: covered. The `Root-Cause:` trailer names the defect that the diff fixes. There is no departure trailer and none is needed. No measurement or improvement claim is made.

**Findings**

None.

**Tool calls**

None. The inherited context held the callers, tests, stencil and doc search results. I ran no tests. I saw the pattern background files only as a truncated preview plus the search hit cited above.
