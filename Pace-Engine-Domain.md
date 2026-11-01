The Pace Timing Engine is a service domain. It schedules the monitoring (sensing) and pace delivery activity in an
[[Organ]] relative to the most recent [[Event]] experienced in that Organ.

Each time an Intrinsic or Pace Event occurs, the Pace Timing Engine resets the [[Active Phase]], terminating all running
schedules and starting those called for by the newly occurring Event. Within the Active Phase, [[Task Timeline]]s open
and close [[Task Window]]s that invoke [[Client Task]]s, and [[Pace Timeout Period]]s wait for Intrinsic Events,
requesting delivery of a [[Pace Event]] if one fails to arrive in time.

The Pace Timing Engine is deliberately ignorant of application specific concerns. A client domain may record a history
of activity and establish timing parameters based on that history. Those calculations may affect durations currently
active in the Pace Timing Engine, but they are handled entirely by the client domain. The Pace Timing Engine is
concerned only with the resulting durations. Likewise, it doesn't care what happens after a Pace Event is requested.
Actually delivering the stimulation is the business of the client.

While the myocardium is the inspiration, there is no reason why the Pace Timing Engine cannot pace some other part of the
body.

See the [[Pace Timing Engine Class Model]].
