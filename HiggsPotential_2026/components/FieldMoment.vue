<script setup>
// After the Faculty Application forum deck (MomentRows): many task-specific models became one pretrained model,
// in language and in proteins; physics data is the open case. Compact strip for the dark deck.
defineProps({ step: { type: Number, default: 3 } })
const rows = [
  { f: 'Human language', from: 'one model per task', big: 'one language model', ex: 'ChatGPT, DeepSeek, Qwen, since 2022' },
  { f: 'Protein structure', from: 'folding, templates, contact maps', big: 'AlphaFold', ex: 'Nobel Prize in Chemistry 2024' },
  { f: 'Physics data', from: 'LHC, neutrinos, dark matter, cosmology', big: '?', ex: 'one pretrained model for physics data', q: true },
]
</script>

<template>
  <div class="fm3">
    <div v-for="(r, i) in rows" :key="r.f" class="c" :class="{ off: i >= step, q: r.q }">
      <p class="f">{{ r.f }}</p>
      <p class="from">{{ r.from }}</p>
      <p class="to"><b>{{ r.big }}</b><small>{{ r.ex }}</small></p>
    </div>
  </div>
</template>

<style scoped>
.fm3 { display:grid; grid-template-columns:1fr 1fr 1fr; gap:14px; }
.c { padding:8px 12px 9px; border:1px solid var(--hairline); border-radius:9px; background:rgba(236,238,241,.03); transition:opacity .5s, transform .5s; }
.c.off { opacity:0; transform:translateY(6px); }
.c p { margin:0; }
.f { font-size:10.5px; font-weight:700; letter-spacing:.12em; text-transform:uppercase; color:var(--muted); }
.from { margin-top:2px !important; font-size:12px; color:var(--fg-1); }
.from::after { content:' →'; color:var(--gold); font-weight:700; }
.to { margin-top:5px !important; padding:4px 10px; border-radius:6px; background:var(--gold); }
.to b { display:block; font-size:14.5px; line-height:1.2; color:var(--paper); }
.to small { display:block; font-size:10.5px; line-height:1.25; color:color-mix(in srgb, var(--paper) 78%, transparent); }
.q { border-color:var(--gold); background:rgba(230,189,110,.06); }
.q .to { background:transparent; border:1.5px dashed var(--gold); }
.q .to b { color:var(--gold); }
.q .to small { color:var(--champagne); }
</style>
