<script setup>
// Itemized pages: part track, a title, blocks whose h2 states each block's message, and one message for the page.
defineProps({ part: { type: Number, default: 0 }, cols: { type: String, default: '1fr 1fr' } })
</script>

<template>
  <main class="slidev-layout faculty forum">
    <Track :at="part" />
    <header><slot/></header>
    <div v-if="$slots.top" class="top"><slot name="top"/></div>
    <div class="body" :style="{ gridTemplateColumns: $slots.right ? cols : '1fr' }">
      <section><slot name="left"/></section>
      <section v-if="$slots.right" class="right"><slot name="right"/></section>
    </div>
    <div v-if="$slots.wide" class="wide"><slot name="wide"/></div>
    <div v-if="$slots.message" class="message"><slot name="message"/></div>
  </main>
</template>

<style scoped>
.slidev-layout.forum { padding:16px 40px 24px; display:flex; flex-direction:column; }
header { position:relative; min-height:38px; padding-bottom:10px; border-bottom:1px solid var(--hairline); }
header::after { content:''; position:absolute; left:0; bottom:-2px; width:58px; height:3px; background:linear-gradient(90deg, var(--gold), var(--champagne)); }
header :deep(h1) { margin:0; font-size:30px; line-height:1.14; font-weight:620; letter-spacing:-.032em; color:var(--ink); }
.body { flex:1; min-height:0; display:grid; gap:34px; padding-top:15px; align-items:start; }
.body section { min-width:0; }
.right { align-self:stretch; }
.forum :deep(h2) { margin:0 0 5px; padding:0; font-size:17px; line-height:1.25; font-weight:680; letter-spacing:-.012em; color:var(--gold); }
.forum :deep(ul + h2), .forum :deep(p + h2) { margin-top:12px; }
.forum :deep(ul) { list-style:none; margin:0; padding:0; }
.forum :deep(ul > li) { position:relative; padding-left:17px; margin:0 0 9px; font-size:15.5px; line-height:1.32; font-weight:400; color:var(--fg-1); }
.forum :deep(ul > li::before) { content:''; position:absolute; left:2px; top:.5em; width:6px; height:6px; border-radius:50%; background:var(--gold); }
.forum :deep(ul ul) { margin:2px 0 0; }
.forum :deep(ul ul strong) { color:var(--fg-1); font-weight:600; }
.forum :deep(ul ul > li) { padding-left:15px; margin:0 0 1px; font-size:13.5px; line-height:1.3; font-weight:400; color:var(--muted); }
.forum :deep(ul ul > li::before) { left:2px; top:.62em; width:6px; height:1.5px; border-radius:0; background:rgba(154,163,175,.55); }
.forum :deep(strong) { font-weight:700; color:var(--ink); }
.forum :deep(em) { font-style:normal; font-weight:650; color:var(--gold); }
.forum :deep(p) { margin:0; }
.forum :deep(figure) { margin:0; }
.forum :deep(figure img) { display:block; width:100%; max-height:var(--fig, 300px); object-fit:contain; }
.forum :deep(figcaption) { margin-top:4px; font-size:12px; line-height:1.3; color:var(--muted); text-align:center; }
.forum :deep(.katex) { font-size:1.03em; }
.forum :deep(a) { color:var(--blue); text-decoration:none; border-bottom:1px solid color-mix(in srgb, var(--blue) 40%, transparent); }
.top { padding-top:8px; }
.wide { margin-top:10px; padding-top:10px; border-top:1px solid var(--hairline); }
.message { margin-top:8px; padding:9px 0 0; border-top:1.5px solid var(--gold); font-size:16px; line-height:1.3; font-weight:650; color:var(--ink); }
.message :deep(p) { margin:0; }
.message :deep(strong) { color:var(--gold); }
.body section > :deep(*), .wide > :deep(*) { animation:rise .55s both; }
.body section > :deep(:nth-child(2)), .wide > :deep(:nth-child(2)) { animation-delay:.08s; }
.body section > :deep(:nth-child(3)) { animation-delay:.22s; } .body section > :deep(:nth-child(4)) { animation-delay:.30s; }
.body section > :deep(:nth-child(5)) { animation-delay:.44s; } .body section > :deep(:nth-child(6)) { animation-delay:.52s; }
.body section > :deep(:nth-child(7)) { animation-delay:.66s; } .body section > :deep(:nth-child(8)) { animation-delay:.74s; }
.body .right > :deep(*) { animation-delay:.35s; }
.message { animation:rise .6s .95s both; }
@keyframes rise { from { opacity:0; transform:translateY(9px); } }
</style>
