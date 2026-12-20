<script setup>
// Four downstream tests, one card each: what is asked, then reference / no pretraining / EveNet-Full.
// Numbers: EveNet paper (Nat. Mach. Intell. 8, 1682), Figs. 2-5 and text.
defineProps({ step: { type: Number, default: 0 } })
const tests = [
  { tag: 'Reuse', data: 'full detector simulation', title: 'Search at 121 masses', f: 'X\\to YH\\to b\\bar b\\,WW^*',
    asks: 'Many related searches, few signal examples each', how: 'Fine-tune 121 classifiers, one per assumed mass', heads: [['cls', 'Classification']], metric: 'Gain in max SIC', better: 'grid average', gains: true,
    rows: [['vs TabPFN', 10, '+10%'], ['vs XGBoost', 20, '+20%'], ['vs no pretraining', 50, '+50%']], max: 55, gain: '+20%', vs: 'XGBoost', refs: [['TabPFN: Nature 637 (2025) 319', 'https://doi.org/10.1038/s41586-024-08328-6'], ['SIC: JHEP 04 (2011) 069', 'https://doi.org/10.1007/JHEP04(2011)069']] },
  { tag: 'Real data', data: 'CMS collision data', title: 'Rediscovery in data', f: '\\Upsilon\\to\\mu^+\\mu^-',
    asks: 'Pretrained on simulation, used on real collisions', how: 'Learn the background from the data, look for an excess', heads: [['ssl', 'Self-supervised generation']], metric: 'Local significance', better: '↑ better',
    rows: [['Published', 6.4, '6.4σ'], ['No pretraining', 1.5, '1.5σ'], ['EveNet-Full', 7.6, '7.6σ']], max: 8.2, gain: '+1.2σ', vs: 'published analysis', refs: [['Phys. Rev. Lett. 135 (2025) 021902', 'https://doi.org/10.1103/vvv3-5kkl']] },
  { tag: 'Reuse', data: 'fast simulation', title: 'Exotic Higgs decay', f: 'H\\to aa\\to 4b',
    asks: 'A signal never seen in pretraining', how: 'Fine-tune as a signal-against-background classifier', heads: [['cls', 'Classification']], metric: 'Sensitivity (max SIC)', better: '↑ better',
    rows: [['SPANet', 1.4, '1.4'], ['No pretraining', 1.6, '1.6'], ['EveNet-Full', 4.1, '4.1']], max: 4.4, gain: '2.9×', vs: 'SPANet', refs: [['Commun. Phys. 7 (2024) 139', 'https://doi.org/10.1038/s42005-024-01627-4'], ['SIC: JHEP 04 (2011) 069', 'https://doi.org/10.1007/JHEP04(2011)069']] },
  { tag: 'Infer', data: 'fast simulation', title: 'Quantum entanglement', f: 't\\bar t\\to b\\ell\\nu\\,b\\ell\\nu',
    asks: 'Precision when two neutrinos are invisible', how: 'Match the jets, sample the neutrinos, measure the spins', heads: [['asg', 'Assignment'], ['sup', 'Supervised generation']], metric: 'Uncertainty on Δ', better: '↓ better',
    rows: [['Published', 5.26, '5.26%'], ['No pretraining', 3.44, '3.44%'], ['EveNet-Full', 3.33, '3.33%']], max: 5.7, gain: '−37%', vs: 'published; method + pretraining', refs: [['Eur. Phys. J. C 82 (2022) 285', 'https://doi.org/10.1140/epjc/s10052-022-10245-9']] },
]
</script>

<template>
  <div class="tests" :class="{ shown: step >= 1 }">
    <article v-for="(t, i) in tests" :key="t.title" :class="{ real: t.tag === 'Real data' }" :style="{ '--i': i }">
      <header><span class="chip">{{ t.tag }}</span><span class="data">{{ t.data }}</span></header>
      <h3>{{ t.title }}</h3>
      <div class="proc"><LaTeX :formula="t.f" /></div>
      <p class="asks">{{ t.asks }}</p>
      <dl>
        <dt>How</dt><dd>{{ t.how }}</dd>
        <dt>Heads</dt><dd class="heads"><i v-for="[c, n] in t.heads" :key="n" :style="{ '--c': `var(--task-${c})` }">{{ n }}</i></dd>
      </dl>
      <div class="result">
        <div class="metric"><b><SigmaText :text="t.metric" /></b><span>{{ t.better }}</span></div>
        <div v-for="([n, v, s], j) in t.rows" :key="n" class="row" :class="{ full: j === 2 || t.gains, wide: t.gains }" :style="{ '--w': v / t.max * 100 + '%', '--j': j }">
          <span class="name"><EveText :text="n" /></span><span class="track"><i></i></span><span class="val"><SigmaText :text="s" /></span>
        </div>
        <div class="gain"><b><SigmaText :text="t.gain" /></b><span>vs {{ t.vs }}</span></div>
        <p class="cite"><a v-for="[n, u] in t.refs" :key="n" :href="u" target="_blank">{{ n }}</a></p>
      </div>
    </article>
  </div>
