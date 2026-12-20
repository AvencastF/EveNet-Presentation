---
layout: forum
class: lessons
part: 2
cols: 1fr 1.04fr
---

# What we learned, and what it means for ML in HEP

::left::

## Back to the four criteria: all shown

<FMChecklist proved />

::right::

## Lessons for analyses

- **Fine-tune, do not train from scratch, when signal MC is scarce**
  - small channels, mass scans: largest gains exactly there
- **The architecture alone does not win**
  - the same transformer from scratch loses to boosted trees
- **Use simulation truth in pretraining**
  - physics supervision beats self-supervision alone for neutrinos
  - unlike language, our simulation gives exact labels
- **Less hand-engineering per analysis**
  - auxiliary heads matter less; 3× faster convergence
- **Transfer is real, but must be validated**
  - fast to full simulation, simulation to data; calibrate and test systematics in each analysis

::message::

A foundation model turns ML from **one model per analysis** into **one shared backbone, fine-tuned per analysis**

<style>
:global(.lessons .right) { padding-left:28px; border-left:1px solid var(--hairline); }
:global(.lessons .right li) { margin-bottom:6px !important; }
:global(.lessons .right ul ul li) { margin-bottom:1px !important; }
:global(.lessons .fmc .pf) { color:var(--fg-1) !important; }
:global(.lessons .fmc li) { padding:8px 0 !important; }
</style>

<!--
Back to the four criteria from the beginning. Broad data: 500 million events, ten processes. Pretrained once, mostly self-supervised: the self-supervised stage alone already gives 7.4 sigma on real data. Adapted with little data: 121 searches, neutrinos with 1.5 percent of the data. Generalises: an unseen Higgs decay, full simulation, and real CMS data. All four shown.

What does this mean in practice for ML in our analyses? Five lessons.

When signal simulation is scarce, fine-tune a pretrained model rather than train from scratch; that is where gains are largest.

The architecture alone does not win: our transformer from scratch loses to boosted trees.

Use simulation truth. Language models must rely on self-supervision; we have exact labels in simulation, and for inference tasks the supervised stage is what helps.

Less hand-engineering per analysis: auxiliary tasks matter less, and training converges three times faster.

And transfer is real, but it does not replace validation: each analysis still calibrates and tests systematics.
-->
