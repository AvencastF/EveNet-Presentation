<script setup>
// Nested sets: foundation models > language models | scientific foundation models > examples, with EveNet;
// an AI agent outside, thinking with a language model and calling scientific models as tools. Revealed by step.
const props = defineProps({ step: { type: Number, default: 9 } })
const sci = [
  { x: 338, y: 156, f: 'Proteins', n: 'AlphaFold, ESM' },
  { x: 530, y: 156, f: 'Weather and climate', n: 'Aurora' },
  { x: 722, y: 156, f: 'Materials', n: 'MACE-MP-0' },
  { x: 338, y: 232, f: 'Astronomy', n: 'AstroCLIP' },
]
</script>

<template>
  <svg class="fmm" viewBox="0 0 940 400" role="img" aria-label="Foundation models contain language models and scientific foundation models; EveNet is a scientific foundation model for particle physics; an AI agent uses a language model and can call scientific models as tools.">
    <defs>
      <marker id="fmm-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="ah" /></marker>
      <marker id="fmm-r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="ahr" /></marker>
    </defs>

    <g class="lv on">
      <rect x="6" y="6" width="928" height="346" rx="26" class="set0" />
      <text x="30" y="38" class="t0">Foundation models</text>
      <text x="30" y="60" class="s0">one large model, pretrained once on broad data, adapted to many tasks</text>
    </g>

    <g class="lv" :class="{ on: step >= 1 }">
      <rect x="28" y="84" width="268" height="248" rx="20" class="set1" />
      <text x="48" y="114" class="t1">Language models</text>
      <text x="48" y="136" class="s1">data: human language</text>
      <text x="48" y="155" class="s1">input: words, cut into tokens</text>
      <text x="48" y="174" class="s1">output: text</text>
      <g v-for="(n, i) in ['ChatGPT', 'Claude', 'DeepSeek', 'Qwen']" :key="n">
        <rect :x="48 + (i % 2) * 116" :y="200 + Math.floor(i / 2) * 42" width="104" height="30" rx="15" class="chip" />
        <text :x="100 + (i % 2) * 116" :y="220 + Math.floor(i / 2) * 42" text-anchor="middle" class="cn">{{ n }}</text>
      </g>
    </g>

    <g class="lv" :class="{ on: step >= 2 }">
      <rect x="318" y="84" width="594" height="248" rx="20" class="set2" />
      <text x="338" y="114" class="t2">Scientific foundation models</text>
      <text x="338" y="136" class="s1">data: measurements and simulations of nature; output: physical quantities</text>
      <g v-for="c in sci" :key="c.f">
        <rect :x="c.x" :y="c.y" width="180" height="58" rx="10" class="box" />
        <text :x="c.x + 14" :y="c.y + 24" class="bf">{{ c.f }}</text>
        <text :x="c.x + 14" :y="c.y + 45" class="bn">{{ c.n }}</text>
      </g>
    </g>

    <g class="lv" :class="{ on: step >= 3 }">
      <rect x="530" y="232" width="372" height="82" rx="10" class="me" />
      <text x="546" y="256" class="bf mef">Particle physics: HEP foundation models</text>
      <text x="546" y="278" class="bn">detector hits, jets, whole events: continuous,</text>
      <text x="546" y="297" class="bn">unordered sets of particles, not words</text>
      <circle cx="872" cy="256" r="12" class="ring" />
      <circle cx="872" cy="256" r="4" class="dot" />
    </g>

    <g class="lv" :class="{ on: step >= 4 }">
      <rect x="330" y="364" width="280" height="30" rx="15" class="agent" />
      <text x="470" y="384" text-anchor="middle" class="an">AI agent: a language model that acts</text>
      <path d="M330,379 C 240,379 180,366 166,338" class="ar" marker-end="url(#fmm-a)" />
      <text x="196" y="392" class="al">thinks with</text>
      <path d="M610,379 C 720,379 760,360 770,320" class="arr" marker-end="url(#fmm-r)" />
      <text x="636" y="396" class="alr">calls physics models and code as tools</text>
    </g>
  </svg>
</template>

<style scoped>
.fmm { display:block; width:100%; height:auto; overflow:visible; }
.lv { opacity:0; transform:translateY(6px); transition:opacity .6s ease, transform .6s ease; }
.lv.on { opacity:1; transform:none; }
.pop { transition:opacity .5s ease; }
.set0 { fill:color-mix(in srgb, var(--sjtu) 3%, transparent); stroke:var(--sjtu); stroke-width:1.4; }
.set1 { fill:color-mix(in srgb, var(--muted) 8%, var(--paper)); stroke:var(--muted); stroke-width:1.1; }
.set2 { fill:color-mix(in srgb, var(--sjtu) 7%, var(--paper)); stroke:var(--sjtu); stroke-width:1.4; }
.t0 { font-size:19px; font-weight:750; fill:var(--sjtu); }
.s0 { font-size:13px; fill:var(--muted); }
.t1 { font-size:16px; font-weight:700; fill:var(--ink); }
.t2 { font-size:16px; font-weight:700; fill:var(--sjtu); }
.s1 { font-size:13px; fill:var(--muted); }
.chip { fill:var(--paper); stroke:var(--hairline); }
.cn { font-size:13px; font-weight:600; fill:var(--ink); }
.box { fill:var(--paper); stroke:color-mix(in srgb, var(--sjtu) 40%, var(--hairline)); }
.bf { font-size:14px; font-weight:700; fill:var(--ink); }
.bn { font-size:13px; fill:var(--muted); }
.me { fill:color-mix(in srgb, var(--mine) 7%, var(--paper)); stroke:var(--mine); stroke-width:1.6; }
.mef { fill:var(--mine-text); }
.dot { fill:var(--mine); }
.ring { fill:none; stroke:var(--mine); stroke-width:1.5; opacity:.0; }
.on .ring { animation:ping 2.4s ease-out .6s infinite; }
@keyframes ping { 0% { opacity:.7; r:8; } 100% { opacity:0; r:24; } }
.agent { fill:var(--ink); }
.an { font-size:13.5px; font-weight:650; fill:var(--paper); }
.ar { fill:none; stroke:var(--muted); stroke-width:1.4; stroke-dasharray:4 3; }
.arr { fill:none; stroke:var(--mine); stroke-width:1.6; stroke-dasharray:4 3; }
.ah { fill:var(--muted); } .ahr { fill:var(--mine); }
.al { font-size:12px; fill:var(--muted); }
.alr { font-size:12px; font-weight:650; fill:var(--mine-text); }
</style>
