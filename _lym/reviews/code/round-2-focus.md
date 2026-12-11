---
round: 2
focus:
  - "In internal/kwinplace/homeread.go, planMovedHomes: can the timed read tell a window the operator moved by hand from one lym put off its home, either by a placement overflowing past a full home (Overflowed in planner.go, updatePlaces recording LastDesktop only) or by Retile seating it on a later desktop (recordSeated)? Does a hand move, and a window with no home, still get the intended home, and do tests in internal/kwinplace/homeread_test.go cover these cases?"
  - "In internal/kwinplace/homeread.go, sessionWindow and the write closure of RecordMovedHomes: when the session has several clients, or a newer window takes the places entry during a read (RecordOpen writes outside the placement lock), can the read record a home from a window other than the one the entry names?"
---
