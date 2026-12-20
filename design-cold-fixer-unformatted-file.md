# Card gate passes a file its cold fixer left unformatted

`cold-fixer-unformatted-file` · Note · bug, gate, webster

Imported from [issue #534](https://github.com/Knatte18/loomyard/issues/534).

**What happened.** A card gate's cold fixer edited a test file and left a short variable declaration with no space after `:=`, which `gofmt` rejects, "while the gate still passed".

**Why it is abnormal.** The gate accepts an unformatted file that lym's own fixer wrote, so it can be committed.

**What to do.** Run `gofmt` over the files a cold fixer edits, or make the card gate check formatting.

Provenance: test-cut-cli-misc/weaver-30-beam-tick-flow-a1.md
