<script setup>
// Renders a plain label and wraps every EveNet name (EveNet, EveNet-Full, EveNet-SSL, ...) in the brand wordmark.
import { computed } from 'vue'
const props = defineProps({ text: { type: [String, Number], default: '' } })
const parts = computed(() => String(props.text).split(/(EveNet(?:-[A-Za-z]+)?)/).filter(Boolean))
</script>

<template>
  <template v-for="(p, i) in parts" :key="i"><span v-if="/^EveNet/.test(p)" class="evenet-wordmark">{{ p }}</span><template v-else>{{ p }}</template></template>
</template>
