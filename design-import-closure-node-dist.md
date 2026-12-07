# The import closure is shared in importimpact, and the node-dist toolchain kind

`import-closure-node-dist` · Task · feature, gate, farm, pattern · draft

Decision record: [Sketch](decision-import-closure-node-dist.md)

Depends on: [`counter-kind-registry`](design-counter-kind-registry.md), [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md)

Filed from the Sketch `typescript-support`.

Takes: counter-kind-registry's counterKinds and lymdirs roots; glyph-alphabet-neutral's PATTERN-language-table text.
Delivers: D8 whole: internal/importimpact (new) with the diff derivation, the drop of the row's tool_paths and inert paths, the closure from changed or seeded files, test file selection by the row's plan.test_files, the Whole fallbacks and the scan's skipped directories; the import reader interface with specifiers, resolution, forced Whole, select-all-below files and the test-side rule; internal/pythonimpact keeps Python's reader, its .pyc and pyvenv.cfg drops and ChangedTests, with python-checkout's test-side check reading the Python reader's rule; importimpact in the literal scan's exempt set; PATTERN-language-table's background gains counterKinds and the import-closure packages. D12 whole: the node-dist toolchain kind declared in langtable, its hub side in farmlisten (node --version, distribution root two levels above node, the official tarball layout check, local causes for /usr, /usr/local, a missing layout or a version manager's shim, sending bin/node, bin/npm, bin/npx and lib/node_modules/npm with their symlinks) and its server side in farmserve located by program_path and version_pattern. No row names node-dist until typescript-scope-row.
Exports: importimpact's derivation and Reader, called by pythonimpact in this part and by typescriptimpact in typescript-scope-row; the reader's test-side rule, called by gatecli redfirstpython.go in this part; node-dist's hub and server kinds, called through farmlisten's hubToolchains and farmserve's serverToolchains registries in this part.

The part changes these packages:

- internal/importimpact (about 800 changed lines)
- internal/pythonimpact (about 100 changed lines)
- internal/gatecli (about 15 changed lines)
- internal/langtable (about 25 changed lines)
- internal/farmlisten (about 250 changed lines)
- internal/farmserve (about 170 changed lines)
- pattern (about 10 changed lines)
