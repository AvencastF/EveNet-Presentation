---
layout: model
part: 2
clicks: 3
---

# Test 2: real collision data

::subtitle::

Rediscovering <LaTeX formula="\Upsilon\to\mu^+\mu^-" /> in CMS Open Data: same data and strategy as the published analysis, with our model in place of theirs

::stage::

<div class="datapage">
<BumpHunt :step="$clicks" />
<div class="side">
<div class="facts" :class="{ off: $clicks >= 3 }">
<p class="badge">Real data</p>

- **Why here?** <LaTeX formula="\Upsilon" /> produced *inside jets*
  - non-isolated muons: standard selections do not look
- **Huge background, no simulation used**
  - in the plain mass spectrum: a <LaTeX formula="1.6\,\sigma" /> hint
  - background learned from the sidebands, in data
- **Weakly supervised anomaly search**
  - method and data of <a href="https://doi.org/10.1103/vvv3-5kkl">PRL 135 (2025) 021902</a>

</div>
<div class="result" :class="{ on: $clicks >= 3 }">
<figure><img src="/ad_mass_distribution.svg" alt="Dimuon mass spectrum in CMS data with the learned background; the Upsilon peaks emerge as the selection tightens"><figcaption>CMS data. Top: tighter and tighter selection. Bottom: weighted spectrum minus background.</figcaption></figure>
<p class="sh">Median local significance</p>
<ResonanceBars />
</div>
</div>
</div>

::message::

Pretrained only on simulation, it **works on real data**: <LaTeX formula="7.6\,\sigma" /> against <LaTeX formula="6.4\,\sigma" /> published, and <LaTeX formula="1.5\,\sigma" /> without pretraining

<style>
.datapage { display:grid; grid-template-columns:1fr 330px; gap:30px; align-items:start; height:100%; }
.datapage > :first-child { transform:scale(.95); transform-origin:top left; }
.datapage .side { position:relative; height:100%; }
.datapage .facts, .datapage .result { position:absolute; inset:0; transition:opacity .5s; }
.datapage .facts { padding-top:4px; }
.datapage .facts.off { opacity:0; pointer-events:none; }
.datapage .result { opacity:0; }
.datapage .result.on { opacity:1; transition-delay:.6s; }
.datapage .badge { display:inline-block; margin:0 0 14px; padding:3px 12px; border-radius:5px; background:var(--task-ssl); color:var(--paper); font-size:13px; font-weight:750; letter-spacing:.1em; text-transform:uppercase; }
.datapage .facts li { font-size:15.5px !important; margin-bottom:10px !important; }
.datapage .facts ul ul li { font-size:13.5px !important; margin-bottom:2px !important; }
.datapage .result figure img { width:auto; height:178px; margin:0 auto; }
.datapage .result .sh { margin:8px 0 2px; font-size:11px; font-weight:650; letter-spacing:.08em; text-transform:uppercase; color:var(--muted); }
.datapage .result figcaption { margin-top:3px; font-size:11px; }
</style>

<!--
Test two: is a model pretrained only on simulation of any use on real collisions?

CMS Open Data: real dimuon events, looking for the Upsilon produced inside jets, with non-isolated muons. The background is enormous; in the plain spectrum the Upsilon is a 1.6 sigma hint. This is a published weakly supervised analysis, meaning the classifier is trained data against data, with no signal model and no simulation. We keep its data and strategy and replace the model.

We choose a signal window, with sidebands on either side.

[click] The generative head is trained on real events in the sidebands: it learns what background looks like.

[click] It then generates events inside the window: what the window should contain if there is nothing there.

[click] A classifier separates real window events from generated ones; its output weights each event. The background is suppressed and the peaks appear.

Pretrained EveNet: 7.6 sigma, against 6.4 for the published analysis. The self-supervised stage alone already gives 7.4. From scratch, the same network gives 1.5. This is a rediscovery, not a discovery, but it is real data.
-->
