---
layout: forum
class: hepdir
part: 2
cols: 1.12fr 1fr
clicks: 2
---

# Why high-energy physics, and the next step

::top::

<FieldMoment :step="$clicks + 1" />

::left::

## What other fields lack, HEP has

<HepAdvantage />

::right::

## Next: how particles interact with matter

<SimChain />

<p class="scn">Event-level models use the two ends; next, the step between, <b>for any detector, both ways</b></p>

::message::

HEP has the data a scientific foundation model needs; next, learn **how particles interact with matter**

<style>
:global(.hepdir .top) { padding-top:4px; }
:global(.hepdir .body) { padding-top:14px !important; }
:global(.hepdir .body ul > li) { margin-bottom:6px !important; }
:global(.hepdir .right) { padding-left:26px; border-left:1px solid var(--hairline); }
.scn { margin:8px 0 0 !important; font-size:13px !important; line-height:1.35 !important; color:var(--muted); }
.scn b { color:var(--ink); font-weight:600; }
</style>

<!--
Why this direction matters beyond our field. Language went from one model per task to one language model; protein structure went from many methods to one learned model, AlphaFold, built on decades of curated structures. [click] Can physics data have the same moment?

HEP is a natural place for it: large calibrated datasets, physics-based simulation tuned and validated on data, exact truth labels in every simulated event, and a simulation-to-data difference that we measure.

On the right, the chain of every collider experiment. Simulation keeps the truth at every step. Event-level models such as EveNet use only the two ends: they take the analysis objects as input and infer generator-level quantities, like the neutrinos. The detector enters only through fast simulation, absorbed by fine-tuning.

The step in between, how particles interact with matter, is where I think the next gain is. Detector-level models already exist, one detector and one direction at a time. The direction is one model, for any detector geometry, that runs both ways: simulate, and reconstruct. Geant4 is one example of that knowledge, built on measured cross sections and validated with test-beam data.
-->
