# Changed-stencils mail to the orch lists every stencil name and wastes context

`stencil-mail-lists-all-names` · Task · enhancement, loom, stencil · draft

Depends on: [`edit-trailing-space`](design-edit-trailing-space.md), [`burler-fix-halt-no-cause`](design-burler-fix-halt-no-cause.md)

Imported from [issue #546](https://github.com/Knatte18/loomyard/issues/546).

## What was seen

After lym was updated while a long-lived beam run was in flight, the `<shortname>:LOOM` strand mailed the orch one line that names every stencil changed since the run started, more than 50 names in this case.
The line ends with "changed since the run started, so its later rows render prompts that differ from its earlier ones; inspect each with `lym stencil diff <name>`".

The mail asks for nothing and does not affect the run's work.
The full list still goes into the orch's context and into the operator's pane, where it reads as noise.
A beam that runs for weeks gets it with nearly every stencil named, since any lym update changes many of them.

## Expected

- The mail never lists all the names. One short line is enough: the run, the number of changed stencils and one command that prints the list on demand.
- Consider sending no mail at all when the changes come from a lym update alone, and only recording them on the run.

## Workaround

None; the orch ignores the mail.
