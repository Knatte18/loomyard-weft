# Release a raddle-filed draft when the board replay lifts its park

A raddle filing holds a part under a park draft, and the board write that lifts the park releases it.
A park lift and a filing made on two machines' boards met only in the board replay, though.
The replay merged the park as a field and released nothing, so such a part stayed draft until someone released it by hand,
and the autonomy module never offered it, since it skips every draft the raddle store lists as filed.
This change makes the replay release such a part.

## What changes

- `FabricReplay.Apply` calls the new `releaseReplayedRaddleParts` after the commit's raddle store files are applied,
  so the store it reads is the one the commit leaves, a store the replay set aside excluded.
- `releaseReplayedRaddleParts` runs the park release `releaseUnparkedRaddleParts` twice against the board the replay leaves:
  once with origin's pre-replay entries as the before side, once with the commit's entries.
  The first covers a park lift made locally over a part filed on origin;
  the second covers a part filed locally under a park origin has since lifted, which origin's entries do not hold yet.
  It stamps the release of each part it releases, and only those: other entries' release stamps replay as fields, as before.
- A release counts as an applied change, so a replay that only releases still saves `board.json` and re-renders.
- `releaseUnparkedRaddleParts` now also skips a task whose after side carries a release stamp.
  A direct write never gives a draft a stamp, so its behaviour is unchanged;
  in a replay, origin's stamp on a part the commit sees unstamped keeps that part draft, as a once-released task stays.
- The Park and Replay sections of `internal/boardengine/doc.go`, and the doc comment of `Apply`, describe the replay's release.
- Two rows of `TestFabricReplay` cover each direction: a park lift in the commit over a part origin filed,
  with an unfiled parked draft beside it staying draft, and a part filed in the commit under a park origin lifted.
  The row runner now creates the directories of origin's files, so a row can hold a raddle store on origin.

## Design decisions

- The commit's side counts as a before side as well as origin's.
  Judged against origin's pre-replay entries alone, a part the commit files under a park origin has already lifted is new to origin,
  so no park lift would be seen and it would stay draft.
- While the raddle store cannot be read, the replay releases nothing and logs a warning instead of failing.
  A direct write refuses such a park lift, but a replay that fails would block every later pull and push of the board;
  the part then stays draft, as it did before this change.
- The release stamp uses the wall clock, as the replay's render does, since the replay has no injected clock.
- A part of a beam-shape filing still stays draft while its project is no beam, through the rule the direct write already applies.

## Merge danger

**Door:** one-way
**Blast radius:** board
