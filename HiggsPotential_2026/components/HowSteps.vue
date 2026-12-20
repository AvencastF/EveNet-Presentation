<script setup>
// How a test is done, as a short numbered strip. Steps light up one after another and a pulse runs along them.
defineProps({ steps: { type: Array, required: true } })
</script>

<template>
  <ol class="how">
    <li v-for="(s, i) in steps" :key="i" :style="{ '--i': i }"><b>{{ i + 1 }}</b><span v-html="s"></span></li>
  </ol>
</template>

<style scoped>
.how { display:flex; align-items:stretch; gap:22px; list-style:none; margin:0 0 12px; padding:0; }
.how li { position:relative; flex:1; display:flex; align-items:center; gap:9px; margin:0; padding:7px 12px 7px 9px; border:1.3px solid var(--model-line); border-radius:7px; background:var(--model-panel); font-size:14px; line-height:1.25; font-weight:500; color:var(--model-fg); animation:in .5s calc(var(--i) * .35s + .2s) both; }
.how li::before { display:none; }
.how li + li::after { content:''; position:absolute; left:-18px; top:50%; width:13px; height:2px; background:var(--model-accent); box-shadow:5px 0 0 -0px transparent; animation:run 2.4s calc(var(--i) * .35s + .6s) infinite; }
.how b { flex:none; width:22px; height:22px; border-radius:50%; background:var(--model-accent); color:var(--model-bg); font-size:13px; font-weight:700; line-height:22px; text-align:center; }
.how :deep(strong) { color:var(--model-accent); font-weight:700; }
@keyframes in { from { opacity:0; transform:translateX(-10px); } }
@keyframes run { 0%, 100% { opacity:.35; } 50% { opacity:1; } }
</style>
