<script setup>
// Two problems from the analyses, then the model that answers both.
// step 0: the problems, step 1: the two questions, step 2: EveNet.
defineProps({ step: { type: Number, default: 0 } })
const logo = `${import.meta.env.BASE_URL}evenet-logo-gold.svg`
</script>

<template>
  <div class="reveal" :class="{ asked: step >= 1, answered: step >= 2 }">
    <div class="problems">
      <section>
        <p class="source">From the Higgs pair search</p>
        <ul>
          <li><strong>Many searches, many models, little data</strong>
            <ul>
              <li>one model per search: <em>repeated work</em></li>
              <li>few simulated signal events in some of them</li>
              <li>together, a cap on the search sensitivity</li>
            </ul>
          </li>
        </ul>
        <p class="q">What can we learn once and reuse across analyses?</p>
      </section>
      <section>
        <p class="source">From quantum-state measurements</p>
        <ul>
          <li><strong>Part of every event is invisible</strong>
            <ul>
              <li>neutrinos escape: <em>under-constrained</em></li>
              <li>not solvable from the visible particles</li>
              <li>poor estimates blur the quantum state</li>
            </ul>
          </li>
        </ul>
        <p class="q">What can we infer from incomplete observations?</p>
      </section>
    </div>

    <p class="bridge">Both ask for a model that is trained once and then reused.</p>

    <div class="flow">
    <svg class="links" viewBox="0 0 898 392" preserveAspectRatio="none" aria-hidden="true">
      <path class="l" pathLength="1" d="M220 98 C220 180 330 226 390 226" />
      <path class="r" pathLength="1" d="M678 98 C678 180 568 226 508 226" />
      <circle class="dot l" r="3.5">
        <animateMotion dur="2.6s" repeatCount="indefinite" calcMode="spline" keyTimes="0;1" keySplines=".45 0 .55 1" path="M220 98 C220 180 330 226 390 226" />
        <animate attributeName="opacity" dur="2.6s" repeatCount="indefinite" values="0;.9;.9;0" keyTimes="0;.15;.85;1" />
      </circle>
      <circle class="dot r" r="3.5">
        <animateMotion dur="2.6s" repeatCount="indefinite" calcMode="spline" keyTimes="0;1" keySplines=".45 0 .55 1" path="M678 98 C678 180 568 226 508 226" />
        <animate attributeName="opacity" dur="2.6s" repeatCount="indefinite" values="0;.9;.9;0" keyTimes="0;.15;.85;1" />
      </circle>
    </svg>
    </div>

    <div class="answer">
      <div class="mark" role="img" aria-label="EveNet logo">
        <i class="glow"></i>
        <i class="half left" :style="{ backgroundImage: `url(${logo})` }"></i>
        <i class="half right" :style="{ backgroundImage: `url(${logo})` }"></i>
      </div>
      <b class="evenet-wordmark">EveNet</b>
      <span>a foundation model: trained once on simulated collisions, then adapted to each analysis</span>
      <small><a href="https://doi.org/10.1038/s42256-026-01322-9" target="_blank">Nat. Mach. Intell. 8 (2026) 1682</a> · arXiv:2601.17126</small>
    </div>
  </div>
</template>

<style scoped>
.reveal { position:relative; height:392px; --eb:var(--eve-blue); --eo:var(--eve-orange); }

.problems { display:grid; grid-template-columns:1fr 1fr; gap:46px; transform:translateY(74px); transition:transform .8s cubic-bezier(.4,0,.2,1); }
.asked .problems { transform:translateY(22px); }
.answered .problems { transform:none; }
section + section { padding-left:34px; border-left:1px solid var(--hairline); }
.source { font-size:13px; font-weight:650; letter-spacing:.07em; text-transform:uppercase; color:var(--muted); margin:0 0 8px; }
.problems li { font-size:20px; }
.problems ul ul { max-height:110px; overflow:hidden; transition:max-height .7s cubic-bezier(.4,0,.2,1), opacity .4s; }
.problems ul ul li { font-size:16.5px; }
.answered .problems ul ul { max-height:0; opacity:0; }
.q { margin:10px 0 0 21px; font-size:16.5px; line-height:1.25; font-weight:650; font-style:italic; white-space:nowrap; color:var(--burgundy); opacity:0; transform:translateY(8px); transition:opacity .6s .25s, transform .6s .25s, margin .7s; }
.asked .q { opacity:1; transform:none; }
.answered .q { margin-top:2px; }
.answered section:first-child .q { color:var(--eb); }
.answered section:last-child .q { color:var(--eo); }

