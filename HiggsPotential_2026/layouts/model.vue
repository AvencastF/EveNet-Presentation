<script setup>
// Diagram and result pages: part track, title, gold rule, optional subtitle, a stage, and one message for the page.
// All colours come from the tokens in styles/hp.css.
defineProps({ part: { type: Number, default: 2 } })
</script>

<template>
  <main class="slidev-layout faculty model">
    <Track :at="part" />
    <header>
      <slot/>
      <div class="rule"></div>
      <div v-if="$slots.subtitle" class="subtitle"><slot name="subtitle"/></div>
    </header>
    <div class="stage"><slot name="stage"/></div>
    <div v-if="$slots.message" class="message"><slot name="message"/></div>
  </main>
</template>

<style scoped>
.slidev-layout.model { padding:16px 40px 24px; display:flex; flex-direction:column; }
header, .stage { position:relative; }
header :deep(h1) { font-size:30px; line-height:1.14; font-weight:620; letter-spacing:-.032em; color:var(--ink); margin:0; }
.rule { position:relative; height:1px; margin:10px 0 6px; background:var(--hairline); }
.rule::before { content:''; position:absolute; left:0; top:-1px; width:58px; height:3px; background:linear-gradient(90deg, var(--gold), var(--champagne)); }
.subtitle, .subtitle :deep(p) { font-size:14.5px; line-height:1.25; font-weight:500; color:var(--model-muted); margin:0; }
.stage { flex:1; min-height:0; padding-top:8px; padding-bottom:6px; }
header :deep(.mp) { top:auto; bottom:12px; display:flex; align-items:baseline; gap:8px; padding:3px 10px; }
header :deep(.mp p) { margin:0; }
.message { margin-top:4px; padding:8px 0 0; border-top:1.5px solid var(--gold); font-size:16px; line-height:1.3; font-weight:650; color:var(--ink); }
.message :deep(p) { margin:0; }
.message :deep(strong) { color:var(--gold); }

.stage :deep(.cols) { display:grid; grid-template-columns:var(--cols, 1fr 1fr); gap:34px; align-items:center; height:100%; }
.stage :deep(.cols.top) { align-items:start; }
.stage :deep(figure) { margin:0; }
.stage :deep(figure img) { display:block; width:100%; height:auto; }
.stage :deep(figcaption) { margin-top:5px; font-size:12px; line-height:1.3; font-style:italic; color:var(--model-muted); text-align:center; }
.stage :deep(h2) { font-size:13px; font-weight:650; letter-spacing:.07em; text-transform:uppercase; color:var(--model-muted); margin:0 0 8px; }
.stage :deep(ul) { list-style:none; margin:0; padding:0; }
.stage :deep(ul > li) { position:relative; padding-left:21px; margin:0 0 12px; font-size:18px; line-height:1.27; font-weight:500; }
.stage :deep(ul > li::before) { content:''; position:absolute; left:1px; top:.44em; width:8px; height:8px; background:var(--model-accent); transform:rotate(45deg); }
.stage :deep(ul ul) { margin:4px 0 0; }
.stage :deep(ul ul > li) { padding-left:17px; margin:0 0 3px; font-size:15.5px; line-height:1.3; font-weight:400; color:var(--fg-1); }
.stage :deep(ul ul > li::before) { left:2px; top:.56em; width:5px; height:5px; border-radius:50%; transform:none; background:var(--model-muted); }
.stage :deep(strong) { color:var(--model-accent); font-weight:700; }
.stage :deep(em) { font-style:italic; color:var(--blue); }
.stage :deep(mark) { background:none; color:var(--task-cls); font-weight:700; }
.stage :deep(a) { font-style:italic; color:var(--blue); text-decoration:none; border-bottom:1px solid color-mix(in srgb, var(--blue) 45%, transparent); }
.stage :deep(.katex) { font-size:1.04em; white-space:nowrap; }
</style>
