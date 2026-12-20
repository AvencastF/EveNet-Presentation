---
layout: model
class: tree
part: 1
clicks: 3
---

# Foundation models on HEP data, 2024 to 2026

::subtitle::

One leaf per paper, rings are years, hollow leaves are studies. Sources: <a href="https://iml-wg.github.io/HEPML-LivingReview/#foundation-models-llms-agents" target="_blank" rel="noopener noreferrer">HEP ML Living Review</a> and arXiv, to December 2026

::stage::

<div class="tree-canvas">
  <FMGrowthTree :leaves="fmLeaves" :step="$clicks" />
</div>

::message::

Jet models came first and are the most tested; in 2026 the growth is in **raw-detector** and **whole-event** models

<script setup>
import { fmLeaves } from '../data/hepFmLeaves.js'
</script>

<style>
.tree-canvas { position:absolute; inset:0 -20px; }
:global(.tree .subtitle a) { color:var(--blue); text-decoration:none; border-bottom:1px solid color-mix(in srgb, var(--blue) 40%, transparent); }
</style>

<!--
This is the field as a tree: 67 papers, each leaf one paper at its arXiv date. The trunk is the common idea, pretraining once on physics data; the rings are years, 2024 inside, 2026 outside; the four boughs are what the model sees. Sources: the HEP ML Living Review, which stops around June 2026, and arXiv searches to December. General vision-language models fine-tuned on detector images are left out; hollow leaves are studies about foundation models, such as scaling laws, rather than new models.

[click] 2024: almost all jet models. OmniJet-alpha, OmniLearn, masked particle modelling, RS3L, Sophon; on the event side PECM and Bumblebee.

[click] 2025: the jet branch keeps growing, JEPA-style and renormalisation-group-inspired pretraining; the detector branch starts: FM4NPP for TPC hits, CaloDiT-2 for calorimeters, Panda for liquid argon.

[click] 2026: the outer ring is the densest. Eleven new raw-detector models: calorimeters, DIRC, neutrino telescopes, full-event tracking with AlphaHits. Ten new event-level models: EveNet, OmniX, event tokenisation on ATLAS events, BESIII event models, a trigger-level model. And the first transfers out of HEP, to cosmology, molecules and neutrino physics. Jet studies have turned to scaling laws.

[click] The event branch is where analyses live, and it is the youngest; this is where EveNet sits, and what the second half is about.
-->
