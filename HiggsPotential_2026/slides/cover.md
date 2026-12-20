---
class: hp-cover
transition: fade
---

<NJUChapterScene scene="foundation" />

<div class="cover">
  <p class="cover-kicker">Plenary: AI</p>
  <h1 class="cover-title">Foundation Models<br>in High Energy Physics</h1>
  <p class="cover-lead">The landscape at the LHC, and <span class="evenet-wordmark">EveNet</span>: an event-level foundation model</p>

  <div class="cover-divider neon-hr" />

  <p class="cover-author">Yulei Zhang</p>
  <p class="cover-affil">University of Washington</p>
  <p class="cover-meta">Higgs Potential 2026, IHEP Beijing, 21 December 2026</p>

  <div class="cover-identity">
    <img src="/evenet-logo-gold.svg" class="cover-emblem" alt="EveNet emblem">
    <a href="https://doi.org/10.1038/s42256-026-01322-9" class="cover-link"><span class="evenet-wordmark">EveNet</span> in <em>Nature Machine Intelligence</em> 8 (2026) 1682</a>
  </div>
</div>

<style>
.slidev-layout.hp-cover { background:#0c0d0f !important; padding:56px 60px; font-family:var(--font); }
.slidev-layout.hp-cover::before { display:none; }
.hp-cover .cover { position:relative; display:flex; flex-direction:column; align-items:flex-start; max-width:600px; height:100%; }
.hp-cover .cover-kicker { margin:0 0 14px; font-size:11.5px; font-weight:700; letter-spacing:.2em; text-transform:uppercase; color:var(--gold); }
.hp-cover .cover-title { margin:0; font-size:50px !important; line-height:1.04 !important; font-weight:560 !important; letter-spacing:-.045em !important; color:#f2f3f5; }
.hp-cover .cover-lead { margin:18px 0 0; opacity:1; max-width:540px; font-size:20px; line-height:1.38; font-weight:400; color:rgba(226,232,240,.82); }
.hp-cover .cover-divider { width:min(100%, 520px); margin:26px 0 18px; }
.hp-cover .cover-author { margin:0; font-size:21px; font-weight:650; color:var(--champagne); }
.hp-cover .cover-affil { margin:3px 0 0; font-size:15.5px; color:rgba(226,232,240,.78); }
.hp-cover .cover-meta { margin:12px 0 0; font-size:15px; letter-spacing:.01em; color:rgba(226,232,240,.66); }
.hp-cover .cover-identity { margin-top:auto; display:flex; align-items:center; gap:12px; padding:6px 12px 6px 0; }
.hp-cover .cover-emblem { width:34px; height:34px; flex:none; }
.hp-cover .cover-link { font-size:14px; color:rgba(240,241,243,.86); text-decoration:none; border:0; }
.hp-cover .cover-link em { color:#efd3a0; font-weight:550; }
.hp-cover .cover-link:hover { text-decoration:underline; }
</style>

<!--
Thank you for the invitation. In twenty minutes: first, what a foundation model is and where the HEP community stands, mainly at the LHC; then one example in detail, EveNet, an event-level foundation model that we pretrained on 500 million simulated collisions.
-->
