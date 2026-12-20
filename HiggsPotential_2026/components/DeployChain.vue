<script setup>
// Where each level of HEP foundation model reads the experiment's data chain, and what still stands
// between it and a physics result. step: 0 chain + raw, 1 + jet, 2 + event, 3 event highlighted.
defineProps({ step: { type: Number, default: 99 } })

const stations = [
  'Detector signals',
  'Reconstruction',
  'Particles and jets',
  'Calibration and object ID',
  'Analysis-ready objects',
  'Physics result',
]

const plugs = [
  {
    key: 'raw', at: 0, name: 'Raw detector', n: 20, color: '#86b6e6',
    sees: 'hits, cells, waveforms',
    now: 'first transfers across detectors, mostly in simulation',
    gates: ['inside the reconstruction', 'recalibrate', 'validate'],
  },
  {
    key: 'jet', at: 2, name: 'Jet', n: 28, color: '#b6a3ea',
    sees: 'particle-flow constituents',
    now: 'the most mature: many tasks, first CMS open-data tests',
    gates: ['calibrate the tagger in data', 'validate'],
  },
  {
    key: 'event', at: 4, name: 'Event', n: 16, color: '#e6bd6e',
    sees: 'calibrated leptons, jets, b-tags, missing momentum',
    now: 'newest; few test many tasks on real data',
    gates: ['fine-tune on the experiment simulation'],
  },
]
</script>

<template>
  <div class="dc" :class="{ hot: step >= 3 }">
    <div class="brackets"><p class="b-exp"><span>inside the experiment software</span></p><p class="b-ana"><span>analysis</span></p></div>
    <!-- the data chain of an LHC experiment -->
    <ol class="chain">
      <li v-for="(s, k) in stations" :key="s" :class="{ obj: k === 4, res: k === 5 }">
        <span>{{ s }}</span>
      </li>
    </ol>

    <!-- the three levels, plugged in where they read data -->
    <div class="plugs">
      <article v-for="(p, k) in plugs" :key="p.key" class="plug" :class="[p.key, { on: step >= k }]"
        :style="{ '--c': p.color, '--at': p.at }">
        <i class="stem"></i>
        <header><b>{{ p.name }}</b><em>{{ p.n }} papers</em></header>
        <p class="sees">sees {{ p.sees }}</p>
        <p class="now">{{ p.now }}</p>
        <div class="path">
          <span class="lbl">before a physics result</span>
          <span v-for="g in p.gates" :key="g" class="gate">{{ g }}</span>
          <span class="arrow">→ result</span>
        </div>
        <div v-if="p.key === 'event'" class="today" :class="{ on: step >= 3 }">
          <b>Can be fine-tuned and tested in an ATLAS or CMS analysis today</b>
          <span>the inputs already carry the experiment's calibrations and systematic variations</span>
        </div>
      </article>
    </div>

  </div>
</template>

<style scoped>
.dc { position:relative; height:100%; display:flex; flex-direction:column; gap:0; }

.chain { list-style:none; margin:2px 0 0; padding:0; display:grid; grid-template-columns:repeat(6, 1fr); gap:16px; counter-reset:st; }
.chain li { position:relative; display:flex; align-items:center; justify-content:center; height:46px; padding:0 8px; text-align:center;
  border:1px solid var(--hairline); border-radius:8px; background:rgba(236,238,241,.035); font-size:12px; line-height:1.2; font-weight:600; color:var(--fg-1); }
.chain li + li::before { content:''; position:absolute; left:-15px; top:50%; width:12px; height:1.5px; background:var(--muted); opacity:.6; }
.chain li + li::after { content:''; position:absolute; left:-6px; top:calc(50% - 3.5px); border:4px solid transparent; border-left:5px solid var(--muted); border-right:0; opacity:.6; }
.chain li.obj { border-color:color-mix(in srgb, var(--gold) 55%, transparent); color:var(--champagne); background:rgba(230,189,110,.07); }
.chain li.res { border-style:dashed; color:var(--ink); }
.hot .chain li.obj { box-shadow:0 0 0 1px var(--gold), 0 0 22px rgba(230,189,110,.35); }

