<script setup>
// How the entanglement test is done, on one schematic event (illustration, not data):
// 1 assignment head pairs each b-jet with a lepton, 2 generative head samples the two neutrinos,
// 3 with the event completed, both top quarks are rebuilt and the spins are read from the leptons.
const props = defineProps({ step: { type: Number, default: 0 } })
const O = { x: 132, y: 112 }
const tip = (deg, len) => [O.x + len * Math.cos(deg * Math.PI / 180), O.y + len * Math.sin(deg * Math.PI / 180)]
const vis = [
  { k: 'lp', f: '\\ell^+', a: -62, l: 78, g: 'a' }, { k: 'b', f: 'b', a: -14, l: 96, g: 'a', jet: true },
  { k: 'lm', f: '\\ell^-', a: 152, l: 70, g: 'b' }, { k: 'bb', f: '\\bar b', a: 204, l: 92, g: 'b', jet: true },
].map(v => ({ ...v, t: tip(v.a, v.l), lab: tip(v.a, v.l + 15) }))
const met = { t: tip(84, 62), lab: tip(84, 78) }
const fan = (c, n, seed) => Array.from({ length: n }, (_, i) => { const u = (i / (n - 1) - .5); return tip(c + u * 44, 46 + 16 * Math.sin(i * 2.4 + seed)) })
const nu = fan(54, 8, 1), nub = fan(116, 8, 2.2)
const steps = [
  '<b>Assignment</b>: which b-jet and lepton come from the same top quark',
  '<b>Generation</b>: sample the two neutrino momenta, conditioned on the visible event',
  'Rebuild both top quarks, read the <b>spins</b> from the lepton directions',
]
const chain = ['event completed', 'top quarks rebuilt', 'lepton directions in top rest frames', 'spin correlations']
</script>

<template>
  <div class="nu" :data-step="step">
    <ol><li v-for="(s, i) in steps" :key="i" :class="{ on: step === i + 1, done: step > i + 1 }"><b>{{ i + 1 }}</b><span v-html="s"></span></li></ol>
    <svg viewBox="0 0 520 218" role="img" aria-label="Illustration: pairing visible particles, sampling the neutrinos, rebuilding the top quarks">
      <text class="illus" x="6" y="12">illustration of the method</text>
      <g class="samples">
        <line v-for="(p, i) in nu" :key="'n' + i" class="sa" :x1="O.x" :y1="O.y" :x2="p[0]" :y2="p[1]" :style="{ transitionDelay: i * 60 + 'ms' }" />
        <line v-for="(p, i) in nub" :key="'m' + i" class="sb" :x1="O.x" :y1="O.y" :x2="p[0]" :y2="p[1]" :style="{ transitionDelay: i * 60 + 'ms' }" />
        <foreignObject :x="tip(40, 74)[0] - 10" :y="tip(40, 74)[1] - 11" width="30" height="22"><div class="lab ga"><LaTeX formula="\nu" /></div></foreignObject>
        <foreignObject :x="tip(132, 74)[0] - 16" :y="tip(132, 74)[1] - 11" width="30" height="22"><div class="lab gb"><LaTeX formula="\bar\nu" /></div></foreignObject>
      </g>
      <g class="met">
        <line :x1="O.x" :y1="O.y" :x2="met.t[0]" :y2="met.t[1]" />
        <text :x="met.lab[0]" :y="met.lab[1] + 8" text-anchor="middle">missing momentum</text>
      </g>
      <g v-for="v in vis" :key="v.k" class="vis" :class="['g' + v.g, { jet: v.jet }]">
        <line :x1="O.x" :y1="O.y" :x2="v.t[0]" :y2="v.t[1]" />
        <foreignObject :x="v.lab[0] - 15" :y="v.lab[1] - 11" width="30" height="22"><div class="lab"><LaTeX :formula="v.f" /></div></foreignObject>
      </g>
      <g class="tops">
        <path class="ga" :d="`M${tip(-56, 50)} A50 50 0 0 1 ${tip(-18, 50)}`" />
        <path class="gb" :d="`M${tip(158, 46)} A46 46 0 0 1 ${tip(198, 46)}`" />
        <foreignObject :x="tip(-37, 62)[0] - 12" :y="tip(-37, 62)[1] - 12" width="26" height="24"><div class="lab ga big"><LaTeX formula="t" /></div></foreignObject>
        <foreignObject :x="tip(178, 60)[0] - 16" :y="tip(178, 60)[1] - 12" width="26" height="24"><div class="lab gb big"><LaTeX formula="\bar t" /></div></foreignObject>
      </g>
      <circle :cx="O.x" :cy="O.y" r="3.5" class="origin" />
      <g class="chain">
        <g v-for="(c, i) in chain" :key="c" :style="{ transitionDelay: i * 180 + 'ms' }">
          <rect x="292" :y="14 + i * 44" width="222" height="28" rx="6" />
          <text x="403" :y="32 + i * 44" text-anchor="middle">{{ c }}</text>
          <path v-if="i" :d="`M403 ${i * 44 - 1} v12 m-4 -5 l4 5 l4 -5`" />
        </g>
        <foreignObject x="262" y="188" width="282" height="28"><div class="delta">entangled if <LaTeX formula="\Delta = |C_{kk}+C_{rr}| - C_{nn} - 1 > 0" /></div></foreignObject>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.nu { display:flex; flex-direction:column; gap:2px; }
