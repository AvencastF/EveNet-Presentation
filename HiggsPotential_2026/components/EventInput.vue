<script setup>
// One collision as the model sees it: a set of particle tokens plus a few global quantities.
// step 0: the event, step 1: one token per particle, step 2: the set and the global row ·
// step 3: the tokens gather into the particle cloud exactly where the next slide draws its input.
import { computed } from 'vue'
const props = defineProps({ step: { type: Number, default: 0 } })
const V = { x: 150, y: 178 }
const rows = [{"f": "e^-", "k": "lep", "x": 250.1, "y": 240.5, "c": "M150 178 L256.9 227.9 L241.7 252.3 Z", "v": [0.55, 0.42, 0.3, 0.5], "q": "-", "b": 0, "ry": 64}, {"f": "\\mu^+", "k": "lep", "x": 35.0, "y": 131.5, "c": "M150 178 L30.2 145.9 L41.5 117.9 Z", "v": [0.48, 0.66, 0.82, 0.47], "q": "+", "b": 0, "ry": 101}, {"f": "b\\text{-jet}", "k": "bjet", "x": 192.0, "y": 74.2, "c": "M150 178 L179.0 69.8 L204.3 80.0 Z", "v": [0.86, 0.35, 0.58, 0.9], "q": "", "b": 1, "ry": 138}, {"f": "b\\text{-jet}", "k": "bjet", "x": 109.5, "y": 278.1, "c": "M150 178 L122.0 282.3 L97.6 272.5 Z", "v": [0.7, 0.58, 0.15, 0.74], "q": "", "b": 1, "ry": 175}, {"f": "\\text{jet}", "k": "jet", "x": 268.4, "y": 148.5, "c": "M150 178 L263.9 134.3 L271.1 163.1 Z", "v": [0.4, 0.25, 0.45, 0.38], "q": "", "b": 0, "ry": 212}, {"f": "\\text{jet}", "k": "jet", "x": 53.3, "y": 238.4, "c": "M150 178 L61.4 249.7 L46.7 226.2 Z", "v": [0.33, 0.8, 0.92, 0.36], "q": "", "b": 0, "ry": 249}]
const kind = { lep: 'var(--task-cls)', jet: 'var(--task-asg)', bjet: 'var(--task-sup)' }
const cols = ['p_{\\mathrm{T}}', '\\eta', '\\phi', 'E']
const cx = j => 540 + j * 42
const tagX = [716, 770, 832]
const link = r => `M${r.x} ${r.y} C${(r.x + 400) / 2} ${r.y} 340 ${r.ry} 410 ${r.ry}`
// Next slide (EveNetArchitecture): viewBox 880x370 shown 340px high, so it is drawn at this offset and scale here.
const NEXT = { x: 35.7, y: 6, k: 340 / 370 }
const cloud = Array.from({ length: 24 }, (_, i) => {
  const tx = 80 + Math.cos(i * 2.4) * (18 + i * 1.5), ty = 170 + Math.sin(i * 2.4) * (18 + i * 1.5)
  const row = rows[i % 6], sx = cx(Math.floor(i / 6)) + 15, sy = row.ry
  return { tx, ty, dx: (sx - NEXT.x) / NEXT.k - tx, dy: (sy - NEXT.y) / NEXT.k - ty, c: kind[row.k], d: (i % 6) * .05 + Math.floor(i / 6) * .04 }
})
const captions = [
  'One collision: a handful of reconstructed particles',
  'Each particle becomes one token: momentum, type, charge, tags',
  'An unordered set of any length, a point cloud, plus a few global quantities',
  'This set, with its global quantities, is what enters the model',
]
const caption = computed(() => captions[Math.min(props.step, 3)])
</script>

