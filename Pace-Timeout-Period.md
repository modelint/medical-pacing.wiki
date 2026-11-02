A Pace is delivered based on a decision. A timer is set and if an intrinsic event is detected before the time runs
out, the pace event is either inhibited or delivered synchronously. If the intrinsic event is not detected, then the
pace event is delivered.

A Time Period is initiated by the arrival of either an intrinsic or a delivered event. When a Time Period times out it
generates a Delivered Event. A single Intrinsic Event is designated as the Event which interrupts the Time Period.

[[images/ptp-10.png]]

Multiple Time Periods may be running at the same time.

**Key letter:** `PTMOUT`

### Identifiers
1. Name + Program

### Attributes

#### Name
A name describing the period such as atrial-atrial or AA.

**Type:** PTP Name -> Name

#### Inhibited
Normally a Pace Timeout Period inhibits pacing when an Intrinsic Event is detected. Triggered cardiac modes, however, require that a Pace Event be delivered synchronously with a detected Intrinsic Event.

**Type:** Boolean