ol { display:grid; gap:3px; list-style:none; margin:0; padding:0; }
ol li { display:flex; align-items:center; gap:9px; margin:0; padding:3px 10px; border:1.3px solid transparent; border-radius:7px; font-size:14px; line-height:1.25; white-space:nowrap; color:var(--model-muted); transition:all .35s; }
ol li::before { display:none; }
ol li > b { flex:none; width:19px; height:19px; border-radius:50%; background:var(--model-muted); color:var(--model-bg); font-size:12px; line-height:19px; text-align:center; transition:background .35s; }
ol li.on { border-color:var(--model-accent); background:var(--model-panel); color:var(--model-fg); }
ol li.on > b { background:var(--model-accent); }
ol li.done { color:var(--model-fg); }
ol li.on :deep(span b) { color:var(--model-accent); }
svg { display:block; width:100%; height:auto; overflow:visible; --ga:var(--task-cls); --gb:var(--task-asg); }
text { font-family:inherit; font-size:11.5px; fill:var(--model-muted); }
.illus { font-size:10.5px; font-style:italic; }
.lab { font-size:14px; line-height:22px; text-align:center; color:var(--model-fg); transition:color .4s; }
.lab.big { font-size:17px; font-weight:700; }
.lab.ga { color:var(--ga); } .lab.gb { color:var(--gb); }
.origin { fill:var(--model-fg); }
.vis line { stroke:var(--model-fg); stroke-width:2.4; stroke-linecap:round; transition:stroke .45s; }
.vis.jet line { stroke-width:6; opacity:.75; }
.met line { stroke:var(--model-muted); stroke-width:2; stroke-dasharray:5 4; transition:opacity .4s; }
.nu:not([data-step="0"]) .vis.ga line { stroke:var(--ga); } .nu:not([data-step="0"]) .vis.ga .lab { color:var(--ga); }
.nu:not([data-step="0"]) .vis.gb line { stroke:var(--gb); } .nu:not([data-step="0"]) .vis.gb .lab { color:var(--gb); }
.tops { opacity:0; transition:opacity .45s; }
.nu:not([data-step="0"]) .tops { opacity:1; }
.tops path { fill:none; stroke-width:1.6; stroke-dasharray:3 3; } .tops .ga { stroke:var(--ga); } .tops .gb { stroke:var(--gb); }
.samples line { stroke-width:1.5; stroke-linecap:round; opacity:0; transition:opacity .35s; }
.samples .sa { stroke:var(--ga); } .samples .sb { stroke:var(--gb); }
.samples foreignObject { opacity:0; transition:opacity .4s .4s; }
[data-step="2"] .samples line, [data-step="3"] .samples line { opacity:.55; }
[data-step="2"] .samples foreignObject, [data-step="3"] .samples foreignObject { opacity:1; }
[data-step="2"] .met line, [data-step="3"] .met line { opacity:.35; }
.chain > g, .chain > foreignObject { opacity:0; transition:opacity .45s; }
[data-step="3"] .chain > g, [data-step="3"] .chain > foreignObject { opacity:1; }
[data-step="3"] .chain > foreignObject { transition-delay:.8s; }
.chain rect { fill:var(--model-panel); stroke:var(--model-line); stroke-width:1.2; }
.chain text { font-size:12px; fill:var(--model-fg); }
.chain path { fill:none; stroke:var(--model-accent); stroke-width:1.5; }
.delta { font-size:12px; line-height:26px; text-align:center; color:var(--model-accent); font-weight:650; white-space:nowrap; }
</style>
