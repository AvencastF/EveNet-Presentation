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
Five heads on one backbone. First, three that read the event, the three questions every analysis asks.

[click] Classification: which process produced this event? Signal or background.

[click] Assignment: given a decay chain, here a top quark to a b quark and a W, which reconstructed object is which decay product? The classic combinatorics problem, like jet pairing in HH to 4b.

[click] Segmentation: with no decay chain specified, which resonances are there, and which objects belong to each?

[click] Then two heads that generate, both diffusion decoders. Self-supervised generation: we hide part of the event with noise and the model recovers it. No labels, so it scales; it is also how the model learns what background looks like, from data.

[click] Supervised generation is for the invisible particles: start from noise in place of, say, two neutrinos, and denoise conditioned on everything observed, trained on simulation truth. For an under-constrained event there is no single right answer: each sample is one consistent answer, and many samples give the posterior.
-->
