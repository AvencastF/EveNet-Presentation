---
layout: forum
class: fmc
part: 1
cols: 1fr 1fr
clicks: 2
---

# Not just a transformer: what makes a HEP foundation model

::top::

<p class="def"><span>Definition, Stanford CRFM 2021, <a href="https://arxiv.org/abs/2108.07258">arXiv:2108.07258</a></span>“any model that is trained on <b>broad data</b> (generally using <b>self-supervision at scale</b>) that can be <b>adapted</b> (e.g., fine-tuned) to a <b>wide range of downstream tasks</b>”</p>

::left::

## The architecture is not the difference

<ScratchVsFM :step="$clicks" />

::right::

<div class="crit" :class="{ on: $clicks >= 2 }">

## What it has to show, in HEP

- **Broad pretraining data**
  - many processes and final states, not one benchmark sample
- **Pretrained once**: with labels, or without? <span class="q">open</span>
  - industry self-supervises because labelled data is scarce; in HEP, simulation gives truth labels for free
  - which pretraining is better is not settled; <span class="evenet-wordmark">EveNet</span>: self-supervised **plus** supervised works best
- **Adapts to many tasks with little data**
  - classification, reconstruction, generation, anomaly detection
- **Transfers beyond its pretraining**
  - new signals, new detectors, and above all **real data**

<p class="src">Scientific criteria after <a href="https://arxiv.org/abs/2505.22904">arXiv:2505.22904</a></p>

</div>

::message::

The test is **transfer**: one pretrained model must beat task-specific training across tasks, detectors and **real data**

<style>
:global(.fmc .body) { margin-top:8px; }
:global(.slidev-layout.forum.fmc) { padding-bottom:12px; }
:global(.fmc .message) { margin-top:30px; padding-top:13px; }
.q { display:inline-block; margin-left:4px; padding:0 7px; border:1px solid var(--gold); border-radius:9px; font-size:11px; font-weight:700; letter-spacing:.08em; text-transform:uppercase; line-height:17px; vertical-align:2px; color:var(--gold); }
.def { margin:2px 0 0; padding:7px 16px; font-size:15.5px; line-height:1.35; color:var(--ink); border-left:3px solid var(--gold); background:linear-gradient(90deg, rgba(230,189,110,.08), transparent 80%); }
.def span { display:block; font-size:10.5px; font-weight:650; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); }
.def span a { color:var(--muted) !important; border:0 !important; }
.def b { color:var(--gold); font-weight:650; }
.crit { opacity:.16; transition:opacity .6s; }
.crit.on { opacity:1; }
.crit :deep(strong) { color:var(--gold) !important; }
.src { margin:8px 0 0; font-size:10.5px; color:var(--muted); }
.src a { font-size:10.5px; }
</style>

<!--
Is this not just a transformer? The architecture is not what makes a foundation model. The definition, from the Stanford group that coined the term: broad data, self-supervision at scale, adapted to a wide range of downstream tasks.

Left, our usual way: for each task its own data and a network trained from scratch, even if that network is a transformer.

[click] A foundation model can use the same kind of network. The difference is how it is trained and used: pretrained once on broad data, then adapted with little data.

[click] What a HEP foundation model has to show. Broad pretraining data. Pretrained once, and here is an open question: industry self-supervises because labels are scarce; in HEP, simulation gives labels for free. In EveNet, self-supervision plus physics supervision works best. Adapts to many tasks with little data. And transfers beyond its pretraining: new signals, new detectors, above all real data. I will use these four to test EveNet.
-->
