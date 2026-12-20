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

<p class="scn"><b>any detector geometry</b>, anchored to <b>measured data</b>, run <b>both ways</b></p>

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
One more slide before the summary: why this direction matters beyond our field.

Language went from one model per task to one language model; protein structure went from many methods to AlphaFold, a Nobel Prize in 2024. [click] The question is whether physics data has the same moment: one pretrained model for collider, neutrino, dark-matter and cosmology data.

HEP is a natural place for it. What robotics and industry AI lack is what we have: large datasets, recorded and calibrated; simulation from first principles, validated for decades; exact truth labels in every simulated event; and a gap between simulation and reality that we measure and carry as a systematic.

The step I think changes the game is to learn how particles interact with matter, for any detector geometry. Geant4 is a good example of that knowledge, and not a free-floating model: its physics rests on measured cross sections and is validated with test-beam data. A foundation model that learns this, from Geant4 and beyond it, would carry a physics core, and could run in both directions: forward, as a fast and accurate simulation; inverse, as reconstruction that knows the detector. On the chain: generators give the hard scattering, shower and hadronization, ending in the stable particles, the truth record. Then the particles cross the detector material, which is Geant4, and become detector signals with digitization and pile-up. Reconstruction goes back up: tracks and clusters, then jets, leptons and missing energy. EveNet today spans the two ends, analysis objects and truth: it generated the background in the CMS test, and it inferred the neutrinos in the top-quark test. The gold rows in the middle, particles in matter and detector signals, are the next step.

So the message: HEP has the data a scientific foundation model needs, and learning how particles interact with matter would give it a physics core.
-->
