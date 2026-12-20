<script setup>
// Simple horizontal bars for one result. rows: [name, value, label, kind] with kind 'ref' | 'scratch' | 'fm'.
const props = defineProps({ rows: { type: Array, required: true }, max: { type: Number, required: true }, note: { type: String, default: '' } })
</script>

<template>
  <div class="hb">
    <div v-for="([n, v, l, k], i) in rows" :key="n" class="r" :class="k" :style="{ '--w': (v / max * 100) + '%', '--d': (i * 0.15) + 's' }">
      <span class="n" v-html="n"></span><span class="t"><i></i></span><b>{{ l }}</b>
    </div>
    <p v-if="note" class="nt">{{ note }}</p>
  </div>
</template>

<style scoped>
.hb { display:grid; gap:7px; }
.r { display:grid; grid-template-columns:168px 1fr 58px; gap:10px; align-items:center; font-size:13.5px; color:var(--ink); }
.n { line-height:1.2; }
.t { height:16px; background:color-mix(in srgb, var(--muted) 12%, transparent); border-radius:3px; }
.t i { display:block; height:100%; width:var(--w); border-radius:3px; background:var(--muted); animation:grow .8s var(--d) both cubic-bezier(.3,.8,.3,1); }
.ref .t i { background:color-mix(in srgb, var(--muted) 55%, var(--paper)); }
.fm .t i { background:var(--sjtu); }
.fm .n, .fm b { color:var(--sjtu); font-weight:700; }
b { font-size:15px; text-align:right; font-variant-numeric:tabular-nums; }
.nt { margin:0; font-size:11.5px; color:var(--muted); text-align:right; }
@keyframes grow { from { width:0; } }
</style>
