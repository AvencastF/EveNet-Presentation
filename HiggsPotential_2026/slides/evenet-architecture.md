---
layout: model
part: 2
clicks: 1
transition: fade
---

# <span class="evenet-wordmark">EveNet</span> architecture

<MyPaper label="Paper" j="Nat. Mach. Intell. 8 (2026) 1682" r="arXiv:2601.17126" href="https://doi.org/10.1038/s42256-026-01322-9" />

::subtitle::

One shared event representation, five task heads

::stage::

<EveNetArchitecture scene="core" :step="$clicks" />

<!--
The model as a box: a particle cloud goes in, five kinds of answers come out.

[click] Inside, shared transformer stages, a point-edge transformer, put each object in the context of the whole event. Three heads read that representation: classification, assignment and segmentation. Two more are generative: diffusion decoders.

The point is the sharing. All five tasks read the same representation, so what is learned for one helps the others.
-->
