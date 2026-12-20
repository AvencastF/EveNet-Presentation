<script setup>
// A bold box that marks a result as the speaker's own paper. Header use: place after the slide title.
// Inline use (inline): a chip inside running text.
defineProps({ j: String, r: String, href: String, note: String, label: { type: String, default: 'My paper' }, papers: Array, inline: Boolean })
</script>

<template>
  <a v-if="inline" class="mp-chip" :href="href" target="_blank" rel="noopener noreferrer"><i>{{ label }}</i><b>{{ j }}</b><span v-if="r">{{ r }}</span></a>
  <div v-else class="mp" :class="{ multi: papers && papers.length > 1 }">
    <i>{{ papers && papers.length > 1 && label === 'My paper' ? 'My papers' : label }}</i>
    <template v-if="papers"><p v-for="[pj, pr, ph] in papers" :key="pj"><a :href="ph" target="_blank" rel="noopener noreferrer"><b>{{ pj }}</b></a><span v-if="pr">{{ pr }}</span></p></template>
    <p v-else><a :href="href" target="_blank" rel="noopener noreferrer"><b>{{ j }}</b></a><span v-if="r">{{ r }}</span></p>
    <small v-if="note">{{ note }}</small>
  </div>
</template>

<style scoped>
.mp { position:absolute; right:0; top:-6px; z-index:4; padding:4px 11px 5px; border:1.6px solid var(--mine); border-radius:7px; background:color-mix(in srgb, var(--mine) 7%, var(--paper)); text-align:left; }
.mp i, .mp-chip i { display:block; font-style:normal; font-size:11px; font-weight:800; letter-spacing:.09em; text-transform:uppercase; color:var(--mine); line-height:1.3; }
.mp p { display:flex; gap:8px; align-items:baseline; margin:0; white-space:nowrap; line-height:1.3; }
.mp b { font-size:14px; font-weight:750; color:var(--ink); }
.mp a { text-decoration:none; border:0; color:inherit; }
.mp span { font-size:11.5px; font-weight:500; color:var(--muted); }
.mp small { display:block; margin-top:1px; font-size:10.5px; line-height:1.3; color:var(--muted); white-space:nowrap; }
.mp.multi { display:grid; grid-template-columns:auto 1fr; column-gap:10px; align-items:center; top:-8px; padding:3px 11px 4px; }
.mp.multi i { grid-row:1 / 3; width:52px; line-height:1.2; }
.mp.multi p { grid-column:2; line-height:1.22; }
.mp.multi b { font-size:13px; }
.mp-chip { display:inline-flex; align-items:baseline; gap:6px; padding:1px 8px 2px; border:1.4px solid var(--mine); border-radius:6px; background:color-mix(in srgb, var(--mine) 7%, var(--paper)); text-decoration:none; white-space:nowrap; vertical-align:baseline; font-style:normal; }
.mp-chip i { display:inline; font-size:.6em; }
.mp-chip b { font-style:normal; font-size:.8em; font-weight:750; color:var(--ink); }
.mp-chip span { font-size:.68em; font-weight:500; color:var(--muted); }
</style>
