A Client Terminated Task Window will remain open until signaled by the Client Task or until the Active Phase
terminates. Note that the Client Task may leave its window open indefinitely and rely upon the resetting of the Active
Phase to close the window.

In cardiac pacing modes, for example, the alert window opens and remains open until it is reset by the Active Phase. So
either a Pace Timeout Period expires or an R or P is sensed. No signal is ever sent from the Client Task to the window
to explicitly close it.

**Key letter:** `CTWIN`

### Identifiers
1. ID

### Attributes

#### ID
The Task Window ID.

**Type:** Referential [[R8]]
