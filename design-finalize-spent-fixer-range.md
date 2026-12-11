# Finalize: the spent halt names parent merges and later commits as fixer commits

`finalize-spent-fixer-range` · Note · bug, landing

Imported from [issue #433](https://github.com/Knatte18/loomyard/issues/433).

## What happened

Finalize halted three times with `the fixer spent every attempt of Finalize and the landing gate still fails`, each naming a `fixer commits: <baseline>..<head>` range.
The second and third entries started no fixer, yet the range had grown:

```
first halt:  fixer commits: cf7a1686472621def02b7d211cf518f38bb70ea3..9265198d3da1ee5ab433b5a3fad4df4ec95c4e27
later halts: fixer commits: cf7a1686472621def02b7d211cf518f38bb70ea3..c4b36aceed5d4bccf77d5299d86aa9037638b239
```

The new head is a merge of the parent branch, made after the first halt.

## Why it is abnormal

The range runs from the attempt record's baseline to the current HEAD (`endSpent` in `internal/landingshed/finalize.go`).
Parent merges and any commit made on the task branch after the fixer ended are therefore listed as the fixer's.
A reader reviewing "the fixer commits" reviews work the fixer never did.

## What to do

Record the head where the fixer's last turn ended and name the range up to it, or name no range on an entry that ran no fixer.

Provenance: task `gitexec-hardening`, notes `loom-halt.md`, `loom-halt-2.md`, `loom-halt-3.md`.
