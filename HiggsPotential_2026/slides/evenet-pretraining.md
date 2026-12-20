---
layout: model
part: 2
---

# <span class="evenet-wordmark">EveNet</span> pretraining: 500 million collisions

::subtitle::

Ten Standard Model processes, generic fast detector simulation

::stage::

<div class="fit"><PretrainStrategy /></div>

<style>
.fit { transform:scale(.93); transform-origin:top center; height:107%; }
</style>

<!--
Pretraining is done once: 500 million simulated collisions from ten Standard Model processes, QCD multijets, ttbar, ttW and ttZ, W and Z plus jets, dibosons and H to WW, roughly balanced apart from QCD, with a generic fast detector simulation. Not ATLAS, not CMS.

Two stages. The first is self-supervised: hide parts of each event and recover them. That is EveNet-SSL. The second adds physics supervision from simulation truth: name the process, and generate the invisible particles. That is EveNet-Full.

The control in every test is the same architecture trained from scratch. Full minus scratch is exactly what pretraining buys.
-->
