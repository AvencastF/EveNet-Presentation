---
layout: model
part: 2
clicks: 2
transition: fade
---

# Two heads that generate

::subtitle::

Diffusion decoders: a distribution of consistent answers, not one guess

::stage::

<EveNetHeads mode="generative" :step="$clicks" />

<!--
The generative heads answer the second question.

[click] Self-supervised generation: we hide part of the event with noise and train the model to recover it. No labels needed, so this scales to very large samples. It is also how the model learns what background looks like, from data.

[click] Supervised generation is for the invisible particles. We start from noise in place of, say, two neutrinos, and denoise them conditioned on everything observed, trained on simulation truth.

The key point: for an under-constrained event there is no single right answer. Each sample is one consistent answer, many samples give the posterior. Because it is learned, it has to be tested, and we will.
-->
