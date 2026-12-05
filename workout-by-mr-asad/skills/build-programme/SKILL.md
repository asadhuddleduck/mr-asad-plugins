---
name: build-programme
description: "Build or change the rolling programme."
---

1. Call get_library to see the exercises, the current programme and what is next up.
2. Agree the shape with the person: how many days in the cycle, the split, the exercises and rep ranges. Rest days are not listed; the days repeat in order whenever the person trains.
3. Use exercise names from the library where they fit. A name that matches nothing becomes a new exercise, so check spelling against the library first.
4. Call save_programme with the programme's name and the days in order, each with its exercises and sets (rep_min, rep_max, rir). Leave weight out so the app suggests it. Up to 14 days, 12 exercises a day and 10 sets an exercise.
5. Read the cycle back in a few lines. The old programme is kept, switched off, and undo_change with the change_id brings it back.
6. If the person wants to start from a particular day, call change_next_up with action jump and that day.
