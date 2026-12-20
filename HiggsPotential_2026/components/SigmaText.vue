<script setup>
// Plain label text in which σ, × and Δ are typeset with LaTeX (deck rule: math symbols in LaTeX).
import { computed } from 'vue'
const props = defineProps({ text: { type: [String, Number], default: '' } })
const TEX = { 'σ': '\\sigma', '×': '\\times', 'Δ': '\\Delta' }
const parts = computed(() => String(props.text).split(/([σ×Δ])/))
</script>

<template>
  <template v-for="(p, i) in parts" :key="i"><LaTeX v-if="TEX[p]" :formula="TEX[p]" /><template v-else>{{ p }}</template></template>
</template>
