<script setup>
// How the search in real data works, in three steps on one mass axis (illustration, not data):
// 1 learn the background outside the window, 2 generate the expected background inside it,
// 3 a classifier compares real with generated events; each real event is weighted by its estimated
//   signal-to-background likelihood ratio, and the peak stands out in the weighted spectrum.
import { computed } from 'vue'
const props = defineProps({ step: { type: Number, default: 0 } })
const N = 24, X0 = 44, BW = 19, BASE = 232
const inWin = i => i >= 9 && i <= 13
const bg = i => 150 * Math.exp(-0.085 * i) * (1 + 0.05 * Math.sin(i * 2.3))
const sig = i => ({ 10: 15, 12: 8, 13: 5 }[i] || 0)
const cut = computed(() => props.step >= 3)
const bars = computed(() => Array.from({ length: N }, (_, i) => {
  const b = bg(i) * (cut.value ? .42 : 1), s = sig(i) * (cut.value ? 2.5 : 1)
  return { i, x: X0 + i * BW, b, s, win: inWin(i) }
}))
const gen = computed(() => {
  const k = cut.value ? .42 : 1
  let d = ''
  for (let i = 9; i <= 13; i++) { const y = BASE - 150 * Math.exp(-0.085 * i) * k; d += `${i === 9 ? 'M' : 'L'}${X0 + i * BW} ${y} L${X0 + (i + 1) * BW} ${y} ` }
  return d
})
const wx0 = X0 + 9 * BW, wx1 = X0 + 14 * BW
const steps = [
  'Learn the background from real data <b>outside</b> the window',
  'Generate the background expected <b>inside</b> the window',
  'Compare real with generated: <b>weight</b> each event by how signal-like it is',
]
const flows = [`M${X0 + 4 * BW} 118 C${X0 + 4 * BW} 40 190 34 232 34`, `M${X0 + 19 * BW} 190 C${X0 + 19 * BW} 60 400 34 352 34`]
</script>

<template>
  <div class="hunt" :data-step="step">
    <ol>
      <li v-for="(s, i) in steps" :key="i" :class="{ on: step === i + 1, done: step > i + 1 }"><b>{{ i + 1 }}</b><span v-html="s"></span></li>
    </ol>
    <svg viewBox="0 0 540 278" role="img" aria-label="Illustration of the search method on a mass spectrum">
      <rect class="window" :x="wx0" y="60" :width="wx1 - wx0" :height="BASE - 60" />
      <text class="wlabel" :x="(wx0 + wx1) / 2" y="254" text-anchor="middle">search window</text>
      <text class="slabel" :x="X0 + 4.5 * BW" y="254" text-anchor="middle">sideband</text>
      <text class="slabel" :x="X0 + 19 * BW" y="254" text-anchor="middle">sideband</text>
      <line class="axis" :x1="X0" :x2="X0 + N * BW" :y1="BASE" :y2="BASE" />
      <text class="axl" :x="X0 + N * BW" y="272" text-anchor="end">mass of the muon pair →</text>
      <text class="axl" transform="translate(30 150) rotate(-90)" text-anchor="middle">events in real data</text>

      <g v-for="b in bars" :key="b.i" class="bin" :class="{ win: b.win }">
        <rect class="b" :x="b.x + 1" :width="BW - 2" :style="{ y: BASE - b.b + 'px', height: b.b + 'px' }" />
        <rect v-if="b.s" class="s" :x="b.x + 1" :width="BW - 2" :style="{ y: BASE - b.b - b.s + 'px', height: b.s + 'px' }" />
      </g>

      <g class="head">
        <rect x="232" y="16" width="120" height="36" rx="7" />
        <foreignObject x="242" y="17" width="100" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="evenet-wordmark" style="font-size:13px;line-height:18px;text-align:center">EveNet</div></foreignObject>
        <text x="292" y="45" text-anchor="middle" class="h2">generative head</text>
      </g>
      <g class="flow">
        <path v-for="f in flows" :key="f" :d="f" />
        <template v-for="f in flows" :key="'d' + f">
          <circle v-for="k in 3" :key="k" r="3.2"><animateMotion :path="f" dur="1.5s" :begin="`${(k - 1) * .5}s`" repeatCount="indefinite" /></circle>
        </template>
      </g>
      <g class="gen">
        <line x1="292" y1="52" x2="292" :y2="BASE - 150 * Math.exp(-0.085 * 11.5) * (cut ? .42 : 1) - 6" />
        <path :d="gen" />
        <text :x="wx1 + 6" y="76">generated background</text>
      </g>
      <g class="peak">
        <foreignObject :x="X0 + 10.5 * BW - 14" :y="BASE - bg(10) * .42 - sig(10) * 2.5 - 30" width="28" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="ups"><LaTeX formula="\Upsilon" /></div></foreignObject>
        <text :x="X0 + N * BW" y="92" text-anchor="end" class="zoom">weighted spectrum, rescaled</text>
      </g>
      <text class="illus" :x="X0 + N * BW" y="12" text-anchor="end">illustration of the method</text>
    </svg>
  </div>
