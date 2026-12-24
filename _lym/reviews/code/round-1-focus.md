---
round: 1
focus:
  - "docs/rust-hub.md, section 'Skills, lenses and rename tools': settle against the code that consumes language.skills which roles load these skills and in what order, and whether the new wording and the yaml block (which file it belongs to, how it gets set) say that accurately and agree with docs/python-hub.md and docs/typescript-hub.md."
  - "docs/rust-hub.md as a whole, plus other docs, comments, help texts and templates: does any other place still describe the rust preset as writing only gate and lenses config, or as having no Rust skills, including the preset's commit and module counts and the steps a hub without the preset follows by hand?"
  - "Tests that pin the preset rows' contents, in internal/configcli, internal/langtable and elsewhere: do they cover the Rust row's new language module, and do their names, table case names and comments still say what they check?"
  - "internal/langtable/languages.yaml, rust row: does the new language.skills entry name skills that the scribe plugin actually ships under these names, and does the amended preset comment follow the convention of the python and typescript rows?"
---
The diff is one commit over three files (docs/rust-hub.md, preset_test.go, languages.yaml). The decision record holds only a Goal with three ideas and no rulings, and there is no plan, so those three ideas are the answer key.
