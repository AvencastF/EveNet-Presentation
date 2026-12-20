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
- **Jet level is the most mature** event level is where analyses live, and the least tested
- **The bar is transfer** across tasks, processes, detectors, and to real data

</div>

## <span class="evenet-wordmark">EveNet</span>: an event-level foundation model

<div class="rows">

- **Pretrain once, fine-tune per analysis** 500 million simulated events, five task heads
- **Transfers to new signals, full simulation and real data** four tests against published results: new Higgs signals, 121 mass points, CMS data, <LaTeX formula="t\bar t" /> entanglement

</div>

::right::

## Outlook

<div class="rows">

- **In use in an ongoing ATLAS Higgs-pair analysis** inside a real analysis workflow; results not yet public
- **Open model and code** <a href="https://arxiv.org/abs/2601.17126">arXiv:2601.17126</a>, <a href="https://github.com/orgs/EveNet-HEP/repositories">github.com/EveNet-HEP</a>, <a href="https://evenet-hep.github.io/EveNet-Full/">documentation</a>
- **Next: how particles interact with matter** for any detector, in both directions
- **HEP as an example for scientific foundation models** data, simulation and truth labels at scale
- **Future colliders** <LaTeX formula="e^+e^-" /> Higgs factories, a natural transfer target
- **Agents meet foundation models** the agent plans the analysis, the physics model does the inference

</div>

::message::

For the Higgs programme, foundation models offer **more sensitivity from the same simulation**, and better access to **what we cannot see**

<style>
:global(.summary .rows + h2) { margin-top:14px !important; }
:global(.summary .rows > ul > li) { padding-top:5px !important; padding-bottom:6px !important; }
:global(.summary .right) { padding-left:28px; border-left:1px solid var(--hairline); }
</style>

<!--
To summarise. Foundation models in HEP come in two families, language models and agents, and models that learn the physics data; jet level is the most mature, the event level the newest. The bar is transfer.

EveNet: pretrain once, fine-tune per analysis; it transfers to new signals, to full simulation and to real data, in four tests against published results.

Outlook: EveNet is in use in an ongoing ATLAS Higgs-pair analysis, and the model and code are open. Next, how particles interact with matter; HEP as the example for scientific foundation models; e+e- Higgs factories; and agents that call physics models.

For the Higgs programme: more sensitivity from the same simulation, and better access to what we cannot see, as in ttbar today, H to WW next. Thank you.
-->
