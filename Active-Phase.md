A predefined schedule of activities must be initiated whenever an [[Intrinsic Event]] or [[Pace Event]] happens. This schedule
controls the sensing and pacing activity in the [[Organ]] until the next [[Event]] occurs. Each type of Event triggers a
specific schedule.

The Active Phase represents the period of time initiated by the arrival of the most recent Event through to the arrival
of the next. The Active Phase resets itself when an Event occurs by terminating all running [[Region Schedule]]s and
then invoking those schedules determined by the newly occurring Event.

[[images/active-phase-10.png]]

To avoid competing and contradictory schedules, only one Active Phase can exist at a time for a paced Organ.

**Key letter:** `APHASE`

### Identifiers
1. Active program
2. Initiating event

### Attributes

No non-referential attributes
