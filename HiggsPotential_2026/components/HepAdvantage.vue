<script setup>
// From the Faculty Application forum deck (HepVsWorld).
// Contrast: what industry world models lack, and what high-energy physics has.
const rows = [
  ['Real data', 'scarce, slow and costly to record', 'large datasets, recorded and calibrated'],
  ['Simulation', 'approximate', 'physics-based, tuned and validated on data for decades'],
  ['Truth labels', 'expensive, often by hand', 'exact, in every simulated event'],
  ['Sim vs reality', 'the sim-to-real gap, hard to measure', 'measured, carried as a systematic'],
]
</script>

<template>
  <div class="vs">
    <p class="hd"><span></span><span>World models</span><span class="hep">High-energy physics</span></p>
    <p v-for="(r, i) in rows" :key="r[0]" class="r" :style="{ animationDelay: (0.25 + i * 0.25) + 's' }"><b>{{ r[0] }}</b><span class="w">{{ r[1] }}</span><span class="hep">{{ r[2] }}</span></p>
  </div>
</template>

<style scoped>
.vs { display:grid; }
.vs p { margin:0; display:grid; grid-template-columns:88px 0.9fr 1.15fr; gap:10px; align-items:center; }
.hd { padding-bottom:4px; border-bottom:1px solid var(--muted); font-size:10.5px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; color:var(--muted); }
.hd .hep { color:var(--sjtu); }
.r { padding:4px 0; border-bottom:1px solid var(--hairline); font-size:12px; line-height:1.3; opacity:0; animation:in .5s forwards; }
.r b { font-size:12.5px; color:var(--ink); }
.r .w { color:var(--muted); }
.r .hep { padding:3px 8px; border-radius:6px; font-weight:600; color:var(--sjtu); background:color-mix(in srgb, var(--sjtu) 8%, transparent); }
@keyframes in { to { opacity:1; } }
</style>
