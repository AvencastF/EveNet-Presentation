<script setup>
// Top-right tag naming the foundation-model checklist points a result slide proves.
defineProps({ items: { type: Array, default: () => [] } })
</script>

<template>
  <div class="ct"><span>Checklist</span><p v-for="t in items" :key="t"><i>✓</i>{{ t }}</p></div>
</template>

<style scoped>
.ct { position:absolute; right:0; top:-16px; z-index:4; padding:3px 11px 4px; border:1.5px solid var(--sjtu); border-radius:7px; background:color-mix(in srgb, var(--sjtu) 6%, var(--paper)); }
.ct span { display:block; font-size:9px; font-weight:700; letter-spacing:.14em; text-transform:uppercase; color:var(--muted); }
.ct p { margin:0; font-size:12px; line-height:1.25; font-weight:650; color:var(--sjtu); white-space:nowrap; }
.ct i { font-style:normal; margin-right:5px; }
</style>
