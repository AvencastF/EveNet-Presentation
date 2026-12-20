---
layout: forum
class: summary
part: 2
cols: 1fr 1fr
---

# Summary and outlook

::left::

## Foundation models in HEP

- **Two families**, growing fast
  - LLMs and agents: reason, write code, run analyses
  - foundation models on physics data: detector, jet, event level
- **Jet level is the mature hub**
  - event level is where analyses live, and the least tested
- **The bar is transfer**
  - across tasks, processes, detectors, and to real data

## <span class="evenet-wordmark">EveNet</span>: an event-level foundation model

- **Pretrained once** on 500M events, five task heads
- **Four downstream tests**, each against a published result
  - new Higgs signals, 121 mass points, CMS data, <LaTeX formula="t\bar t" /> entanglement

::right::

## Outlook

- **In use in an ongoing ATLAS Higgs-pair analysis**
  - inside a real analysis workflow; results not yet public
- **Open model and code**
  - <a href="https://arxiv.org/abs/2601.17126">arXiv:2601.17126</a>, <a href="https://github.com/orgs/EveNet-HEP/repositories">github.com/EveNet-HEP</a>, <a href="https://evenet-hep.github.io/EveNet-Full/">documentation</a>
- **Next: how particles interact with matter**
  - the detector chain, e.g. Geant4; simulate forward, reconstruct back
- **HEP as a model for scientific foundation models**
  - data, simulation and exact labels that other fields lack
- **Future colliders**: <LaTeX formula="e^+e^-" /> Higgs factories, a natural transfer target
- **Agents meet foundation models**
  - an agent plans the analysis, a physics foundation model does the inference

::message::

For the Higgs programme, foundation models offer **more sensitivity from the same simulation**, and better access to **what we cannot see**

<style>
:global(.summary .right) { padding-left:28px; border-left:1px solid var(--hairline); }
:global(.summary .body li) { margin-bottom:5px !important; }
</style>

<!--
To summarise. Foundation models in HEP come in two families: language models and agents, and models that learn the physics data. The physics-data models are most mature at jet level; the event level, where analyses live, is the newest. The bar for calling something a foundation model is transfer.

EveNet is one event-level foundation model: pretrained once on 500 million events, tested on four downstream tasks against published results, including a Higgs decay it never saw, a 121-point mass scan, real CMS data, and top-quark entanglement.

Outlook: EveNet is already in use in an ongoing ATLAS Higgs-pair analysis; the model and code are open. Next is to learn how particles interact with matter, the detector chain that Geant4 encodes, so one model can simulate forward and reconstruct backward. HEP, with its data, simulation and exact labels, can be the example for scientific foundation models. Future e+e- Higgs factories are a natural target for transfer. And agents and foundation models will meet: the agent plans the analysis, the physics model does the inference.

For this community: more sensitivity from the same simulation, and better access to what we cannot see, like neutrinos in H to WW. Thank you.
-->
