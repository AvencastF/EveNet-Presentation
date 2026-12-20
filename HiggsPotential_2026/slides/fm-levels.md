---
layout: model
class: levels
part: 1
---

# Where the field stands

::subtitle::

Four levels of representation, four different states of maturity

::stage::

<table class="lv">
  <thead><tr><th>Level</th><th>What the model sees</th><th>Examples</th><th>Typical pretraining</th><th>Evidence so far</th></tr></thead>
  <tbody>
    <tr style="--c:#86b6e6; --i:0"><td><i></i>Raw detector</td><td>hits, voxels, calorimeter cells</td><td>Panda, FM4NPP, calorimeter MoE</td><td>self-distillation, next-token</td><td>within one detector</td></tr>
    <tr style="--c:#b6a3ea; --i:1"><td><i></i>Jet</td><td>constituents of a jet</td><td>OmniJet-<LaTeX formula="\alpha" />, OmniLearn(ed), MPM</td><td>masked or next-token, multi-task</td><td><b>many tasks</b>, some real data</td></tr>
    <tr class="ev" style="--c:#e6bd6e; --i:2"><td><i></i>Event</td><td>all leptons, jets, <LaTeX formula="E_\mathrm{T}^\mathrm{miss}" /> of a collision</td><td><span class="evenet-wordmark">EveNet</span>, Bumblebee, PECM</td><td>generative and supervised, mixed</td><td>few tasks, <b>new</b></td></tr>
    <tr style="--c:#7fcfaa; --i:3"><td><i></i>Cross-domain</td><td>jet models reused elsewhere</td><td>OmniCosmos, OmniMol</td><td>reuse of a jet model</td><td>first transfers</td></tr>
  </tbody>
</table>

<div class="gap">
  <p class="h">The open question at the analysis level</p>
  <p>An LHC analysis works with <strong>whole events</strong>: one model for classification, reconstruction and generation, across processes, that also holds on <strong>real data</strong>?</p>
</div>

::message::

Event level is where analyses live, and where a foundation model is **least tested**: this is what <span class="evenet-wordmark">EveNet</span> sets out to show

<style>
.lv { width:100%; margin-top:10px; border-collapse:collapse; font-size:15px; line-height:1.28; }
.lv th { text-align:left; padding:0 12px 7px 0; font-size:11.5px; font-weight:650; letter-spacing:.08em; text-transform:uppercase; color:var(--muted); border-bottom:1.5px solid rgba(236,238,241,.5); white-space:nowrap; }
.lv td { padding:10px 12px 10px 0; border-bottom:1px solid var(--hairline); vertical-align:middle; color:var(--fg-1); animation:rise .5s calc(var(--i) * .12s + .1s) both; }
.lv td:first-child { font-size:16.5px; font-weight:700; color:var(--c); white-space:nowrap; }
.lv td:first-child i { display:inline-block; width:10px; height:10px; margin-right:9px; border-radius:50%; background:var(--c); box-shadow:0 0 10px var(--c); vertical-align:0; }
.lv td:nth-child(3) { color:var(--ink); font-weight:550; }
.lv b { color:var(--ink); font-weight:700; }
.lv tr.ev { background:linear-gradient(90deg, rgba(230,189,110,.1), rgba(230,189,110,.015) 70%, transparent); }
.gap { margin-top:16px; padding:10px 16px; border-left:3px solid var(--gold); background:linear-gradient(90deg, rgba(230,189,110,.07), transparent 85%); animation:rise .6s .7s both; }
.gap .h { margin:0 0 3px; font-size:11px; font-weight:700; letter-spacing:.12em; text-transform:uppercase; color:var(--gold); }
.gap p { margin:0; font-size:16.5px; line-height:1.35; color:var(--ink); }
@keyframes rise { from { opacity:0; transform:translateY(8px); } }
</style>

<!--
Putting the tree into one table.

Raw detector models learn hits and cells; shown so far within one detector. Jet models are the mature hub: many tasks, and some real-data tests. Cross-domain transfers of jet models are exciting first results.

Event level is different. That is where an LHC analysis lives: whole events, with leptons, jets and missing energy, and many tasks per analysis: classify the process, assign the objects to the decay, reconstruct what is invisible, model the background. Here the models are newest, and the open question is whether one pretrained model really helps across these tasks, across processes, and on real data.

That is the question I want to answer for the rest of the talk, with EveNet.
-->
