---
layout: model
part: 2
---

# Test 1: mass grid search

::subtitle::

<LaTeX formula="X\to YH\to b\bar b\,WW^*" /> over a grid of <LaTeX formula="(m_X, m_Y)" />, CMS full detector simulation with pile-up

::stage::

<HowSteps :steps="['<strong>One</strong> pretrained model', 'Fine-tune it <strong>121 times</strong>, once per mass point', 'Only <strong>1,000 to 10,000</strong> signal events each', 'Compare the search sensitivity']" />

<div class="gridfig">
<figure><div class="clip"><img src="/grid_sic_individual.svg" alt="Search sensitivity of EveNet and baselines at each of 121 mass hypotheses; a colour strip marks the best model at each point"></div><figcaption>Max significance improvement (SIC) at each mass point. Strip: best model at each point.</figcaption></figure>
<div class="key">
<p class="k full"><i></i><b>Pretrained <span class="evenet-wordmark">EveNet</span></b></p>
<p class="k scratch"><i></i>Same network, no pretraining</p>
<p class="k tools"><i></i><i></i><span>XGBoost on engineered features, and TabPFN, a tabular foundation model</span></p>
<p class="k vars"><i></i><i></i><span><span class="evenet-wordmark">EveNet</span> variants: classification-only, self-supervised only</span></p>
<p class="note">One classifier per mass point, as in a standard search.</p>
</div>
</div>

<div class="stats">
<div><b>+50%</b><span>average SIC over the <em>same network without pretraining</em></span></div>
<div><b>+20%</b><span>over XGBoost, <em>+10%</em> over TabPFN; without pretraining the network <em>loses</em> to both</span></div>
<div><b><LaTeX formula="3\times" /></b><span>fewer training steps to reach its best</span></div>
</div>

::message::

Pretraining pays where **simulated signal is scarce**, and survives a change from fast to **full detector simulation**

<style>
.gridfig { display:grid; grid-template-columns:600px 1fr; gap:28px; align-items:center; }
.gridfig .clip { aspect-ratio:1500/518; overflow:hidden; border-radius:6px; background:var(--plate); }
.gridfig .clip img { width:100%; height:auto; padding:4px 4px 0 !important; border-radius:0 !important; box-shadow:none !important; }
.gridfig .key p { margin:0 0 9px; font-size:14px; line-height:1.25; color:var(--model-fg); display:flex; align-items:center; gap:7px; }
.gridfig .key i { flex:none; width:16px; height:4px; border-radius:2px; }
.gridfig .k.full i { background:#0072b2; height:5px; box-shadow:0 0 0 1px rgba(255,255,255,.35); }
.gridfig .k.scratch i { background:#e69f00; }
.gridfig .k.tools i { background:#009e73; } .gridfig .k.tools i + i { background:#cc79a7; margin-left:-4px; }
.gridfig .k.vars i { background:#56b4e9; } .gridfig .k.vars i + i { background:#d55e00; margin-left:-4px; }
.gridfig .key .note { display:block; margin-top:13px; padding-top:10px; border-top:1px solid var(--model-line); font-size:13px; color:var(--model-muted); }
.stats { display:grid; grid-template-columns:1fr 1.35fr .9fr; gap:26px; margin-top:10px; }
.stats div { display:flex; align-items:center; gap:12px; }
.stats b { font-size:36px; line-height:1; font-weight:700; letter-spacing:-.04em; color:var(--gold); white-space:nowrap; }
:global(.stats b .katex) { font-size:1em !important; color:var(--gold); font-weight:700; }
.stats div > span { font-size:14px; line-height:1.28; color:var(--model-fg); }
.stats em { font-style:normal !important; color:var(--champagne) !important; font-weight:650; }
</style>

<!--
Test one is the situation of every resonance search: many related hypotheses, little simulated signal for each. It is the structure of the resonant HH and SH searches: X to YH, one classifier per mass point.

X to YH to bb WW over 121 mass combinations, one to ten thousand signal events each, on CMS full simulation with pile-up: both the signal and the detector are new to the model. We fine-tune the one pretrained model 121 times, as an analysis would.

Each point is one mass hypothesis; the height is the maximum significance improvement. Dark blue is pretrained EveNet; orange the same network from scratch; green and pink boosted trees and TabPFN. The strip below shows the best method at each point: almost entirely blue.

On average 50 percent better than from scratch, 20 percent better than boosted trees, 10 percent better than TabPFN, in a third of the training steps. Without pretraining, the transformer loses to boosted trees: the architecture alone does not win.
-->
