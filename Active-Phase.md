A predefined schedule of activities must be initiated whenever an [[Intrinsic Event]] or [[Delivered Event]] happens. This schedule
controls the sensing and pacing activity in the [[Organ]] until the next [[Event]] occurs. Each type of Event triggers a
specific schedule.

The Active Phase represents the period of time initiated by the arrival of the most recent Event through to the arrival
of the next. The Active Phase resets itself when an Event occurs by terminating all running schedules and
then invoking those schedules determined by the newly occurring Event.

[[images/active-phase-10.png]]

To avoid competing and contradictory schedules, only one Active Phase can exist at a time.

**Key letter:** `APHASE`

### Identifiers
1. Organ
2. Current event

### Attributes

#### Organ
The Active Phase is occurring in this Organ.

**Type:** Referential [[R16]]

#### Current event
The Event most recently experienced in the Organ.

**Type:** Referential [[R16]]
