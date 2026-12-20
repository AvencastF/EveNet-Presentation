---
layout: model
class: levels
part: 1
clicks: 3
---

# Where the models sit in an LHC analysis

::subtitle::

The data chain of an LHC experiment, paper counts from the tree on the previous slide

::stage::

<DeployChain :step="$clicks" />

::message::

Event-level inputs are **already calibrated**: a model pretrained on fast simulation can be **fine-tuned and tested inside a real analysis today**

<!--
Let me put the tree onto the data chain of an experiment. Signals become reconstructed particles and jets, then calibrated objects with their systematic variations: that is what analyses use.

Raw-detector models read the first step: hits, cells, waveforms. Twenty papers. To use one, it has to live inside the reconstruction software, be recalibrated and validated: years of experiment work.

[click] Jet models read particle-flow constituents. Twenty-eight papers, the most mature level. A new tagger needs its own calibration in data before anyone trusts it.

[click] Event-level models read what analyses already read: calibrated objects. Sixteen papers, the newest level.

[click] That is the key difference: their inputs already carry the experiment's calibrations and systematics. A model pretrained on fast simulation can be fine-tuned on the experiment's simulation and tested inside a real analysis today, with the validation every analysis does anyway.

So the idea of this talk: pretrain once on simulation, fine-tune per analysis; it should transfer to new signals, to full simulation and to real data, and at event level you can use it now. That is a claim; the second half is the test of it.
-->
