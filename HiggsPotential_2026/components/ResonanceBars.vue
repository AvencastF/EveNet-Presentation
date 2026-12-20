<script setup>
// Median local significance in the opposite-sign test (EveNet paper, Fig. 3a); bars are the central 68% of pseudo-experiments.
const rows = [
  ['EveNet', 7.6, .4, 'full'], ['EveNet, self-supervised only', 7.4, .4, 'ssl'], ['EveNet, no pretraining', 1.5, .2, 'scratch'],
]
const max = 9
</script>

<template>
  <div class="bars">
    <div v-for="([n, v, e, k], i) in rows" :key="n" class="row" :class="k" :style="{ '--w': v / max * 100 + '%', '--e0': (v - e) / max * 100 + '%', '--e1': (2 * e) / max * 100 + '%', '--d': i * .12 + 's' }">
      <span class="name"><EveText :text="n" /></span>
      <span class="track"><i></i><b></b></span>
      <span class="val"><LaTeX :formula="`${v.toFixed(1)}\\pm${e.toFixed(1)}\\,\\sigma`" /></span>
    </div>
    <span class="ref" :style="{ '--x': 6.4 / max * 100 + '%' }"><em>published reference: <LaTeX formula="6.4\,\sigma" /></em></span>
  </div>
</template>

<style scoped>
.bars { position:relative; display:grid; gap:5px; padding:18px 0 2px; }
.row { display:grid; grid-template-columns:1fr auto; grid-template-areas:'n v' 't t'; align-items:baseline; column-gap:10px; row-gap:1px; font-size:13.5px; line-height:1.2; }
.name { grid-area:n; } .val { grid-area:v; } .track { grid-area:t; }
.name { font-weight:600; white-space:nowrap; font-size:.86em; }
.track { position:relative; height:9px; background:var(--model-panel); border-radius:3px; }
.track i { position:absolute; inset:0 auto 0 0; width:var(--w); border-radius:3px; background:var(--model-muted); animation:grow .8s var(--d) both cubic-bezier(.3,.8,.3,1); }
.full .track i { background:var(--task-cls); } .ssl .track i { background:var(--task-cls); opacity:.6; }
.track b { position:absolute; top:50%; left:var(--e0); width:var(--e1); height:2px; margin-top:-1px; background:var(--model-fg); }
.val { font-size:12.5px; white-space:nowrap; }
.full .name, .full .val { color:var(--task-cls); font-weight:700; }
.ref { position:absolute; top:0; bottom:0; left:0; right:0; pointer-events:none; }
.ref::before { content:''; position:absolute; left:var(--x); top:18px; bottom:0; border-left:1.5px dashed var(--model-accent); }
.ref em { position:absolute; left:var(--x); top:0; transform:translateX(-50%); font-size:12px; font-style:italic; white-space:nowrap; color:var(--model-accent); }
@keyframes grow { from { width:0; } }
</style>
