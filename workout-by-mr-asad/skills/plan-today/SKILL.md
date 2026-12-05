---
name: plan-today
description: "Plan or adjust today's session."
---

1. Call start_here. next_up is the day that is due, with each exercise's last time and the app's suggested number (nudge: load in the person's unit, reps for each set, and why).
2. If the person only wants to know what to do today, give the day's name and, for each exercise, the suggested weight and reps. Add the why sentence when it helps. Use the person's unit.
3. If they want it changed (shorter, a machine is taken, a different focus), agree the session with them. Use exercises from their library where they fit: get_library lists them with their notes.
4. Call plan_workout with a name for the session and the exercises in order. Leave weight out of each set so the app fills in its suggested number, unless the person asked for a weight. Set in_place_of_next to false only for an extra session that should leave the programme day next.
5. Tell the person in one line what is next up now. It is in the app with Undo; to take it back, call undo_change with the change_id from the result.
6. If an exercise has no last time, it is the first time: say so rather than suggesting past numbers.
