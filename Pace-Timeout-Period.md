A Pace is delivered based on a decision. A timer is set and if an intrinsic event is detected before the time runs
out, the pace event is either inhibited or delivered synchronously. If the intrinsic event is not detected, then the
pace event is delivered.

A Time Period is initiated by the arrival of either an intrinsic or a delivered event. When a Time Period times out it
generates a Delivered Event. A single Intrinsic Event is designated as the Event which interrupts the Time Period.

[[images/pace-timeout-period-10.png]]

Multiple Time Periods may be running at the same time.

**Key letter:** `PTMOUT`

### Identifiers
1. ID + Program name

### Attributes

#### ID
An invented identifier.

**Type:** Invented ID

#### Program name
The Pace Timeout Period is defined in this Pace Program.

**Type:** Referential [[R14]]

#### Start event
The Event that initiates this Pace Timeout Period.

**Type:** Referential [[R13]]

#### End event
The Intrinsic Event that cancels this Pace Timeout Period.

**Type:** Referential [[R11]]

#### Pace event
The Pace Event that will be delivered if this Pace Timeout Period is inhibited and times out or if it is uninhibited and cancelled by an End Event.

**Type:** Referential [[R12]]

#### Inhibited
Normally a Pace Timeout Period inhibits pacing when an Intrinsic Event is detected. Triggered cardiac modes, however, require that a Pace Event be delivered synchronously with a detected Intrinsic Event.

**Type:** Boolean

#### Current duration
The maximum amount of time it is okay to wait for the End Event to be detected during the current time period.

**Type:** TimeInMsec

#### Next duration
When the Pace Timeout Period is next reset this will become the Current Duration. The client domain is thus able to compute and adjust the duration for each upcoming time period.

**Type:** TimeInMsec
