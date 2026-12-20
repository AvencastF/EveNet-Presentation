---
layout: forum
class: fmx
part: 1
clicks: 4
---

# What is a foundation model?

::wide::

<FMMap :step="$clicks" />

::message::

A foundation model is defined by **how it is trained and reused**, not by its data type; HEP foundation models learn from **collisions**, not from text

<style>
:global(.fmx .wide) { flex:1; display:flex; align-items:center; margin-top:4px !important; padding-top:0 !important; border-top:0 !important; }
</style>

<!--
The term is used loosely, so let me fix it. A foundation model is one large model, pretrained once on broad data, mostly without task labels, and then adapted to many tasks.

[click] The famous members are the large language models: ChatGPT, Claude, DeepSeek, Qwen. Their data are human language, cut into tokens, and the output is text.

[click] A second, fast-growing family are scientific foundation models. The data are measurements and simulations of nature, and the outputs are physical quantities: AlphaFold and ESM for proteins, Aurora for weather, MACE for materials, AstroCLIP for galaxies.

[click] HEP foundation models belong here. The input is detector hits, jet constituents or a whole event: continuous, unordered sets of particles, with no natural vocabulary.

[click] And agents? An agent is not a new kind of model. It is a language model that plans and acts: it reasons with the language model and calls tools, which can be analysis code or a physics model. So the two families are complementary.
-->
