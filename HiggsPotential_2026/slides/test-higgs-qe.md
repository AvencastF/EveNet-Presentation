---
layout: forum
class: hqe
part: 2
cols: 1fr 1fr
---

# Tests 3 and 4: exotic Higgs decay and entanglement in <LaTeX formula="t\bar t" />

::left::

## <LaTeX formula="H\to aa\to 4b" />, a signal absent from pretraining

- <LaTeX formula="m_a=30\,\mathrm{GeV}" />; reference **SPANet**, built and trained for this topology, <a href="https://doi.org/10.1038/s42005-024-01627-4">Commun. Phys. 7 (2024) 139</a>

<HBars :max="4.6" note="search sensitivity (max SIC), higher is better" :rows="[['SPANet, task-specific', 1.4, '1.4', 'ref'], ['Same network, from scratch', 1.6, '1.6', 'scratch'], ['<span class=&quot;evenet-wordmark&quot;>EveNet</span>, pretrained', 4.1, '4.1', 'fm']]" />

<table class="abl">
<thead><tr><th>Peak SIC, 300k events</th><th>Scratch</th><th>Pretrained</th></tr></thead>
<tbody>
<tr><td>classification only</td><td>1.62</td><td>4.06</td></tr>
<tr><td>+ assignment head</td><td>2.30 <small>+42%</small></td><td>4.14 <small>+2%</small></td></tr>
<tr><td>+ segmentation head</td><td>2.62 <small>+62%</small></td><td>4.48 <small>+10%</small></td></tr>
</tbody>
</table>

::right::

## Dileptonic <LaTeX formula="t\bar t" />: two invisible neutrinos

- assign the <LaTeX formula="b" /> jets, generate both neutrinos, rebuild the tops; benchmark and observable of <a href="https://doi.org/10.1140/epjc/s10052-022-10245-9">EPJC 82 (2022) 285</a>
- entangled if <LaTeX formula="\Delta=|C_{kk}+C_{rr}|-C_{nn}-1>0" />

<QePrecision />

::message::

**2.9×** a specialised network on an unseen signal; on <LaTeX formula="\Delta" />, **3.9% with 1.5% of the training events** against 5.6% from scratch

<style>
:global(.hqe .body) { padding-top:12px !important; }
:global(.hqe .right) { padding-left:28px; border-left:1px solid var(--hairline); }
:global(.hqe .hb) { margin-top:10px; }
:global(.hqe .right .qe) { margin-top:4px; }
.abl { width:100%; margin-top:12px; border-collapse:collapse; font-size:13px; font-variant-numeric:tabular-nums; }
.abl th { text-align:left; padding:0 8px 4px 0; font-size:10px; font-weight:650; letter-spacing:.08em; text-transform:uppercase; color:var(--muted); border-bottom:1px solid rgba(236,238,241,.4); }
.abl td { padding:3px 8px 3px 0; border-bottom:1px solid var(--hairline); color:var(--fg-1); }
.abl td:last-child { color:var(--gold); font-weight:650; }
.abl small { margin-left:4px; font-size:10.5px; color:var(--muted); font-weight:500; }
</style>

<!--
Back to simulation for the two Higgs-physics questions.

Left: a Higgs decay the model never saw, H to aa to four b, with a 30 GeV pseudoscalar. The reference is SPANet, a transformer designed and trained for exactly this topology: 1.4. The same network as ours from scratch: 1.6. Pretrained EveNet: 4.1, almost three times the specialised model.

The table, in one sentence: from scratch, auxiliary tasks add 40 to 60 percent; after pretraining, 2 to 10. The representation already has the event structure.

Right: dileptonic top pairs, two neutrinos escape. The assignment head pairs b jets with leptons, the generative head samples both neutrinos, we rebuild the tops and measure Delta; greater than zero means entangled. Data and evaluation are those of the published benchmark.

Most of the step from 5.3 to 3.4 percent is the method: sampling the neutrinos. What pretraining adds is data efficiency: with 1.5 percent of the training events, 3.9 against 5.6 from scratch. And only the supervised stage gives that; the grey curve, self-supervision alone, does not.
-->
