This is a period of time during which a task of some sort is active. We initiate the activity relative to the
arrival of an event OR relative to the completion of a preceding activity. There are three types of Operation
Intervals. An Open Interval is started and continues until we tell it to stop. A Variable Interval runs and at some
point tells us that it is complete. A Timed Interval runs until a specific time relative to the initiation of the
interval. At this point we tell it to stop.

If a Task Window is the first in its timeline, it is initiated when its Timeline is activated. When initiated a Task
Window opens and invokes its associated Task. Upon reaching some goal (depending on the Task Window type) the Task
completes or is terminated and the Task Window closes. When a Task Window closes it opens the next Task Window in its
Timeline. If there is no "next" Task Window, then nothing else happens and the Timeline terminates. The termination of a
Timeline has no effect on the Active Phase.

**Key letter:** `TWIN`

### Identifiers
1. Sequence + Timeline + Program + Region + Event

### Attributes

#### Sequence
Task Windows are numbered from 1 ascending starting at the beginning of a Timeline.

**Type:** Ordinal