<template>
  <div class="evin" :class="{ tok: step >= 1, set: step >= 2, go: step >= 3 }">
    <svg viewBox="0 0 880 322" role="img" :aria-label="caption">
      <!-- detector cross-section -->
      <g class="scene">
      <g class="detector">
        <circle v-for="r in [46, 88, 130]" :key="r" :cx="V.x" :cy="V.y" :r="r" />
        <text x="22" y="26" class="label">TRANSVERSE VIEW OF ONE COLLISION</text>
      </g>
      <g v-for="(r, i) in rows" :key="i" class="particle" :style="{ '--c': kind[r.k], '--d': i * .09 + 's' }">
        <path v-if="r.k !== 'lep'" :d="r.c" class="cone" />
        <line :x1="V.x" :y1="V.y" :x2="r.x" :y2="r.y" class="track" pathLength="1" />
        <circle :cx="r.x" :cy="r.y" r="4.5" class="tip" />
        <path :d="link(r)" class="link" pathLength="1" />
        <circle r="3" class="runner"><animateMotion dur="2.8s" :begin="i * .3 + 's'" repeatCount="indefinite" :path="link(r)" /></circle>
      </g>
      <g class="met">
        <line :x1="V.x" :y1="V.y" x2="96" y2="62" />
        <path d="M96 62 l9 4 M96 62 l1 10" />
        <text x="52" y="52" class="small">missing momentum</text>
        <path class="link" pathLength="1" d="M96 62 C200 20 330 302 410 302" />
      </g>
      <circle :cx="V.x" :cy="V.y" r="5" class="vertex" />

      <!-- tokens -->
      <g class="table">
        <text x="412" y="26" class="label">ONE TOKEN PER PARTICLE</text>
        <foreignObject v-for="(c, j) in cols" :key="c" :x="cx(j) - 10" y="30" width="50" height="24"><div class="math head"><LaTeX :formula="c" /></div></foreignObject>
        <text v-for="(t, j) in ['charge', 'b-tag', 'lepton tag']" :key="t" :x="tagX[j]" y="46" text-anchor="middle" class="small">{{ t }}</text>
        <g v-for="(r, i) in rows" :key="i" class="row" :style="{ '--c': kind[r.k], '--d': .25 + i * .09 + 's' }">
          <rect x="410" :y="r.ry - 15" width="460" height="30" rx="6" class="plate" />
          <circle cx="427" :cy="r.ry" r="5" class="dot" />
          <foreignObject x="438" :y="r.ry - 13" width="90" height="26"><div class="math name"><LaTeX :formula="r.f" /></div></foreignObject>
          <g v-for="(v, j) in r.v" :key="j">
            <rect :x="cx(j)" :y="r.ry - 5" width="30" height="10" rx="2" class="cell" />
            <rect :x="cx(j)" :y="r.ry - 5" :width="30 * v" height="10" rx="2" class="fill" />
          </g>
          <text :x="tagX[0]" :y="r.ry + 5" text-anchor="middle" class="val">{{ r.q === '-' ? '−1' : r.q === '+' ? '+1' : '·' }}</text>
          <circle :cx="tagX[1]" :cy="r.ry" r="5" :class="r.b ? 'tag on' : 'tag'" />
          <circle :cx="tagX[2]" :cy="r.ry" r="5" :class="r.k === 'lep' ? 'tag on' : 'tag'" />
        </g>
        <g class="global">
          <rect x="410" y="287" width="460" height="30" rx="6" class="plate" />
          <text x="424" y="307" class="gname">Global</text>
          <text x="540" y="307" class="small">missing momentum, number of jets, leptons, b-tags</text>
        </g>
        <path class="brace" d="M402 50 h-6 v222 h6" />
        <text class="bracenote" transform="translate(386 161) rotate(-90)" text-anchor="middle">no fixed order, any length</text>
      </g>
      </g>

      <!-- hand-over to the next slide: same positions as its event input -->
      <g class="handover" :transform="`translate(${NEXT.x} ${NEXT.y}) scale(${NEXT.k})`">
        <text x="22" y="69" class="label">EVENT INPUT</text>
        <path d="M133 170 H201 M20 324 H173 Q190 324 190 292 V250 H201" class="wire" pathLength="1" />
        <text x="22" y="352" class="small next">Global conditions</text>
        <circle v-for="(p, i) in cloud" :key="i" :cx="p.tx" :cy="p.ty" r="3.4" class="grain" :style="{ '--dx': p.dx + 'px', '--dy': p.dy + 'px', '--c': p.c, '--d': p.d + 's' }" />
      </g>
    </svg>
    <div class="foot"><div class="caption" aria-live="polite">{{ caption }}</div></div>
  </div>
