---
layout: forum
class: lit
part: 1
cols: 1fr 1.08fr
---

<script setup>
// HEP ML Living Review, section "Foundation models, LLMs and agents" (coverage frozen 1 June 2026, 79 entries).
// Each title classified by hand; 10 entries fitting neither family are left out (totals per arXiv year 11, 29, 39). Re-checked 20 Dec 2026.
const years = [
  { y: '2024', a: 2, f: 9 },
  { y: '2025', a: 11, f: 13 },
  { y: '2026', s: 'Jan to May', a: 24, f: 10 },
]
const max = 26
</script>

# Foundation models, LLMs and agents in the HEP literature

::top::

<p class="srcline"><span>Source</span><a href="https://iml-wg.github.io/HEPML-LivingReview/#foundation-models-llms-agents" target="_blank" rel="noopener noreferrer">HEP ML Living Review</a> (iml-wg.github.io/HEPML-LivingReview): coverage frozen at <b>1 June 2026</b>, read 20 December 2026</p>

::left::

## Papers per year in the HEP ML Living Review

<div class="bars">
  <div class="key"><span class="ka"><i></i>LLMs and agents</span><span class="kf"><i></i>Foundation models on physics data</span></div>
  <div v-for="r in years" :key="r.y" class="yr">
    <span class="y">{{ r.y }}<small v-if="r.s">{{ r.s }}</small></span>
    <div class="pair">
      <p class="a"><i :style="{ width: r.a / max * 100 + '%' }"></i><b>{{ r.a }}</b></p>
      <p class="f"><i :style="{ width: r.f / max * 100 + '%' }"></i><b>{{ r.f }}</b></p>
    </div>
  </div>
  <p class="note">79 entries, classified by title by hand; 10 fitting neither family not shown</p>
</div>

::right::

## LLMs and agents: reason, write code, run analyses

- **Language models for HEP**: <a href="https://arxiv.org/abs/2404.08001">Xiwu</a> (IHEP)
- **Agents running analyses**: <a href="https://arxiv.org/abs/2604.22541">Dr.Sai</a> at BESIII, <a href="https://arxiv.org/abs/2603.20179">autonomous experimental HEP</a>, <a href="https://arxiv.org/abs/2601.21015">MadAgents</a>
- **Benchmarks**: <a href="https://arxiv.org/abs/2605.13950">Collider-Bench</a>, analysis reproduction

## Foundation models: learn the physics data itself

- **Detector level**: <a href="https://arxiv.org/abs/2512.01324">Panda</a>, <a href="https://arxiv.org/abs/2508.14087">FM4NPP</a>
- **Jet level**: <a href="https://arxiv.org/abs/2403.05618">OmniJet-α</a>, <a href="https://arxiv.org/abs/2404.16091">OmniLearn</a>, <a href="https://arxiv.org/abs/2510.24066">OmniLearned</a>
- **Event level**: <a href="https://arxiv.org/abs/2601.17126"><span class="evenet-wordmark">EveNet</span></a>, <a href="https://arxiv.org/abs/2412.07867">Bumblebee</a>
- **Beyond colliders**: <a href="https://arxiv.org/abs/2512.24422">OmniCosmos</a>, <a href="https://arxiv.org/abs/2601.10791">OmniMol</a>

::message::

This talk: **foundation models on physics data**; agents can call them as tools, so the two families meet

<style>
:global(.lit .body) { align-items:stretch; }
.srcline { margin:0; padding:5px 12px; font-size:12.5px; line-height:1.35; color:var(--fg-1); border-left:3px solid var(--blue); background:linear-gradient(90deg, rgba(147,189,232,.08), transparent 80%); }
.srcline span { margin-right:9px; font-size:10.5px; font-weight:700; letter-spacing:.14em; text-transform:uppercase; color:var(--muted); }
.srcline a { color:var(--blue); font-weight:650; text-decoration:none; border-bottom:1px solid color-mix(in srgb, var(--blue) 45%, transparent); }
.srcline b { color:var(--ink); }
:global(.lit .right) { padding-left:30px; border-left:1px solid var(--hairline); }
.bars { display:flex; flex-direction:column; gap:11px; margin-top:8px; }
.key { display:flex; gap:22px; font-size:13px; color:var(--fg-1); }
.key span { display:flex; align-items:center; gap:7px; }
.key i { width:14px; height:9px; border-radius:2px; }
.ka i, .a i { background:linear-gradient(90deg, rgba(134,182,230,.55), var(--blue)); }
.kf i, .f i { background:linear-gradient(90deg, rgba(230,189,110,.55), var(--gold)); }
.yr { display:grid; grid-template-columns:78px 1fr; align-items:center; gap:12px; padding-bottom:9px; border-bottom:1px solid var(--hairline); }
.y { font-size:22px; font-weight:650; letter-spacing:-.02em; color:var(--ink); font-variant-numeric:tabular-nums; }
.y small { display:block; font-size:10.5px; font-weight:600; letter-spacing:.08em; text-transform:uppercase; color:var(--muted); }
.pair { display:flex; flex-direction:column; gap:6px; }
.pair p { display:flex; align-items:center; gap:8px; margin:0; }
.pair i { display:block; height:15px; border-radius:2px; transform-origin:left; animation:grow 1s cubic-bezier(.2,.8,.2,1) both; }
.pair .f i { animation-delay:.15s; }
.pair b { font-size:16px; font-weight:700; font-variant-numeric:tabular-nums; }
.a b { color:var(--blue); } .f b { color:var(--gold); }
@keyframes grow { from { transform:scaleX(0); } }
.note { margin:0; font-size:11px; line-height:1.35; color:var(--muted); }
</style>

<!--
Before the details, the size of the field. The source is the HEP ML Living Review, the community's curated list; its section for foundation models, LLMs and agents has 79 entries, and the review froze its coverage at 1 June this year, so anything later is not in these counts; I add later papers from arXiv on the next slide. They fall into two families.

Blue: language models and agents. They read and write text and code. Xiwu from IHEP is a language model for HEP; Dr.Sai is an agent that runs real analyses at BESIII; there are agents that perform a full experimental analysis autonomously, and benchmarks to test them. This family exploded: two papers in 2024, eleven in 2025, twenty-four in the first five months of 2026.

Gold: foundation models that learn from the physics data itself, at detector, jet or event level, and some that transfer beyond colliders. Steadier, around ten a year.

This talk is about the gold family. But they meet: an agent can call a physics foundation model as a tool.
-->