</template>

<style scoped>
.tests { display:grid; grid-template-columns:repeat(4, minmax(0, 1fr)); gap:13px; height:100%; padding-bottom:16px; }
article { display:flex; flex-direction:column; padding:10px 13px 9px; border:1.5px solid var(--model-line); border-top:4px solid var(--model-accent); border-radius:8px; background:var(--model-panel); min-width:0; }
article.real { border-top-color:var(--task-ssl); }
header { display:flex; align-items:center; justify-content:space-between; gap:6px; }
.chip { padding:1px 8px; border-radius:4px; background:var(--model-accent); color:var(--model-bg); font-size:12.5px; font-weight:700; white-space:nowrap; }
.real .chip { background:var(--task-ssl); }
.data { font-size:11.5px; color:var(--model-muted); white-space:nowrap; }
h3 { margin:7px 0 0; font-size:16px; line-height:1.15; font-weight:700; letter-spacing:-.02em; color:var(--model-fg); white-space:nowrap; }
.proc { font-size:14.5px; color:var(--model-accent); white-space:nowrap; height:24px; }
.real .proc { color:var(--task-ssl); }
.asks { margin:5px 0 0; min-height:38px; font-size:14.5px; line-height:1.3; font-weight:600; color:var(--model-fg); }
dl { margin:7px 0 0; padding-top:7px; border-top:1px solid var(--model-line); }
dt { margin:0 0 2px; font-size:10.5px; font-weight:650; letter-spacing:.07em; text-transform:uppercase; color:var(--model-muted); }
dd { margin:0 0 6px; font-size:13px; line-height:1.3; color:var(--model-fg); min-height:34px; }
dd.heads { display:flex; flex-wrap:wrap; gap:4px; min-height:0; margin:3px 0 0; }
dd.heads i { padding:0 6px; border:1.2px solid var(--c); border-radius:4px; font-size:11.5px; font-style:normal; font-weight:650; color:var(--c); background:color-mix(in srgb, var(--c) 8%, transparent); white-space:nowrap; }
.result { margin-top:auto; padding-top:8px; border-top:1px solid var(--model-line); opacity:0; transform:translateY(8px); transition:opacity .5s calc(var(--i) * .12s), transform .5s calc(var(--i) * .12s); }
.shown .result { opacity:1; transform:none; }
.metric { display:flex; justify-content:space-between; align-items:baseline; margin-bottom:7px; font-size:10.5px; font-style:italic; color:var(--model-muted); white-space:nowrap; }
.metric b { font-size:10.5px; font-style:normal; font-weight:650; letter-spacing:.05em; text-transform:uppercase; }
.row { display:grid; grid-template-columns:86px 1fr 44px; align-items:center; gap:6px; margin-bottom:5px; font-size:12.5px; }
.name { white-space:nowrap; color:var(--model-muted); }
.track { height:11px; border-radius:2px; background:var(--model-bg); overflow:hidden; }
.track i { display:block; height:100%; width:0; border-radius:2px; background:var(--model-muted); opacity:.55; transition:width .8s calc(var(--i) * .12s + var(--j) * .1s + .2s) cubic-bezier(.3,.8,.3,1); }
.shown .track i { width:var(--w); }
.val { text-align:right; font-variant-numeric:tabular-nums; color:var(--model-muted); white-space:nowrap; }
.row.full .name, .row.full .val { color:var(--task-cls); font-weight:700; }
.row.full .track i { background:var(--task-cls); opacity:1; }
.gain { display:flex; align-items:baseline; gap:8px; margin-top:4px; }
.gain b { font-size:28px; line-height:1; font-weight:700; letter-spacing:-.03em; color:var(--task-cls); }
.gain { min-width:0; }
.gain span { min-width:0; font-size:11px; line-height:1.25; color:var(--model-muted); }
.cite { display:flex; flex-wrap:wrap; gap:1px 9px; margin:4px 0 0; min-height:28px; align-content:flex-start; font-size:10.5px; line-height:1.25; color:var(--model-muted); white-space:nowrap; }
.row.wide { grid-template-columns:104px 1fr 40px; }
.row.wide .name, .row.wide .val { font-weight:500; }
.row.wide:nth-of-type(3) .name, .row.wide:nth-of-type(3) .val { font-weight:700; }
.cite a { font-size:10px; font-style:italic; color:var(--blue); text-decoration:none; border-bottom:1px solid color-mix(in srgb, var(--blue) 40%, transparent); }
</style>
