An Event has occurred that signals the occurrence of an Activity. The [[Active Pace Program]] defines each Pace Period that should now be actively timing the interval to some anticipated [[Intrinsic Event]].  Each of these periods is an _active pace period_.

#### Current duration
The maximum amount of time it is okay to wait for the End Event to be detected during the current time period.

**Type:** Duration

#### Next duration
When the Pace Timeout Period is next reset this will become the Current Duration. The client domain is thus able to compute and adjust the duration for each upcoming time period.

**Type:** Duration