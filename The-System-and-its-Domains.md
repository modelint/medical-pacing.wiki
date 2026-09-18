### The medical pacing system domain diagram

✍🏻 _Domain diagram to be added._

We define a high level view of our entire pacing software system not as a hierarchy that breaks down box-in-box style,
but as a flat graph of interdependent subject matters called a domain diagram.

One benefit to this approach is that the domain boundaries are relatively unaffected by any platform specific
implementation. So as the software architecture and other aspects of the software and hardware design evolve or spin
off to multiple products or deployments, the domain diagram remains stable.

#### What is a domain?

A domain is a distinct subject matter with its own specialized vocabulary (information), internally consistent logic,
behavior, synchronization and computation. Linear Algebra is an example of a subject matter. It can be implemented as
one or more math libraries locally, in the cloud, wherever, but the subject matter can be defined independently of its
packaging and implementation. You would not expect any change in the implementation to change the semantics or rules of
Linear Algebra.

Any given domain may be fully, partially, or not modeled at all. A domain may be realized on single,
or multiple processors, processes, threads, or any other unit of execution.

Domains, like all Shlaer-Mellor model elements, are non-hierarchical. You cannot define a domain inside a domain.

#### Dependencies between domains

A domain that requires the capabilities of another domain is its _client_ and the domain providing those
capabilities is its _service_. We call this dependency a _bridge_ in the Shlaer-Mellor methodology.

#### Domains in this case study

+ [[Pace Timing Engine]] — a service domain that times the sensing and pacing activity in an Organ

✍🏻 _Client and other service domains to be added._
