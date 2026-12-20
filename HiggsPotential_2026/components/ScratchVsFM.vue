<script setup>
// Two ways to use the same network: trained from scratch per task, or pretrained once and adapted. step 0: scratch; 1: + foundation model.
const props = defineProps({ step: { type: Number, default: 9 } })
const tasks = ['Search A', 'Search B', 'Neutrinos', 'Measurement']
</script>

<template>
  <svg class="svf" viewBox="0 0 520 300" role="img" aria-label="Top: a task-specific network is trained from scratch for each task on its own data. Bottom: a foundation model is pretrained once on broad data and adapted to many tasks.">
    <defs><marker id="svf-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ah" /></marker></defs>
    <text x="0" y="14" class="h">Task-specific network, e.g. a transformer classifier</text>
    <g v-for="(t, i) in tasks.slice(0, 3)" :key="'s' + t">
      <rect x="0" :y="26 + i * 36" width="120" height="26" rx="5" class="d" /><text x="60" :y="43 + i * 36" text-anchor="middle" class="tx">data for {{ t }}</text>
      <line x1="124" :y1="39 + i * 36" x2="196" :y2="39 + i * 36" class="ln" marker-end="url(#svf-a)" />
      <text x="160" :y="34 + i * 36" text-anchor="middle" class="sm">from scratch</text>
      <rect x="200" :y="26 + i * 36" width="110" height="26" rx="13" class="t" /><text x="255" :y="43 + i * 36" text-anchor="middle" class="tx">{{ t }}</text>
    </g>
    <text x="330" y="64" class="note">one model per task,</text><text x="330" y="80" class="note">nothing shared</text>

    <g class="fm" :class="{ on: step >= 1 }">
      <line x1="0" x2="520" y1="144" y2="144" class="sep" />
      <text x="0" y="168" class="h hb">Foundation model: the same kind of network, used differently</text>
      <rect x="0" y="196" width="120" height="74" rx="6" class="bd" />
      <text x="60" y="226" text-anchor="middle" class="tx b">broad data</text>
      <text x="60" y="244" text-anchor="middle" class="sm">many processes</text>
      <line x1="124" y1="233" x2="176" y2="233" class="lnb" marker-end="url(#svf-a)" />
      <rect x="180" y="208" width="104" height="50" rx="8" class="pm" />
      <text x="232" y="230" text-anchor="middle" class="tx w">pretrain</text><text x="232" y="247" text-anchor="middle" class="tx w">once</text>
      <g v-for="(t, i) in tasks" :key="'f' + t">
        <path :d="`M284,233 C 320,233 330,${190 + i * 28} 370,${190 + i * 28}`" class="lnb flow" marker-end="url(#svf-a)" :style="{ animationDelay: i * 0.15 + 's' }" />
        <rect x="374" :y="178 + i * 28" width="110" height="24" rx="12" class="tb" /><text x="429" :y="194 + i * 28" text-anchor="middle" class="tx">{{ t }}</text>
      </g>
      <text x="330" y="296" text-anchor="middle" class="sm b2">adapt, with little data</text>
    </g>
  </svg>
</template>

<style scoped>
.svf { display:block; width:100%; height:auto; overflow:visible; }
.h { font-size:13px; font-weight:700; fill:var(--ink); }
.hb { fill:var(--sjtu); }
.tx { font-size:11.5px; fill:var(--ink); }
.tx.b { font-size:13px; font-weight:700; fill:var(--sjtu); }
.tx.w { font-size:12.5px; font-weight:700; fill:var(--paper); }
.sm { font-size:10.5px; fill:var(--muted); }
.b2 { fill:var(--sjtu); font-weight:600; }
.note { font-size:12px; fill:var(--muted); font-style:italic; }
.d { fill:var(--paper); stroke:var(--hairline); }
.t { fill:color-mix(in srgb, var(--muted) 10%, var(--paper)); stroke:var(--hairline); }
.ln { stroke:var(--muted); stroke-width:1.2; }
.ah { fill:var(--muted); }
.sep { stroke:var(--hairline); stroke-dasharray:3 4; }
.bd { fill:color-mix(in srgb, var(--sjtu) 8%, var(--paper)); stroke:var(--sjtu); stroke-width:1.3; }
.pm { fill:var(--sjtu); }
.lnb { fill:none; stroke:var(--sjtu); stroke-width:1.4; }
.tb { fill:var(--paper); stroke:var(--sjtu); stroke-width:1.2; }
.fm { opacity:0; transition:opacity .7s ease; }
.fm.on { opacity:1; }
.fm.on .flow { stroke-dasharray:120; stroke-dashoffset:120; animation:draw .9s ease forwards; }
@keyframes draw { to { stroke-dashoffset:0; } }
</style>
