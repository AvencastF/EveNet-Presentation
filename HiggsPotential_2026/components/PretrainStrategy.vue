<script setup>
// Pretraining slide, after the IML 2026 layout: the corpus on the left, the training variants on the right.
// Shares of the 500 million retained events: EveNet paper, Methods.
const data = [
  ['\\text{QCD}', 3.47], ['t\\bar t', 12.87], ['t\\bar tW', 11.41], ['t\\bar tZ', 10.27], ['W+\\text{jets}', 8.90],
  ['Z+\\text{jets}', 9.75], ['WW', 11.93], ['ZZ', 6.48], ['WZ', 12.16], ['H\\to WW^*', 12.75],
]
const tones = ['var(--model-muted)', 'var(--task-cls)', 'var(--task-asg)', 'var(--task-seg)', 'var(--task-ssl)', 'var(--task-sup)']
const C = { x: 170, y: 104 }, R = 76, r = 44
const pt = (a, rad) => [C.x + rad * Math.sin(a), C.y - rad * Math.cos(a)]
let acc = 0
const slices = data.map(([f, v], i) => {
  const a0 = acc / 100 * 2 * Math.PI, a1 = (acc += v) / 100 * 2 * Math.PI, am = (a0 + a1) / 2
  const [x0, y0] = pt(a0, R), [x1, y1] = pt(a1, R), [x2, y2] = pt(a1, r), [x3, y3] = pt(a0, r), [lx, ly] = pt(am, R + 9)
  return { f, v, lx, ly, right: Math.sin(am) >= 0, fill: tones[i === 0 ? 0 : 1 + (i - 1) % 5], soft: i > 5,
    d: `M${x0} ${y0} A${R} ${R} 0 0 1 ${x1} ${y1} L${x2} ${y2} A${r} ${r} 0 0 0 ${x3} ${y3} Z` }
})
const stages = [
  { k: 'ssl', name: 'Stage 1: self-supervised', model: 'EveNet-SSL', heads: [['ssl', 'Self-supervised generation']],
    text: 'Hide parts of each event and recover them: no labels needed.' },
  { k: 'full', name: 'Stage 2: add physics supervision', model: 'EveNet-Full', heads: [['cls', 'Classification'], ['ssl', 'Self-supervised generation'], ['sup', 'Supervised generation']],
    text: 'Name the process, and generate the particles that were not detected.' },
  { k: 'cls', name: 'The control: no pretraining', model: 'No pretraining', heads: [],
    text: 'The same network, trained on each task alone. Every result that follows is compared with it.' },
]
</script>

<template>
  <div class="pretrain">
    <section class="card">
      <h2>Pretraining corpus</h2>
      <svg viewBox="0 0 340 208" role="img" aria-label="Shares of ten Standard Model processes in the pretraining sample">
        <path v-for="s in slices" :key="s.f" :d="s.d" :fill="s.fill" :style="{ opacity: s.soft ? .55 : .9 }" />
        <text :x="C.x" :y="C.y - 1" text-anchor="middle" class="big">500M</text>
        <text :x="C.x" :y="C.y + 15" text-anchor="middle" class="sub">events</text>
        <foreignObject v-for="s in slices" :key="'l' + s.f" :x="s.right ? s.lx : s.lx - 96" :y="s.ly - 11" width="96" height="22">
          <div class="lab" :style="{ textAlign: s.right ? 'left' : 'right' }"><LaTeX :formula="s.f" /></div>
        </foreignObject>
      </svg>
      <div class="facts">
        <p><b>10 Standard Model process categories</b></p>
        <p><b>500 million events</b>, selected from 3 billion</p>
        <p><b>A generic detector</b>, not a specific experiment</p>
      </div>
      <p class="scratch">Simulation gives what data cannot: the true process and the undetected particles of every event.</p>
    </section>

    <section class="card">
      <h2>Two stages, and the control</h2>
      <div v-for="s in stages" :key="s.k" class="step" :class="s.k">
        <header><span>{{ s.name }}</span><b><EveText :text="s.model" /></b></header>
        <div class="heads"><i v-for="[c, n] in s.heads" :key="n" :style="{ '--c': `var(--task-${c})` }">{{ n }}</i></div>
        <p>{{ s.text }}</p>
      </div>
    </section>
  </div>
</template>

<style scoped>
.pretrain { display:grid; grid-template-columns:1fr 1.08fr; gap:22px; height:100%; align-items:stretch; }
.card { display:flex; flex-direction:column; padding:14px 18px 13px; border:1.5px solid var(--model-line); border-radius:9px; background:var(--model-panel); min-height:0; }
.pretrain .card h2 { margin:0 0 6px; font-size:21px; font-weight:650; letter-spacing:-.02em; text-transform:none; color:var(--model-fg); }
svg { display:block; width:100%; height:218px; overflow:visible; }
text { font-family:inherit; fill:var(--model-fg); }
.big { font-size:21px; font-weight:700; letter-spacing:-.03em; }
.sub { font-size:11px; fill:var(--model-muted); }
.lab { font-size:12.5px; line-height:22px; color:var(--model-fg); white-space:nowrap; }
.facts { margin:6px 0 0; padding:9px 12px; display:grid; gap:5px; border:1px solid var(--model-line); border-radius:7px; background:var(--model-bg); }
.facts p { position:relative; padding-left:19px; margin:0; font-size:14.5px; line-height:1.3; font-weight:400; }
.facts p::before { content:''; position:absolute; left:2px; top:.3em; width:8px; height:4px; border-left:2px solid var(--task-cls); border-bottom:2px solid var(--task-cls); transform:rotate(-45deg); background:none; }
.facts b { font-weight:650; color:var(--model-fg); }
.facts b.hot { color:var(--model-accent); }
.scratch { margin:auto 0 0; padding-top:8px; font-size:13.5px; color:var(--model-muted); }
.scratch b { color:var(--model-fg); font-weight:650; }

.step { flex:1; display:flex; flex-direction:column; justify-content:center; padding:8px 11px 9px; margin-top:8px; border:1.5px solid var(--edge); border-left-width:4px; border-radius:7px; background:var(--model-bg); }
.step.ssl { --edge:var(--task-ssl); } .step.full { --edge:var(--task-cls); } .step.cls { --edge:var(--model-line); }
.step header { display:flex; align-items:baseline; justify-content:space-between; gap:12px; }
.step header span { font-size:15.5px; font-weight:650; color:var(--model-fg); }
.step header b { font-size:14.5px; font-weight:700; font-variant:small-caps; letter-spacing:.02em; color:var(--edge); white-space:nowrap; }
.step.cls header b { color:var(--model-muted); }
.heads { display:flex; flex-wrap:wrap; gap:6px; margin:6px 0 5px; }
.heads i { padding:1px 8px; border:1.3px solid var(--c); border-radius:5px; font-size:12.5px; font-style:normal; font-weight:650; color:var(--c); background:color-mix(in srgb, var(--c) 8%, transparent); white-space:nowrap; }
.step p { margin:0; font-size:13.5px; line-height:1.3; color:var(--model-muted); }
</style>
