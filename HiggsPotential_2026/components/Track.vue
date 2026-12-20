<script setup>
// Where we are in the talk: the two parts, the current one marked.
defineProps({ at: { type: Number, default: 0 } })
const parts = ['Foundation models in HEP', 'EveNet: an event-level foundation model']
</script>

<template>
  <nav class="track" aria-label="Talk outline"><span v-for="(p, i) in parts" :key="p" :class="{ on: at === i + 1, done: at > i + 1 }"><b>{{ ['I', 'II'][i] }}</b><i class="t"><EveText :text="p" /></i></span></nav>
</template>

<style scoped>
.track { display:flex; margin:0 0 9px; font-size:10px; font-weight:650; letter-spacing:.11em; text-transform:uppercase; color:var(--muted); }
.track span { display:flex; align-items:center; gap:7px; padding:0 18px 5px 0; margin-right:16px; border-bottom:1px solid var(--hairline); opacity:.55; }
.track .t { font-style:normal; }
.track b { font-size:10px; font-weight:750; color:var(--muted); }
.track .on { color:var(--gold); border-bottom-color:var(--gold); opacity:1; }
.track .on b { color:var(--gold); }
</style>
