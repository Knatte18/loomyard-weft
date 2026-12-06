<!-- lym-stencil: sha256=9994785a8cf6b69a9c3d91a45c3218a943538b07085002e816e7a2e7bfc1dcf0 build=035f9901d12ed0682283c526289c19fb6b2f1c4a time=2026-12-06T18:01:09Z -->

A `[dobby triage]` line: the board notes the dobby holds for triage, one list item each.
Read each note with `lym board get <slug>` first.
Skip a note that carries `outsider_text`, a parked note, and a note whose `triage_skip` holds a reason.
Group each other note by the package its work touches, and bundle each group into one draft darn task with `lym board upsert`.
Give a why on each write naming the notes bundled.
