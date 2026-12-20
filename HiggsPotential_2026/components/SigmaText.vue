<script setup>
// Plain label text in which every σ is typeset with LaTeX (deck rule: math symbols in LaTeX).
import { computed } from 'vue'
const props = defineProps({ text: { type: [String, Number], default: '' } })
const parts = computed(() => String(props.text).split('σ'))
</script>

<template>
  <template v-for="(p, i) in parts" :key="i">{{ p }}<LaTeX v-if="i < parts.length - 1" formula="\sigma" /></template>
</template>
