## Medical Pacing Case Study Wiki

So, what does an unambiguous, executable, and platform agnostic statement of a system's required behavior look like?

That's the objective of this case study.

The example system's purpose is to schedule the sensing and pacing activity of an implanted medical pacing device.
The cardiac pacemaker is the inspiration, but the models are expressed in terms of Organs, Regions and Events so that
the same timing rules could, in principle, pace some other part of the body.

This case is chosen because it is a safety critical, real-time system where the timing rules are subtle and the
consequences of an ambiguous requirement are severe. It is exactly the kind of system where precise models pay off.

### From concept to models

On real projects, natural language requirements range from fuzzy concepts in the minds of stakeholders to massive
databases of detailed, indexed, and cross-referenced statements.

But in all cases, even carefully regulated medical systems, such requirements are riddled with ambiguity,
self-contradiction, incompleteness, inconsistent levels of detail, intrusive over-specification of the implementation,
and so forth.

It doesn't take much modeling of the type I describe to expose these faults. You will see some of them surface as
open questions in the class and relationship descriptions of this wiki.

### The models are executable

You can run the models and see how they behave without writing any programming
language code. You can build, populate, debug, and run the models just like code
but at a level of abstraction suited to the real world system, not any specific implementation.

### The models are platform independent

There are no assumptions about the computing hardware, operating system,
programming language, programming paradigm, data architecture or anything specific to an implementation.

For example, a rule like `An Intrinsic Event cancels a waiting Pace Timeout Period` is a behavioral
requirement that must be implemented regardless of platform or design. Our models both specify
this rule and can drive conformance tests across platforms and platform versions.

### The modeling language

To pull off these two feats, we need a modeling language expressly designed for this purpose. Not a tool, not
a graphical notation, or a standard (though these are important!) but a language.

We're using Shlaer-Mellor in our case study because it achieves our stated goals regardless of what tooling,
notation, or standards you wrap around it.

### The models are AI ready

All of the modeled content is defined as human readable text. We build our models using a simple text editor.
From there we can use open source tools to generate diagrams in a variety of notations.
While indispensable for human evaluation, AI doesn't care about your diagrams.

Enough reading, see the wiki sidebar for the models!
