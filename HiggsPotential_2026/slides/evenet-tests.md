---
layout: model
part: 2
clicks: 1
---

# Four tests of one pretrained <span class="evenet-wordmark">EveNet</span>

::subtitle::

Public datasets and published methods: we change <strong>only the model</strong>.

::stage::

<TestsOverview :step="$clicks" />

<style>
:global(.slidev-layout .tests) { padding-bottom:0 !important; height:104% !important; transform:scale(.955); transform-origin:top center; }
:global(.slidev-layout .tests article) { padding-bottom:6px !important; }
</style>

<!--
Four tests of exactly the sentence from Part I: pretrain once, fine-tune per analysis, and see whether it transfers.

We did not design our own benchmarks. Each time we took a public dataset and a published method, kept the procedure, and replaced only the model. That isolates what the model contributes.

One: a resonance search at 121 mass hypotheses, few signal events each, on full CMS simulation with pile-up, not our fast simulation. Two: real CMS collision data, while the model saw only simulation. Three: an exotic Higgs decay that appears nowhere in pretraining, against a network specialised for this topology. Four: spin correlations in dileptonic ttbar, with two invisible neutrinos.

Tests one and three answer the first question, learn once and reuse; test four the second, infer what we cannot see; test two answers the transfer criterion from Part I, real data.

[click] The results, which I now take in turn.
-->
