---
layout: forum
class: summary
part: 2
cols: 1fr 1fr
---

# Summary and outlook

::left::

## Foundation models in HEP

<div class="rows">

- **Two families, growing fast** LLMs and agents; foundation models on physics data
- **Jet level is the most mature** event level is where analyses live, and the newest
- **The bar is transfer** across tasks, processes, detectors, and to real data

</div>

## <span class="evenet-wordmark">EveNet</span>: an event-level foundation model

<div class="rows">

- **Pretrain once, fine-tune per analysis** 500 million simulated events, five task heads
- **Transfers to new signals, full simulation and real data** four tests against published methods and baselines

</div>

<p class="src">Model and code: <a href="https://arxiv.org/abs/2601.17126">arXiv:2601.17126</a>, <a href="https://github.com/orgs/EveNet-HEP/repositories">github.com/EveNet-HEP</a>, <a href="https://evenet-hep.github.io/EveNet-Full/">documentation</a></p>

::right::

## Outlook: next steps

<div class="rows num">

- **A first result in a real analysis** the ongoing ATLAS Higgs-pair analysis, with systematics
- **Learn how particles interact with matter** one model for any detector, simulating and reconstructing
- **Higgs factories** transfer to <LaTeX formula="e^+e^-" /> collisions at CEPC and FCC-ee
- **Agents with physics foundation models** the agent plans, the physics model infers
- **A template for scientific foundation models** HEP data, simulation and truth labels at scale

</div>

::message::

For the Higgs programme, foundation models offer **more sensitivity from the same simulation**, and better access to **what we cannot see**

<style>
.src { margin:10px 0 0 !important; font-size:12px !important; color:var(--muted); }
.src a { font-size:12px; }
:global(.summary .rows + h2) { margin-top:14px !important; }
:global(.summary .rows > ul > li) { padding-top:5px !important; padding-bottom:6px !important; }
:global(.summary .right) { padding-left:28px; border-left:1px solid var(--hairline); }
</style>

<!--
To summarise: two families of foundation models; jet level the most mature, event level the newest; the bar is transfer. EveNet: pretrain once, fine-tune per analysis; it transfers to new signals, full simulation and real data.

Next: a first result in the ATLAS Higgs-pair analysis, with systematics; the step I just described; Higgs factories at CEPC and FCC-ee; and agents that call physics models.

For the Higgs programme: more sensitivity from the same simulation, and better access to what we cannot see, as in ttbar today, H to WW next. Thank you.
-->
