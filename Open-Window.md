When a Task Window opens, it invokes a Client Task and then waits for the task to complete or for a time to arrive
when the Client Task must be told to stop. Whereas a Task Window is simply a specification, an Open Window is an active
process. It opens, activates a Client Task, eventually closes and triggers the opening of another Task Window.

**Key letter:** `OWIN`

### Identifiers
1. Timeline ID + Program name + Region + Event + Task window ID

### Attributes

#### Timeline ID + Program name + Region + Event
The Open Window is defined inside this Task Timeline.

**Type:** Referential [[R6]]

#### Task window ID
The Task Window that is open.

**Type:** Referential [[R6]]
