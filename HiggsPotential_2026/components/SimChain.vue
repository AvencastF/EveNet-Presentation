<script setup lang="ts">
// The simulation chain of a collider experiment, read in both directions.
// Forward (down) is simulation, inverse (up) is reconstruction and inference.
// Rows 4 and 5 (particles in matter, detector signals) are the proposed next step;
// the bracket marks the span EveNet covers today (analysis objects <-> truth).
const steps = [
  { g: 'gen', name: 'Hard scattering', note: 'matrix element' },
  { g: 'gen', name: 'Shower and hadronization', note: 'Pythia, Herwig' },
  { g: 'truth', name: 'Stable particles', note: 'truth record' },
  { g: 'det', name: 'Particles in matter', note: 'e.g. Geant4' },
  { g: 'det', name: 'Detector signals', note: 'digitization, pile-up' },
  { g: 'reco', name: 'Tracks and clusters', note: 'reconstruction' },
  { g: 'reco', name: 'Jets, leptons,', f: 'E_\\mathrm{T}^\\mathrm{miss}', note: 'analysis objects' },
]
</script>

<template>
  <div class="sc" role="img" aria-label="Simulation chain from hard scattering to analysis objects, simulated downward and reconstructed upward; particles in matter and detector signals marked as the next step; EveNet spans analysis objects to the truth record">
    <div class="ar fwd"><span>simulate</span></div>
    <div class="ar inv"><span>reconstruct</span></div>
    <div v-for="(s, i) in steps" :key="i" class="st" :class="s.g" :style="{ gridRow: i + 1 }">
      <b>{{ s.name }}<template v-if="s.f">&nbsp;<LaTeX :formula="s.f" /></template></b>
      <small>{{ s.note }}</small>
    </div>
    <div class="nx"><span>next</span></div>
    <div class="ev">
      <span class="evenet-wordmark">EveNet</span>
      <small>today</small>
    </div>
  </div>
</template>

<style scoped>
.sc { display:grid; grid-template-columns:18px 18px minmax(0,1fr) 18px 58px; grid-template-rows:repeat(7, 26px); column-gap:0; margin-top:8px; font-size:13px; }
.ar { grid-row:1 / 8; position:relative; display:flex; align-items:center; justify-content:center; }
.ar::before { content:''; position:absolute; top:6px; bottom:6px; left:50%; width:1.5px; transform:translateX(-50%); }
.ar::after { content:''; position:absolute; left:50%; width:0; height:0; border-left:4.5px solid transparent; border-right:4.5px solid transparent; transform:translateX(-50%); }
.ar span { position:relative; writing-mode:vertical-rl; font-size:9.5px; font-weight:650; letter-spacing:.12em; text-transform:uppercase; background:var(--paper); padding:5px 0; }
.fwd { grid-column:1; } .fwd::before { background:var(--gold); } .fwd::after { bottom:0; border-top:7px solid var(--gold); } .fwd span { color:var(--gold); transform:rotate(180deg); }
.inv { grid-column:2; } .inv::before { background:var(--blue); } .inv::after { top:0; border-bottom:7px solid var(--blue); } .inv span { color:var(--blue); }
.st { grid-column:3; display:flex; align-items:baseline; justify-content:space-between; gap:10px; padding:0 10px; margin-left:8px; border-bottom:1px solid var(--hairline); line-height:25px; white-space:nowrap; min-width:0; }
.st b { font-weight:600; color:var(--ink); }
.st small { font-size:11px; color:var(--muted); }
.st.gen b { color:var(--fg-1, var(--ink)); opacity:.85; }
.st.truth { border-left:2px solid var(--muted); }
.st.det { background:rgba(230,189,110,.10); border-left:2px solid var(--gold); }
.st.det b { color:var(--gold); }
.st.det small { color:var(--champagne); opacity:.8; }
.nx { grid-column:4; grid-row:4 / 6; position:relative; }
.nx::before { content:''; position:absolute; left:4px; top:5px; bottom:5px; width:6px; border:1.5px solid var(--gold); border-left:0; }
.nx span { position:absolute; left:13px; top:50%; transform:translateY(-50%) rotate(90deg); transform-origin:left center; display:none; }
.ev { grid-column:5; grid-row:3 / 8; position:relative; display:flex; flex-direction:column; justify-content:center; padding-left:12px; font-size:12.5px; font-weight:700; line-height:1.15; }
.ev::before { content:''; position:absolute; left:2px; top:8px; bottom:8px; width:7px; border:1.5px solid var(--mine, #ef93ab); border-left:0; opacity:.8; }
.ev small { font-size:10.5px; font-weight:500; color:var(--muted); }
</style>