</template>

<style scoped>
.hunt { display:flex; flex-direction:column; gap:2px; }
ol { display:grid; gap:4px; list-style:none; margin:0; padding:0; }
ol li { display:flex; align-items:center; gap:9px; margin:0; padding:4px 10px; border:1.3px solid transparent; border-radius:7px; font-size:14px; line-height:1.25; white-space:nowrap; color:var(--model-muted); transition:all .35s; }
ol li::before { display:none; }
ol li > b { flex:none; width:19px; height:19px; border-radius:50%; background:var(--model-muted); color:var(--model-bg); font-size:12px; line-height:19px; text-align:center; transition:background .35s; }
ol li.on { border-color:var(--model-accent); background:var(--model-panel); color:var(--model-fg); }
ol li.on > b { background:var(--model-accent); }
ol li.done { color:var(--model-fg); }
ol li :deep(b) { font-weight:700; }
ol li.on :deep(span b) { color:var(--model-accent); }
svg { display:block; width:100%; height:auto; overflow:visible; }
text { font-family:inherit; font-size:11.5px; fill:var(--model-muted); }
.axis { stroke:var(--model-fg); stroke-width:1.3; }
.window { fill:var(--model-accent); opacity:.07; }
.wlabel { fill:var(--model-accent); font-weight:650; }
.illus { font-size:10.5px; font-style:italic; }
.bin rect { transition:y .9s cubic-bezier(.4,0,.2,1), height .9s cubic-bezier(.4,0,.2,1), fill .4s, opacity .4s; }
.bin .b { fill:var(--model-muted); opacity:.5; }
.bin .s { fill:var(--model-muted); opacity:.5; }
[data-step="1"] .bin:not(.win) .b, [data-step="2"] .bin:not(.win) .b { fill:var(--task-ssl); opacity:.75; }
[data-step="3"] .bin .s { fill:var(--model-accent); opacity:1; }
.head, .flow, .gen, .peak { opacity:0; transition:opacity .45s; }
[data-step="1"] .head, [data-step="2"] .head, [data-step="1"] .flow { opacity:1; }
[data-step="3"] .head { opacity:.3; }
[data-step="2"] .gen, [data-step="3"] .gen { opacity:1; }
[data-step="3"] .peak { opacity:1; transition-delay:.7s; }
[data-step="3"] .gen line { opacity:0; }
.head rect { fill:var(--model-bg); stroke:var(--task-ssl); stroke-width:1.6; }
.head .h1 { font-size:12.5px; font-weight:700; fill:var(--model-fg); }
.head .h2 { font-size:10.5px; fill:var(--task-ssl); font-weight:650; }
.flow path { fill:none; stroke:var(--task-ssl); stroke-width:1.2; stroke-dasharray:3 4; opacity:.6; }
.flow circle { fill:var(--task-ssl); }
.gen line { stroke:var(--task-ssl); stroke-width:1.2; stroke-dasharray:3 4; transition:all .9s; }
.gen path { fill:none; stroke:var(--task-ssl); stroke-width:2.4; stroke-dasharray:6 3; transition:d .9s cubic-bezier(.4,0,.2,1); }
.gen text { fill:var(--task-ssl); font-weight:650; }
.peak text { font-size:17px; font-weight:700; fill:var(--model-accent); }
.peak .zoom { font-size:10.5px; font-weight:400; font-style:italic; fill:var(--model-muted); }
.ups { text-align:center; font-size:17px; line-height:26px; color:var(--task-asg); font-weight:700; }
</style>
