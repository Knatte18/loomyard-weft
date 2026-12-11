---
round: 1
focus:
  - "internal/battenshed/seamchild.go writeRecord: fsx.AtomicWriteBytes makes its file through os.CreateTemp, so the record's mode moves from 0o644 to 0600. Settle whether anything reads these records as another user or relies on the mode, and whether the change description should name it."
  - "internal/battenshed/seamchild.go: AtomicWriteBytes leaves `.tmp-*` files in p.scratchDir when it is killed between CreateTemp and Rename. Settle whether any code lists, globs or cleans scratchDir and would trip on or keep such a file."
  - "internal/battenshed/seamchild_linux_test.go TestSeedChild_AFailedRecordWriteKeepsTheFilesItMadeItsOwn: settle whether the test fails on the old truncating os.WriteFile. A 4-byte limit should leave a torn written-overrides record that reads as empty. Also settle whether the second Call's Done outcome and the empty layer really prove the earlier record survived, rather than passing for another reason such as a Warn path or a fake that removes every module."
  - "Test coverage of the addedKeysRecord write: the goal names two records, and the test tears only writtenOverridesRecord. Settle whether one test of the shared writeRecord path is enough under test economy."
  - "internal/battenshed/seamchild_linux_test.go runUnderFileSizeLimit: this is the fifth copy, word for word, of a helper that already lives in sheddriver, shedarbiter, shedadapters and shedverbs tests. Settle whether the repository's rules or test-economy dimension call for it in fsizekit rather than another copy."
  - "Scope against the one-line goal: the diff also changes cmd/lym/hermeticenv_test.go, seam_enforcement_test.go (a new fsx import allowance) and testmain_test.go. Confirm each is needed by the fix or its test, and that each Why/comment follows the comment conventions."
  - "Commit message Root-Cause trailer and body: check they match the goal's description (kill mid-write, stale keys win, file never removed) and make no claim the test does not show, for example the full-disk case."
---

The diff is one commit (3bc044efe). It swaps writeRecord's MkdirAll plus os.WriteFile for fsx.AtomicWriteBytes, which still makes the parent directory, and adds a test in a file size limit child.
The decision record's Scope, Decisions and Constraints sections are empty, so the goal text is the whole answer key.
