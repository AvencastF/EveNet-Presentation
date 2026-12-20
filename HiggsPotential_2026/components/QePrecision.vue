<script setup>
// Relative precision on Delta against training-set size (EveNet paper, Fig. 5a). Lower is better.
const X = [70, 205, 340], sizes = ['1.5%', '15%', '150%']
const y = v => 30 + (6.6 - v) / (6.6 - 3) * 190
const series = [
  { k: 'scratch', n: 'no pretraining', v: [5.58, 3.95, 3.44] },
  { k: 'ssl', n: 'SSL only', v: [6.20, 3.94, 3.55] },
  { k: 'full', n: 'pretrained', v: [3.88, 3.37, 3.33] },
]
const d = s => s.v.map((v, i) => `${i ? 'L' : 'M'}${X[i]} ${y(v).toFixed(1)}`).join(' ')
</script>

<template>
  <svg class="qe" viewBox="0 0 470 270" role="img" aria-label="Relative precision on the entanglement observable against training-set size for three models">
    <g class="grid"><g v-for="t in [3, 4, 5, 6]" :key="t"><line x1="48" x2="372" :y1="y(t)" :y2="y(t)" /><text x="40" :y="y(t) + 4" text-anchor="end">{{ t }}%</text></g></g>
    <line class="ref" x1="48" x2="372" :y1="y(5.26)" :y2="y(5.26)" />
    <text class="reflabel" x="372" :y="y(5.26) - 6" text-anchor="end">published reference: 5.26%</text>
    <g v-for="s in series" :key="s.k" :class="s.k">
      <path :d="d(s)" pathLength="1" />
      <circle v-for="(v, i) in s.v" :key="i" :cx="X[i]" :cy="y(v)" r="4.5" />
      <text :x="X[2] + 12" :y="y(s.v[2]) + (s.k === 'full' ? 20 : s.k === 'ssl' ? -12 : 4)" class="name">{{ s.n }}{{ s.k === 'full' ? ': 3.33%' : '' }}</text>
    </g>
    <text class="num" :x="X[0] - 8" :y="y(3.88) + 17" text-anchor="middle">3.88%</text>
    <text v-for="(t, i) in sizes" :key="t" :x="X[i]" y="243" text-anchor="middle" class="tick">{{ t }}</text>
    <text x="205" y="264" text-anchor="middle" class="axis">training events, relative to 1 million</text>
    <text transform="translate(11 125) rotate(-90)" text-anchor="middle" class="axis">relative uncertainty on the observable</text>
  </svg>
</template>

<style scoped>
.qe { display:block; width:100%; height:auto; overflow:visible; }
text { font-family:inherit; fill:var(--model-muted); font-size:12px; }
.grid line { stroke:var(--model-line); stroke-width:1; }
.ref { stroke:var(--model-accent); stroke-width:1.5; stroke-dasharray:5 4; }
.reflabel { fill:var(--model-accent); font-style:italic; }
path { fill:none; stroke-width:2.4; stroke-linejoin:round; stroke-dasharray:1; animation:draw 1.1s .2s both ease-out; }
@keyframes draw { from { stroke-dashoffset:1; } to { stroke-dashoffset:0; } }
.scratch path { stroke:var(--task-asg); } .scratch circle { fill:var(--task-asg); } .scratch .name { fill:var(--task-asg); }
.ssl path { stroke:var(--model-muted); } .ssl circle { fill:var(--model-muted); }
.full path { stroke:var(--task-cls); stroke-width:3.2; } .full circle { fill:var(--task-cls); } .full .name { fill:var(--task-cls); font-weight:700; }
.name { font-size:12.5px; font-weight:600; }
.num { fill:var(--task-cls); font-size:13px; font-weight:700; }
.tick { font-size:13px; fill:var(--model-fg); }
.axis { font-size:12px; }
</style>
