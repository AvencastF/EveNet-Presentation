<script setup lang="ts">
// The chain of a collider experiment in production order, top to bottom.
// The gold block (particles in matter -> detector signals) is the proposed next step,
// learned in both directions: simulate (particles -> signals) and reconstruct (signals -> particles).
// Real data enter at the detector signals. EveNet works at the two ends only:
// its input is the analysis objects, and it infers generator-level quantities (neutrinos, assignment).
const steps = [
  { g: 'gen', name: 'Hard scattering', note: 'matrix element' },
  { g: 'gen', name: 'Shower and hadronization', note: 'Pythia, Herwig' },
  { g: 'truth', name: 'Stable particles', note: 'generator level', tag: 'infers' },
  { g: 'det', name: 'Particles in matter', note: 'e.g. Geant4' },
  { g: 'det', name: 'Detector signals', note: 'digitization', data: true },
  { g: 'reco', name: 'Tracks and clusters', note: 'reconstruction' },
  { g: 'reco', name: 'Jets, leptons,', f: 'E_\\mathrm{T}^\\mathrm{miss}', note: 'analysis objects', tag: 'input' },
]
</script>

<template>
  <div class="sc" role="img" aria-label="The chain of a collider experiment from hard scattering to analysis objects. Particles in matter and detector signals form the next step, to be learned in both directions, simulate and reconstruct. Real data enter at the detector signals. EveNet takes analysis objects as input and infers generator-level quantities.">
    <div class="flow"></div>
    <template v-for="(s, i) in steps" :key="i">
      <div class="st" :class="s.g" :style="{ gridRow: i + 1 }">
        <b>{{ s.name }}<template v-if="s.f">&nbsp;<LaTeX :formula="s.f" /></template></b>
        <small>{{ s.note }}</small>
      </div>
      <div v-if="s.data" class="data" :style="{ gridRow: i + 1 }">data</div>
      <div v-if="s.tag" class="tag" :style="{ gridRow: i + 1 }"><span class="evenet-wordmark">EveNet</span> {{ s.tag }}</div>
    </template>
    <div class="both">
      <span class="dn">simulate</span>
      <span class="up">reconstruct</span>
    </div>
  </div>
</template>

<style scoped>
.sc { display:grid; grid-template-columns:34px minmax(0,1fr) 96px; grid-template-rows:repeat(7, 26px); margin-top:8px; font-size:13px; }
.flow { grid-column:1; grid-row:1 / 8; position:relative; }
.flow::before { content:''; position:absolute; top:8px; bottom:8px; left:10px; width:1.5px; background:rgba(236,238,241,.35); }
.flow::after { content:''; position:absolute; bottom:2px; left:6.5px; border-left:4.5px solid transparent; border-right:4.5px solid transparent; border-top:7px solid rgba(236,238,241,.45); }
.data { grid-column:1; position:relative; z-index:1; align-self:center; justify-self:start; margin-left:-6px; padding:0 4px; font-size:9.5px; font-weight:700; letter-spacing:.08em; text-transform:uppercase; color:var(--blue); background:var(--paper); border:1px solid var(--blue); border-radius:3px; line-height:14px; }
.st { grid-column:2; display:flex; align-items:baseline; justify-content:space-between; gap:10px; padding:0 10px; border-bottom:1px solid var(--hairline); line-height:25px; white-space:nowrap; min-width:0; }
.st b { font-weight:600; color:var(--ink); }
.st small { font-size:11px; color:var(--muted); }
.st.gen b { opacity:.85; }
.st.det { background:rgba(230,189,110,.10); border-left:2px solid var(--gold); }
.st.det b { color:var(--gold); }
.st.det small { color:var(--champagne); opacity:.8; }
.tag { grid-column:3; align-self:center; padding-left:12px; font-size:11px; font-weight:600; color:var(--muted); white-space:nowrap; }
.tag .evenet-wordmark { font-size:12.5px; font-weight:700; }
.both { grid-column:3; grid-row:4 / 6; position:relative; display:flex; flex-direction:column; justify-content:center; gap:5px; padding-left:20px; font-size:10.5px; font-weight:650; letter-spacing:.06em; text-transform:uppercase; color:var(--gold); }
.both::before { content:''; position:absolute; left:5px; top:5px; bottom:5px; width:7px; border:1.5px solid var(--gold); border-left:0; }
.both .dn::after { content:' \25BE'; }
.both .up::before { content:'\25B4\00a0'; }
</style>
