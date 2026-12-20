---
layout: forum
class: why
part: 2
clicks: 2
---

# What our Higgs analyses were asking for

::wide::

<EveNetReveal :step="$clicks" />

::message::

<span :style="{ opacity: $clicks >= 2 ? 1 : .18, transition: 'opacity .5s' }">First how it works, then <strong>four downstream tests</strong>, each against a published result</span>

<style>
:global(.why .wide) { flex:1; margin-top:6px !important; padding-top:4px !important; border-top:0 !important; display:block !important; }
</style>

<!--
Why build an event-level foundation model? Two limits we kept meeting in Higgs analyses.

From the Higgs pair search: every channel and every mass hypothesis trains its own classifier, and some have very few simulated signal events. Repeated work, and a cap on the sensitivity.

From spin and quantum-state measurements, for example in top pairs or H to WW: the neutrinos escape, so the event is under-constrained, and poor estimates blur the observable.

[click] So two questions. What can we learn once and reuse across analyses? What can we infer from incomplete observations?

[click] Our answer is EveNet: an event-level foundation model, pretrained once on simulated collisions and adapted to each analysis, published this year in Nature Machine Intelligence. First how it works, then four downstream tests.
-->
