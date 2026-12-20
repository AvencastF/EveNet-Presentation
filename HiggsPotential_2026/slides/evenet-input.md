---
layout: model
part: 2
clicks: 3
transition: fade
---

# What the model sees: one collision event

::subtitle::

The input to <span class="evenet-wordmark">EveNet</span>: reconstructed objects, not detector hits

::stage::

<EventInput :step="$clicks" />

<!--
What is the input? On the left, one collision seen along the beam. After reconstruction it is a short list of physics objects: here an electron, a muon and four jets. The dashed arrow is the missing transverse momentum.

[click] Each object becomes one token: its four-momentum, its type, its charge, b-tag.

[click] The list has no order and its length changes from event to event. So an event is a point cloud, plus a few global quantities like missing energy. Every process and every final state fits this format, and that is what makes one shared model possible.

[click] This is what goes into the model.
-->
