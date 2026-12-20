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
The term is used loosely. In short: one model, pretrained once, reused for many tasks; I will make that precise on the next slide.

[click] The famous members are the large language models: ChatGPT, Claude, DeepSeek, Qwen. Their data are human language, as tokens; the output is text.

[click] A second, fast-growing family: scientific foundation models, trained on measurements and simulations of nature. AlphaFold for proteins, Aurora for weather, MACE for materials.

[click] HEP foundation models belong here. The input is detector hits, jet constituents or a whole event: unordered sets of particles, with no natural vocabulary.

[click] And agents? Not a new kind of model: a language model that plans and calls tools, which can be analysis code or a physics model. The two families are complementary.
-->
