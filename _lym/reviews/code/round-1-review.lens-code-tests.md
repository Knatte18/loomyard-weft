```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which behaviours the diff adds and which tests pin them.

**Per critical behaviour, the test that pins it:**
- **New paragraph in `contracts/stencils/darn/darn-fragment-make-change.md`** (writer plans before figures only, flags its parent, files a note for the after measurement): this is static stencil prose, so the lens exempts it. No test is needed and none was added.
- **New paragraph in `contracts/stencils/darn/darn-fragment-make-change-gated.md`**: same as above. Static prose, exempt, none added.
- **New Tasks bullet in `internal/heddleengine/board-policy.md`** (an entry plans only its before figures; the after measurement is a separate note that depends on it): static policy prose, exempt, none added.

The diff touches no Go code and adds or changes no test. It changes no marker, template call or file shape that `contracts/stencils/markers_test.go`, `internal/loomcli/wiring_darn_test.go` or the darnengine/heddleengine loaders depend on. The added lines hold plain text and backticked commands only, with no `{{...}}` markers, so the existing marker and wiring tests are unaffected.

**Findings:** none.
- No critical behaviour lacks a test.
- The diff adds no narrow tests that a broad test could hold.
- The diff adds no assertions on the prose.

**Tool calls:** none.

**Throwaway repositories:** none created.