</template>

<style scoped>
.evin { width:100%; }
svg { display:block; width:100%; height:322px; overflow:visible; }
text { font-family:inherit; fill:var(--model-fg); }
.label { font-size:10px; letter-spacing:1.2px; fill:var(--model-muted); }
.small { font-size:12.5px; fill:var(--model-muted); }
.detector circle { fill:none; stroke:var(--model-line); stroke-width:1; }
.detector circle:last-of-type { stroke-dasharray:2 5; }
.vertex { fill:var(--model-fg); }
.track { stroke:var(--c); stroke-width:2.4; stroke-linecap:round; stroke-dasharray:1; animation:draw .9s var(--d) both ease-out; }
.cone { fill:var(--c); opacity:.22; }
.tip { fill:var(--c); }
@keyframes draw { from { stroke-dashoffset:1; } to { stroke-dashoffset:0; } }
.met line, .met path:not(.link) { stroke:var(--model-muted); stroke-width:1.8; stroke-dasharray:5 4; fill:none; }

.link { fill:none; stroke:var(--c, var(--model-muted)); stroke-width:1; stroke-dasharray:1; stroke-dashoffset:1; opacity:.32; transition:stroke-dashoffset .8s var(--d, .5s) ease-in-out; }
.tok .link { stroke-dashoffset:0; }
.met .link { stroke:var(--model-muted); stroke-dasharray:1; opacity:0; transition:stroke-dashoffset .9s .1s, opacity .2s; }
.set .met .link { opacity:.32; stroke-dashoffset:0; }
.runner { fill:var(--c); visibility:hidden; }
.tok .runner { visibility:visible; transition:visibility 0s 1s; }

.table > .label, .table > foreignObject, .table > .small { opacity:0; transition:opacity .5s; }
.tok .table > .label, .tok .table > foreignObject, .tok .table > .small { opacity:1; }
.row { opacity:0; transform:translateX(14px); transition:opacity .5s var(--d), transform .5s var(--d); }
.tok .row { opacity:1; transform:none; }
.plate { fill:var(--model-panel); stroke:var(--model-line); stroke-width:1; }
.dot { fill:var(--c); }
.cell { fill:var(--model-line); }
.fill { fill:var(--c); }
.val { font-size:13px; font-weight:600; }
.tag { fill:none; stroke:var(--model-muted); stroke-width:1.2; }
.tag.on { fill:var(--c); stroke:var(--c); }
.math { color:var(--model-fg); line-height:26px; }
.math.name { font-size:15px; }
.math.head { font-size:13.5px; line-height:24px; text-align:center; width:50px; color:var(--model-muted); }
.global, .brace, .bracenote { opacity:0; transition:opacity .6s .15s; }
.set .global, .set .brace, .set .bracenote { opacity:1; }
.gname { font-size:14px; font-weight:650; }
.brace { fill:none; stroke:var(--model-accent); stroke-width:1.4; }
.bracenote { font-size:12px; font-weight:600; fill:var(--model-accent); }

.scene { transition:opacity .6s .15s; }
.go .scene { opacity:0; }
.handover .label, .handover .next { opacity:0; transition:opacity .5s .9s; }
.go .handover .label, .go .handover .next { opacity:1; }
.next { font-size:13px; }
.wire { fill:none; stroke:var(--model-muted); stroke-width:1.3; stroke-dasharray:1; stroke-dashoffset:1; transition:stroke-dashoffset .8s 1s; }
.go .wire { stroke-dashoffset:0; }
.grain { fill:var(--c); opacity:0; transform:translate(var(--dx), var(--dy)); transition:transform 1.1s var(--d) cubic-bezier(.5,0,.2,1), fill .6s calc(var(--d) + .7s), opacity .2s; }
.go .grain { opacity:1; transform:none; fill:var(--model-fg); }

.foot { display:flex; align-items:baseline; justify-content:space-between; gap:24px; margin-top:40px; padding-top:14px; border-top:1px solid var(--model-line); }
.caption { font-size:21px; font-weight:520; letter-spacing:-.02em; line-height:1.35; color:var(--model-fg); }
.foot span { flex-shrink:0; color:var(--model-muted); font-size:11px; }
</style>