.bridge { position:absolute; left:0; right:0; top:238px; text-align:center; font-size:18px; font-weight:500; color:var(--ink); opacity:0; transition:opacity .5s; }
.asked .bridge { opacity:1; }
.answered .bridge { opacity:0; }

/* the two questions flow into the two halves of the mark */
.flow { position:absolute; left:50%; top:0; width:898px; height:392px; margin-left:-449px; pointer-events:none; }
.links { position:absolute; inset:0; width:100%; height:100%; pointer-events:none; }
.links path { fill:none; stroke-width:2; stroke-linecap:round; stroke-dasharray:1; stroke-dashoffset:1; vector-effect:non-scaling-stroke; opacity:0; transition:stroke-dashoffset .8s .45s cubic-bezier(.4,0,.2,1), opacity .1s .45s; }
.links .l { stroke:var(--eb); } .links .r { stroke:var(--eo); }
.answered .links path { stroke-dashoffset:0; opacity:1; }
.dot { visibility:hidden; }
.dot.l { fill:var(--eb); } .dot.r { fill:var(--eo); }
.answered .dot { visibility:visible; transition:visibility 0s 1.9s; }

.answer { position:absolute; left:0; right:0; top:158px; display:flex; flex-direction:column; align-items:center; pointer-events:none; }
.mark { position:relative; width:116px; height:116px; flex:none; }
.glow { position:absolute; inset:-34px; border-radius:50%; background:radial-gradient(closest-side, color-mix(in srgb, var(--eb) 20%, transparent), color-mix(in srgb, var(--eo) 13%, transparent) 55%, transparent); opacity:0; transition:opacity 1s 1.5s; }
.answered .glow { opacity:1; animation:breathe 4s 2.5s ease-in-out infinite alternate; }
@keyframes breathe { to { transform:scale(1.12); opacity:.65; } }
.half { position:absolute; inset:0; background-size:116px 116px; background-repeat:no-repeat; opacity:0; transition:transform 1s 1s cubic-bezier(.2,.8,.2,1), opacity .45s 1s; }
.half.left { clip-path:inset(0 50% 0 0); transform:translate(-70px,0) rotate(-70deg) scale(.6); }
.half.right { clip-path:inset(0 0 0 50%); transform:translate(70px,0) rotate(70deg) scale(.6); }
.answered .half { opacity:1; transform:none; }
.mark::after { content:''; position:absolute; inset:-7px; border-radius:50%; border:1.5px solid var(--brass); opacity:0; }
.answered .mark::after { animation:lock 1.1s 1.85s ease-out both; }
@keyframes lock { 0% { opacity:.8; transform:scale(.86); } 100% { opacity:0; transform:scale(1.4); } }

.answer b, .answer span, .answer small, .answer em { opacity:0; transform:translateY(10px); transition:opacity .7s, transform .7s; }
.answered .answer b { transition-delay:1.9s; } .answered .answer span { transition-delay:2.15s; } .answered .answer small { transition-delay:2.35s; }
.answered .answer b, .answered .answer span, .answered .answer small, .answered .answer em { opacity:1; transform:none; }
.answered .answer em { transition-delay:2.55s; }
.answer em { margin-top:3px; font-style:normal; font-size:15.5px; font-weight:700; }
.answer b { margin-top:4px; font-size:48px; line-height:1.05; font-weight:700; letter-spacing:-.04em; color:var(--ink); }
.answer span { margin-top:3px; font-size:20px; line-height:1.2; font-weight:600; color:var(--burgundy); }
.answer small { margin-top:4px; font-size:14px; line-height:1.25; color:var(--muted); }
.answer a { font-style:italic; color:var(--blue); text-decoration:none; border-bottom:1px solid color-mix(in srgb, var(--blue) 45%, transparent); }
.answered .answer a { pointer-events:auto; }
</style>
