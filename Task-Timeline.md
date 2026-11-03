Sensing and interval computation algorithms must be triggered at specific times relative to the arrival of [[Organ]]
[[Event]]s. In some cases hardware features such as blanking must be triggered relative to the detection of [[Intrinsic Event]]s.

In some cases an algorithm runs until it has completed its objective (perhaps it is trying to detect a future Event) at
which point it informs us that it has terminated. If time runs out, we must tell the algorithm to terminate.

**Key letter:** `TLINE`

### Identifiers
1. ID + Program + Region + Event

### Attributes

#### ID
A numbered ID such as `TLINE1`, `TLINE2`, ...

**Type:** Timeline ID -> Nominal
