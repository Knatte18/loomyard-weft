# Move the implementer key from tapestry to jacquard config

`implementer-key-to-jacquard` · Note · enhancement, config, weaver, webster, loom

## Seen

The implementer row is chosen by `tapestry.implementer` (`internal/loomengine/tapestry.yaml`, read through `internal/shedrecipe/entries_implementer.go`).
Jacquard is tapestry's rows after Discussion, so the implementer belongs to jacquard, and tapestry uses it by running jacquard's rows.
A key under `tapestry` that also governs jacquard reads wrong (operator, 2026-11-30).

## Idea

Name the key `jacquard.implementer`, read by both recipes.
The hub value set on 2026-11-30, `implementer=weaver` in the prime's `tapestry.yaml`, moves with it,
and a hub that still sets `tapestry.implementer` is either migrated or refused with a way forward naming the new key.
