---
layout: model
part: 2
clicks: 1
---

# Four downstream tests of one pretrained <span class="evenet-wordmark">EveNet</span>

::subtitle::

Public datasets and published methods: we change <strong>only the model</strong>. Q1: learn once, reuse. Q2: infer the invisible.

::stage::

<TestsOverview :step="$clicks" />

<style>
:global(.slidev-layout .tests) { padding-bottom:0 !important; height:104% !important; transform:scale(.955); transform-origin:top center; }
:global(.slidev-layout .tests article) { padding-bottom:6px !important; }
</style>

<!--
Four downstream tests, chosen to ask different things of the model.

How the tests are built matters: we did not design our own benchmarks. Each time we took a public dataset and a published method, kept the procedure, and replaced only the model. That isolates what the model contributes.

One: an exotic Higgs decay, H to aa to 4b, a signal that appears nowhere in pretraining. Two: a resonance search at 121 mass hypotheses, X to YH to bb WW, few signal events each, with full CMS detector simulation and pile-up, not our fast simulation. Both test the first question: learn once, reuse. Three: real CMS collision data, while the model saw only simulation. Four: spin correlations in dileptonic ttbar, with two invisible neutrinos: the second question.

[click] Headline numbers, pretrained model against the reference: 1.4 to 4.1 in sensitivity; plus 20 percent over boosted trees across the grid; 7.6 sigma against 6.4 in data; and 5.3 to 3.3 percent precision. I go through them in turn.
-->