.brackets { display:grid; grid-template-columns:4fr 2fr; gap:16px; height:20px; margin-top:2px; }
.brackets p { position:relative; margin:0; border-top:1px solid var(--hairline); border-left:1px solid var(--hairline); border-right:1px solid var(--hairline); height:7px; border-radius:4px 4px 0 0; margin-top:9px; }
.brackets span { position:absolute; left:50%; top:-8px; transform:translateX(-50%); padding:0 8px; background:var(--paper); font-size:9.5px; font-weight:650; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); white-space:nowrap; }
.brackets .b-ana { border-color:color-mix(in srgb, var(--gold) 60%, transparent); }
.brackets .b-ana span { color:var(--gold); }
.plugs { position:relative; flex:1; display:grid; grid-template-columns:repeat(6, 1fr); column-gap:16px; margin-top:26px; }
.plug { position:relative; grid-column:calc(var(--at) + 1) / span 2; grid-row:1; align-self:start; 
  padding:10px 13px 11px; border:1px solid color-mix(in srgb, var(--c) 45%, transparent); border-left:3px solid var(--c); border-radius:8px;
  background:linear-gradient(180deg, color-mix(in srgb, var(--c) 9%, transparent), rgba(17,19,22,.6));
  opacity:0; transform:translateY(8px); transition:opacity .5s, transform .5s, box-shadow .6s; }
.plug.on { opacity:1; transform:none; }
.hot .plug:not(.event) { opacity:.42; }
.hot .plug.event { box-shadow:0 0 0 1px var(--gold), 0 10px 34px rgba(230,189,110,.18); }
.stem { position:absolute; left:calc(25% - 8px); bottom:100%; height:27px; border-left:1.5px dashed var(--c); opacity:.8; }
.stem::after { content:''; position:absolute; left:-4.5px; top:-3px; width:7px; height:7px; border-radius:50%; background:var(--c); box-shadow:0 0 8px var(--c); }

header { display:flex; align-items:baseline; justify-content:space-between; gap:8px; margin-bottom:4px; }
header b { font-size:15px; font-weight:720; color:var(--c); letter-spacing:-.01em; }
header em { font-style:normal; font-size:10.5px; font-weight:650; color:var(--muted); }
.sees { margin:0; font-size:12px; line-height:1.3; color:var(--ink); }
.now { margin:3px 0 0; font-size:11.5px; line-height:1.3; color:var(--muted); font-style:italic; }
.path { display:flex; flex-wrap:wrap; align-items:center; gap:4px 5px; margin-top:8px; padding-top:7px; border-top:1px solid var(--hairline); }
.lbl { flex-basis:100%; font-size:9px; font-weight:700; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); }
.gate { padding:1px 7px; border:1px solid rgba(236,238,241,.22); border-radius:9px; font-size:10.5px; line-height:16px; color:var(--fg-1); }
.arrow { font-size:10.5px; font-weight:700; color:var(--c); }
.event .gate { border-color:color-mix(in srgb, var(--gold) 60%, transparent); color:var(--champagne); }

.today { margin:9px -13px -11px; padding:8px 13px 9px; border-top:1px solid color-mix(in srgb, var(--gold) 55%, transparent); border-radius:0 0 7px 7px;
  background:linear-gradient(90deg, rgba(230,189,110,.2), rgba(230,189,110,.07)); opacity:.0; transition:opacity .5s .1s; }
.today.on { opacity:1; }
.today b { display:block; font-size:13px; line-height:1.25; color:var(--gold); }
.today span { display:block; margin-top:2px; font-size:11px; line-height:1.3; color:var(--fg-1); }
</style>
