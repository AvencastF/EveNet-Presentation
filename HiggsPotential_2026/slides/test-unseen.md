---
layout: forum
class: unseen
part: 2
cols: 1fr 1.05fr
---

# Test 2: a Higgs decay it never saw, against a specialised model

::left::

## The question

- exotic Higgs decay <LaTeX formula="H\to aa\to 4b" />, <LaTeX formula="m_a=30\,\mathrm{GeV}" />: absent from pretraining
- reference: **SPANet**, a transformer built and trained for this topology <a href="https://doi.org/10.1038/s42005-024-01627-4">Commun. Phys. 7 (2024) 139</a>

<HBars :max="4.6" note="search sensitivity (max SIC), higher is better" :rows="[['SPANet, task-specific', 1.4, '1.4', 'ref'], ['Same network, from scratch', 1.6, '1.6', 'scratch'], ['<span class=&quot;evenet-wordmark&quot;>EveNet</span>, pretrained', 4.1, '4.1', 'fm']]" />

<p class="tk">Pretrained: <b>2.9×</b> the sensitivity of the specialised model; with <b>10k</b> events it beats both baselines trained on <b>300k</b></p>

::right::

## Do we still need hand-designed heads?

<figure style="--fig:205px"><img src="/auxiliary-heads.svg" alt="Peak SIC versus training size for classification, assignment and segmentation fine-tuning heads, with and without pretraining"></figure>

<table class="abl">
<thead><tr><th>Peak SIC, 300k events</th><th>Scratch</th><th>Pretrained</th></tr></thead>
<tbody>
<tr><td>classification only</td><td>1.62</td><td>4.06</td></tr>
<tr><td>+ assignment head</td><td>2.30 <small>+42%</small></td><td>4.14 <small>+2%</small></td></tr>
<tr><td>+ segmentation head</td><td>2.62 <small>+62%</small></td><td>4.48 <small>+10%</small></td></tr>
</tbody>
</table>

::message::

Pretraining **generalises to new signals**, and makes hand-designed auxiliary tasks **much less necessary**

<style>
:global(.unseen .body) { padding-top:12px !important; }
:global(.unseen .right) { padding-left:28px; border-left:1px solid var(--hairline); }
:global(.unseen .hb) { margin-top:16px; }
.tk { margin:16px 0 0 !important; padding:8px 13px; font-size:14.5px; line-height:1.35; color:var(--ink); border-left:3px solid var(--gold); background:linear-gradient(90deg, rgba(230,189,110,.08), transparent 85%); }
.tk b { font-size:19px; color:var(--gold); }
.abl { width:100%; margin-top:8px; border-collapse:collapse; font-size:13.5px; font-variant-numeric:tabular-nums; }
.abl th { text-align:left; padding:0 8px 4px 0; font-size:10.5px; font-weight:650; letter-spacing:.08em; text-transform:uppercase; color:var(--muted); border-bottom:1px solid rgba(236,238,241,.4); }
.abl td { padding:4px 8px 4px 0; border-bottom:1px solid var(--hairline); color:var(--fg-1); }
.abl td:last-child { color:var(--gold); font-weight:650; }
.abl small { margin-left:4px; font-size:11px; color:var(--muted); font-weight:500; }
</style>

<!--
Test two is a Higgs decay the model never saw: H to aa to four b quarks, with a 30 GeV pseudoscalar. The reference is SPANet, a transformer designed and trained for exactly this topology.

SPANet reaches a sensitivity of 1.4, the same network as ours from scratch 1.6, pretrained EveNet 4.1: almost three times the specialised model. And with ten thousand training events it already beats both baselines trained on three hundred thousand.

On the right, a lesson for how we build ML in analyses. Physicists add auxiliary tasks to help a classifier: tell it which jets come from which a, or ask it to find the resonances. From scratch, that helps a lot: plus 42 and plus 62 percent. After pretraining, the gain is small: the representation already knows the event structure. Pretraining replaces much of the hand-engineering.
-->
