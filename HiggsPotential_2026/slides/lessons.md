---
layout: forum
class: lessons
part: 2
cols: 1fr 1.04fr
---

# Lessons for ML in HEP

::left::

## Back to the four criteria: where <span class="evenet-wordmark">EveNet</span> stands

<FMChecklist proved />

::right::

## Lessons for analyses

<div class="rows num">

- **Fine-tune when signal MC is scarce** largest gains in small channels and mass scans
- **The architecture alone does not win** the same transformer without pretraining loses to boosted trees
- **Use simulation truth in pretraining** for neutrinos, physics supervision beats self-supervision; unlike language, we have exact labels
- **Less hand-engineering per analysis** auxiliary heads matter less; $3\times$ faster convergence
- **Transfer is real, but validate it** fast to full simulation, simulation to data: calibrate and test systematics

</div>

::message::

**Pretrain once** on simulation, **fine-tune per analysis**: it transfers to new signals, full simulation and real data

<style>
:global(.lessons .right) { padding-left:28px; border-left:1px solid var(--hairline); }
:global(.lessons .fmc .pf) { color:var(--muted) !important; }
:global(.lessons .fmc b) { font-size:15.5px !important; font-weight:650; }
:global(.lessons .fmc li) { padding:8px 0 !important; }
</style>

<!--
Back to the four criteria: four ticks, and the numbers are the ones you just saw. Not shown yet: a full analysis with systematics; that is the ATLAS work in progress.

And the two questions: learn once and reuse, yes, largest where signal is scarce; infer what we cannot see, yes, with the supervised stage.

Of the five lessons, two. Fine-tune rather than train from scratch when signal simulation is scarce. And use simulation truth: language models must self-supervise; we have exact labels.

So: pretrain once on simulation, fine-tune per analysis.
-->
