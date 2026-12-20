---
layout: model
part: 2
clicks: 5
transition: fade
---

# Five task heads

::subtitle::

Three that read the event: classification, assignment, segmentation; two diffusion decoders that generate

::stage::

<EveNetHeads :mode="$clicks <= 3 ? 'deterministic' : 'generative'" :step="$clicks <= 3 ? $clicks : $clicks - 3" />

<!--
Five heads on one backbone. Three read the event, the questions every analysis asks.

[click] Classification: which process produced this event?

[click] Assignment: which reconstructed object is which decay product, like jet pairing in HH to 4b.

[click] Segmentation: with no decay chain given, which resonances are there, and which objects belong to each.

[click] Two heads generate, both diffusion decoders. Self-supervised generation: hide part of the event with noise and recover it. No labels, so it scales; it is also how the model learns what background looks like, from data.

[click] Supervised generation is for the invisible particles: start from noise in place of two neutrinos and denoise, conditioned on everything observed, trained on simulation truth. Each sample is one consistent answer; many samples give the posterior.
-->
