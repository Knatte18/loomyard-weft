# A Go repository with a go.mod but no package yet cannot pass its Finalize gate

`gate-go-module-no-package` · Note · bug, gate, landing

## Seen

In the hub `ten` on 2026-12-26, reported by `ten:orch`; not reproduced here.
The repository had a `go.mod` and no Go file yet.
The tier command `go vet {targets}` with `./...` exited 1 with "no packages to vet", so the Finalize gate failed.
That blocks a landing that changes only docs, and every other landing until the first package exists.

`lym gate test --gate finalize --diff` did not help:
the diff held an `.svg`, which `gate.inert_paths` did not list, so the scope fell back to the whole tree.

A search of `internal` and `cmd` on `main` for the message found no code that handles it.
A project that starts from an empty repository, as a goal project may, meets this at its first landing.

## Expected

The operator's word, 2026-12-26: where a repository holds no code, there should be no gate.

- A tier whose repository holds no code of its language is skipped: its command never runs, and one line says so.
- lym sees this from the tree by itself, with no setting, so the gate runs from the first change that brings code, that change included.
- A module with packages that fails to load them must still fail.
- The same holds for each language lym gates.

Today a hub gets no gate only with `gate.tiers: {}`, the default.
That is no answer here: somebody has to remember to declare the tiers once code arrives, and until then code lands untested.

## Workaround

A `doc.go` at the repository root with only a package comment, now on `main` in `ten`.
