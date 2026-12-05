---
name: review-progress
description: "Look back over an exercise or the last few weeks."
---

1. Agree what to look at: one exercise, or a period such as the last four weeks.
2. For one exercise, call get_history with exercise (its name or id), and from and to (YYYY-MM-DD) if a period was asked for. Each row is one session: the best set, the number of sets and the volume.
3. For a period, call get_history with from and to. Sessions come newest first with each exercise's sets.
4. If resolved shows how none, the name matched nothing in the library. Call get_library, find the right name with the person, and ask again.
5. Rows marked totals_only are daily totals imported from another app: the day's best set and totals, not every set. Say so when comparing them with logged sessions.
6. Describe the trend with the numbers the tool returned, in the person's unit: best set over time, volume and how often they trained. Never fill a gap with an estimate.
7. If truncated is true, there is more: ask for a shorter period or a lower limit.
8. No medical advice. For pain or an injury, suggest they speak to a GP or physio.
