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
One step back. Language went from one model per task to one language model;
[click] protein structure from many methods to one learned model, AlphaFold.
[click] Can physics data have the same moment? HEP has what those fields needed: data, validated simulation and exact labels.

Event level is what you can use today. The larger prize is the step it skips: the detector. Simulation keeps the truth at every step; event-level models such as EveNet use only the two ends.

The next step is how particles interact with matter. Detector-level models exist, one detector and one direction at a time. The direction is one model, for any detector, that simulates and reconstructs.
-->
