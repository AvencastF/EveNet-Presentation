<script setup>
// The foundation-model checklist. Unproved: open circles with where each point is tested in the EveNet paper.
// proved: ticks drawn one by one, with the evidence.
const props = defineProps({ proved: { type: Boolean, default: false }, big: { type: Boolean, default: false } })
const items = [
  { c: 'Broad pretraining data', where: 'tested by: the pretraining sample', proof: '500 million simulated events from ten processes, with a generic detector' },
  { c: 'Pretrained once: self-, then physics-supervised', where: 'tested by: the pretraining', proof: 'self-supervised stage alone: 7.4σ on CMS data; the supervised stage is what helps neutrino inference' },
  { c: 'Adapts to many tasks with little data', where: 'tested by: 121 searches with few examples; neutrino inference', proof: '121 searches: +50% sensitivity over no pretraining, 3× faster; neutrinos with 15k events: 3.88%, against 5.58% without pretraining' },
  { c: 'Transfers beyond its pretraining', where: 'tested by: a signal it never saw; real CMS data', proof: 'unseen exotic Higgs decay: 4.1, against 1.4 for the specialised SPANet; real CMS data: 7.6σ, against 1.5σ without pretraining' },
]
</script>

<template>
  <ol class="fmc" :class="{ proved, big }">
    <li v-for="(it, i) in items" :key="it.c" :style="{ '--d': (0.35 + i * 0.45) + 's' }">
      <svg class="mk" viewBox="0 0 24 24" aria-hidden="true">
        <circle cx="12" cy="12" r="10" class="cir" />
        <path d="M6.5 12.5 L10.5 16.5 L17.5 8" class="tick" />
      </svg>
      <p><b>{{ it.c }}</b><span class="w">{{ it.where }}</span><span class="pf"><SigmaText :text="it.proof" /></span></p>
    </li>
  </ol>
</template>

<style scoped>
.fmc { list-style:none; margin:4px 0 0; padding:0; }
.fmc li { display:grid; grid-template-columns:26px 1fr; gap:10px; align-items:start; padding:6px 0; border-bottom:1px solid var(--hairline); }
.fmc li::before, .fmc li::marker { content:none !important; display:none !important; }
.mk { width:24px; height:24px; margin-top:1px; }
.cir { fill:none; stroke:var(--sjtu); stroke-width:1.6; stroke-dasharray:3 2.4; }
.tick { fill:none; stroke:var(--paper); stroke-width:2.4; stroke-linecap:round; stroke-linejoin:round; stroke-dasharray:20; stroke-dashoffset:20; }
.fmc p { margin:0; }
.fmc b { display:block; font-size:14.5px; line-height:1.25; color:var(--ink); }
.w { display:block; font-size:12.5px; line-height:1.3; color:var(--muted); }
.pf { display:none; font-size:12.5px; line-height:1.3; color:var(--ink); }
.proved:not(.big) .w { display:none; }
.proved.big .w { font-size:12.5px; margin-top:1px; text-transform:none; }
.proved .pf { display:block; opacity:0; animation:show .5s ease forwards; animation-delay:var(--d); }
.proved .cir { stroke-dasharray:none; fill:transparent; animation:fill .4s ease forwards; animation-delay:var(--d); }
.proved .tick { animation:draw .45s ease forwards; animation-delay:calc(var(--d) + .15s); }
.big li { padding:10px 0; grid-template-columns:34px 1fr; gap:14px; }
.big .mk { width:32px; height:32px; }
.big b { font-size:19px; }
.big .pf { font-size:16px; margin-top:3px; }
@keyframes fill { to { fill:var(--sjtu); } }
@keyframes draw { to { stroke-dashoffset:0; } }
@keyframes show { to { opacity:1; } }
</style>
