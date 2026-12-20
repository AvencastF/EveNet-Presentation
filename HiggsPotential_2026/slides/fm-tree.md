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
The field as a tree: 67 papers, one leaf each at its arXiv date. Rings are years, 2024 inside; the four boughs are what the model sees: raw detector, jets, whole events, and transfers beyond HEP. Hollow leaves are studies, not new models. Sources: the Living Review and arXiv to December.

2024: mostly jet models, such as OmniJet-alpha and OmniLearn.

[click] 2025: jets keep growing, and the detector branch starts, with calorimeter and TPC models.

[click] 2026: the densest ring. Eleven new raw-detector models and ten event-level ones, including EveNet; and more transfers out of HEP, which began at the end of 2025.

[click] The event branch is where analyses live, and it is the youngest. That is where EveNet sits.
-->
