---
layout: model
part: 2
clicks: 1
---

# Four tests of one pretrained <span class="evenet-wordmark">EveNet</span>

::subtitle::

Public datasets, published methods and baselines

::stage::

<TestsOverview :step="$clicks" />

<style>
:global(.slidev-layout .tests) { padding-bottom:0 !important; height:104% !important; transform:scale(.955); transform-origin:top center; }
:global(.slidev-layout .tests article) { padding-bottom:6px !important; }
</style>

<!--
Four tests of exactly the sentence from Part I. Each time a public dataset, a published method or baseline, and only the model changes. SIC on the cards is the significance improvement: signal efficiency over the square root of background efficiency.

One: 121 mass hypotheses on full CMS simulation. Two: real CMS data. Three: an exotic Higgs decay unseen in pretraining. Four: neutrinos in ttbar. One and three answer learn once and reuse; four, infer what we cannot see; two, transfer to real data.

[click] The results, in turn.
-->
