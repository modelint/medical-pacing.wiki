A period of time during which a task of some sort is active.

We initiate the activity relative to the
occurrence of an [[Event]] OR relative to the completion of a preceding task.

If a Task Window is the first in its timeline, it is initiated when its [[Task Timeline]] is activated. When initiated a Task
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

