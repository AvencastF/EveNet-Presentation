---
class: hp-cover hp-thanks no-page-number
transition: fade
---

<NJUChapterScene scene="foundation" />

<div class="cover">
  <h1 class="cover-title">Thank you</h1>
  <p class="cover-lead">Questions and discussion</p>

  <div class="cover-divider neon-hr" />

  <p class="res">
    <a href="https://doi.org/10.1038/s42256-026-01322-9"><em>Nat. Mach. Intell.</em> 8 (2026) 1682</a>
    <a href="https://arxiv.org/abs/2601.17126">arXiv:2601.17126</a>
    <a href="https://github.com/orgs/EveNet-HEP/repositories">Code: github.com/EveNet-HEP</a>
    <a href="https://evenet-hep.github.io/EveNet-Full/">Documentation</a>
  </p>
  <p class="compute">Pretraining on NERSC Perlmutter, 512 NVIDIA A100 GPUs</p>

  <div class="brand">
    <img src="/evenet-logo-gold.svg" alt="" class="cover-emblem">
    <span class="evenet-wordmark">EveNet</span>
    <span class="logos">
      <a href="https://www.nersc.gov"><img src="/nersc-logo.svg" alt="NERSC"></a>
      <a href="https://www.nersc.gov/what-we-do/computing-for-science/perlmutter"><img src="/perlmutter-logo.svg" alt="Perlmutter"></a>
    </span>
  </div>
</div>

<style>
.slidev-layout.hp-cover { background:#0c0d0f !important; padding:56px 60px; font-family:var(--font); }
.slidev-layout.hp-cover::before { display:none; }
.hp-cover .cover { position:relative; display:flex; flex-direction:column; align-items:flex-start; max-width:600px; height:100%; }
.hp-cover .cover-title { margin:34px 0 0; font-size:54px !important; line-height:1.04 !important; font-weight:560 !important; letter-spacing:-.045em !important; color:#f2f3f5; }
.hp-cover .cover-lead { margin:12px 0 0; opacity:1; font-size:20px; color:rgba(226,232,240,.8); }
.hp-cover .cover-divider { width:min(100%, 520px); margin:26px 0 18px; }
.hp-thanks .res { display:flex; flex-direction:column; gap:7px; margin:0; font-size:15.5px; }
.hp-thanks .res a { color:rgba(240,241,243,.88); text-decoration:none; border:0; }
.hp-thanks .res a em { color:#efd3a0; }
.hp-thanks .res a:hover { text-decoration:underline; }
.hp-thanks .compute { margin:16px 0 0; font-size:13.5px; color:rgba(226,232,240,.6); }
.hp-thanks .brand { margin-top:auto; width:860px; display:flex; align-items:center; gap:12px; }
.hp-thanks .cover-emblem { width:44px; height:44px; }
.hp-thanks .brand .evenet-wordmark { font-size:30px; }
.hp-thanks .logos { margin-left:auto; display:flex; align-items:center; gap:10px; }
.hp-thanks .logos img { height:38px; }
.hp-thanks .logos a { border:0; }
</style>
