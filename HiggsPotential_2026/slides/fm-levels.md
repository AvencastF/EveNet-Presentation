---
layout: model
class: levels
part: 1
clicks: 3
---

# Why the event level: it plugs in where analyses already work

::subtitle::

Each level of foundation model reads the experiment's data at a different point; paper counts from the tree on the previous slide

::stage::

<DeployChain :step="$clicks" />

::message::

Event-level inputs are **already calibrated**: a phenomenology model can go into a **real ATLAS or CMS analysis now**

<!--
Let me put the tree onto the data chain of an experiment, because that is where the levels really differ.

An experiment turns detector signals into reconstructed particles and jets, then calibrates them and identifies objects; what analyses use are analysis-ready objects: calibrated leptons, jets, b-tags, missing momentum, each with its systematic variations.

[click] Raw-detector models read the very first step: hits, cells, waveforms. Twenty papers; in 2026 the first transfers across detectors. But to use one in physics it has to live inside the reconstruction software, be recalibrated and validated. That is years of experiment work.

[click] Jet models read particle-flow constituents. Twenty-eight papers, the most mature level: many tasks, first tests on CMS open data. To use a new tagger in an analysis, it needs its own calibration in data, scale factors, before anyone can trust it.

[click] Event-level models read what analyses already read: the calibrated objects. Sixteen papers, the newest level, and few of them test many tasks on real data.

[click] And this is the key difference. Their inputs already carry the experiment's calibrations and systematic variations. So a model built in a phenomenology study, on fast simulation, can be fine-tuned on the experiment's own simulation and used in a real ATLAS or CMS analysis now, with the standard validation every analysis does anyway. That is what makes the event level testable today, and that is the case I will make with EveNet: pretrained on fast simulation, then used on CMS full simulation, on CMS open data, and now in an ATLAS analysis.
-->
