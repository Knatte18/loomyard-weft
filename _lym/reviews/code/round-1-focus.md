---
round: 1
focus:
  - "internal/importimpact (derive.go, closure.go, reader.go) against the removed pythonimpact derive.go and narrow.go: are Python's derivations unchanged, including whole fallbacks, deleted and renamed-away paths, path drops, skipped directories, files selecting all tests below, test file selection and the order of these checks?"
  - "importimpact.Reader and its split with pythonimpact: does the interface carry every language fact D8 lists, and does any Python-specific rule or file-name literal remain in the shared core in a way a second language's reader could not override?"
  - "internal/gatecli redfirstpython.go and pythonscope.go: does reading the reader's TestSide and passing the hub's row preserve red-first and scope behaviour, including when the configured row is not the shipped python row?"
  - "The goal asks for importimpact in the literal scan's exempt set and for the PATTERN-language-table background to gain counterKinds and the import-closure packages: compare both with what the diff and internal/langtable/literalscan_enforcement_test.go carry, and judge the change description's reason for any difference."
  - "internal/farmlisten/node.go: root derivation, shim and system-root detection, layout check and error causes against D12, across real installs such as nvm, fnm, Volta, asdf, mise and symlinked /usr or /usr/local paths."
  - "Sending and locating the node-dist toolchain: do the kept entries and symlink handling give a farm a working bin/node, bin/npm and bin/npx as D12 describes, given that npm-cli.js resolves its imports relative to its own path and the change description names this as unverified?"
  - "The new node-dist entries in both toolchain registries: does each method honour its interface contract and match its doc comment, such as dependencyProgram, and do farmserve's locating by program_path and version_pattern and every shared caller handle a kind with no cache, home directory or row yet?"
  - "Tests and docs: does node_test.go meet the D12 acceptance criterion (provision, kept files only, local for a root without npm's package and for /usr), do the new tests satisfy the rubric's test economy, and do the docs and change description claims match the diff?"
---

Seed focus for round 1, drawn from the amended entry, the commit messages, the diff stat and part of the diff.
