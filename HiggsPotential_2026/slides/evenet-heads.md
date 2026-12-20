---
layout: model
part: 2
clicks: 3
transition: fade
---

# Three heads that read the event

::subtitle::

Discriminative tasks: the three questions every analysis asks

::stage::

<EveNetHeads mode="deterministic" :step="$clicks" />

<!--
Three heads, three questions every analysis asks of an event.

[click] Classification: which process produced this event? Signal or background.

[click] Assignment: given a decay chain, here a top quark to a b quark and a W, which reconstructed object is which decay product? This is the classic combinatorics problem, like jet pairing in HH to 4b.

[click] Segmentation: with no decay chain specified, which resonances are there, and which objects belong to each?

Today each analysis trains these separately. Here they read one backbone: learn once, reuse.
-->
