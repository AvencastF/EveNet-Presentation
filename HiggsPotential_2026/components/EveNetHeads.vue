<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import { animate } from 'animejs'
import { useSlideContext } from '@slidev/client'

const props = withDefaults(defineProps<{ mode: 'deterministic' | 'generative'; step?: number }>(), { step: 99 })
const { $nav, $page, $renderContext } = useSlideContext()
const motion = reactive({ phase: 0.75 })
const reduced = ref(false)
const hidden = ref(false)
const running = computed(() => $nav.value.currentPage === $page.value && ['slide','presenter'].includes($renderContext.value) && !hidden.value)
let loop: ReturnType<typeof animate> | undefined
let media: MediaQueryList | undefined
const clamp = (v:number) => Math.max(0, Math.min(1,v))
const progress = computed(() => { const t=clamp((motion.phase-.12)/.6); return t*t*(3-2*t) })
// One column is talked through per click: earlier columns rest in their final state, later ones wait.
const on = (k:number) => props.step >= k+1
const prog = (k:number) => props.step > k+1 ? 1 : props.step === k+1 ? progress.value : 0
const spin = (k:number) => props.step === k+1 ? motion.phase*360 : 0
const colors = ['var(--task-cls)','var(--task-asg)','var(--task-seg)']
const clusterX = [48,135,222]
const eventPoints = Array.from({length:33},(_,i)=>({g:i%3,x:clusterX[i%3]+Math.cos(i*2.4)*(7+i%6*3.6),y:84+Math.sin(i*2.4)*(7+i%5*4)}))
const processes = ['t\\bar t','W+\\text{jets}','Z+\\text{jets}']
const questions = ['Which process produced this event?','Which object is which decay product?','What are the parent particles?']
const outputs = ['One probability per process','For a decay chain that we specify','And which objects belong to each']
const particles = Array.from({length:12},(_,i)=>({x:31+i%4*37,y:52+Math.floor(i/4)*44,g:[0,0,1,2,1,0,2,2,0,1,1,2][i]}))
const cloud = Array.from({length:16},(_,i)=>({x:37+i%4*19,y:50+Math.floor(i/4)*22,dx:Math.sin(i*2.1)*20,dy:Math.cos(i*1.8)*20,masked:[1,3,6,8,11,14].includes(i)}))
const invisible = Array.from({length:10},(_,i)=>({x:305+(i%2)*38+Math.cos(i*2.4)*12,y:80+(i%2)*38+Math.sin(i*2.4)*12,nx:282+(i%5)*17,ny:38+Math.floor(i/5)*100}))
const mix=(a:number,b:number,t:number)=>a+(b-a)*t
function sync() {
  loop?.cancel()
  if(running.value) loop=animate(motion,{phase:{from:0,to:1},duration:3600,ease:'linear',loop:true})
  else motion.phase=.85
}
function preference(){reduced.value=!!media?.matches}
function visibility(){hidden.value=document.hidden}
onMounted(()=>{media=window.matchMedia('(prefers-reduced-motion: reduce)'); media.addEventListener('change',preference);document.addEventListener('visibilitychange',visibility);preference();visibility();sync()})
watch(running,sync)
onBeforeUnmount(()=>{loop?.cancel();media?.removeEventListener('change',preference);document.removeEventListener('visibilitychange',visibility)})
</script>

<template>
  <div class="iml-tasks" :data-mode="mode" :data-running="running" :data-phase="motion.phase">
    <template v-if="mode==='deterministic'">
      <div class="task-columns">
        <section v-for="(name,k) in ['Classification','Assignment','Segmentation']" :key="name" :class="{waiting:!on(k)}" :style="{'--task-color':colors[k]}">
          <div class="task-heading"><span class="task-dot"/><h2>{{name}}</h2></div>
          <div class="task-diagram">
            <svg v-if="k===0" viewBox="0 0 270 215" role="img" aria-label="An event is compared with three physics processes and receives one probability for each">
              <g v-for="(x,j) in clusterX" :key="j">
                <foreignObject :x="x-42" y="14" width="84" height="26"><div class="math-label proc"><LaTeX :formula="processes[j]" /></div></foreignObject>
                <ellipse :cx="x" cy="84" rx="38" ry="36" fill="var(--task-color)" :fill-opacity="j===0 ? .04+.1*prog(0) : .04" stroke="var(--task-color)" stroke-opacity=".35" stroke-dasharray="3 5" />
                <rect :x="x-30" y="178" width="60" height="9" rx="4.5" fill="var(--model-line)" />
                <rect :x="x-30" y="178" :width="mix(20,[54,9,5][j],prog(0))" height="9" rx="4.5" fill="var(--task-color)" :style="{opacity:j===0 ? 1 : .55}" />
              </g>
              <circle v-for="(p,i) in eventPoints" :key="i" :cx="p.x" :cy="p.y" r="3" fill="var(--task-color)" :style="{opacity:.55}" />
              <circle :cx="mix(135,48,prog(0))" :cy="mix(150,84,prog(0))" r="8" fill="var(--model-bg)" stroke="var(--model-fg)" stroke-width="2.2" />
              <text x="135" y="206" text-anchor="middle" class="svg-note">probability</text>
            </svg>
            <svg v-if="k===1" viewBox="0 0 270 215" role="img" aria-label="Three of six jets are matched to the three decay products of a top quark">
              <path d="M128 31 L58 89 M128 31 L188 58 M188 58 L154 107 M188 58 L226 107" fill="none" stroke="var(--model-muted)" stroke-opacity=".65" stroke-width="1.5"/>
              <g v-for="(x,j) in [58,154,226]" :key="x">
                <path :d="`M${[32,113,235][j]} 178 Q${x} 145 ${x} ${j===0?109:128}`" fill="none" stroke="var(--task-color)" stroke-width="2.2" pathLength="100" stroke-dasharray="100" :stroke-dashoffset="100*(1-prog(1))" />
              </g>
              <circle v-for="j in 6" :key="j" :cx="32+(j-1)*40.6" cy="178" r="6" :fill="[1,3,6].includes(j) && prog(1)>.5 ?'var(--task-color)':'var(--model-muted)'"/>
              <text x="135" y="206" text-anchor="middle" class="svg-note">reconstructed objects</text>
              <foreignObject x="114" y="6" width="28" height="29"><div class="math-label"><LaTeX formula="t" /></div></foreignObject>
              <foreignObject x="194" y="34" width="30" height="29"><div class="math-label"><LaTeX formula="W" /></div></foreignObject>
              <foreignObject v-for="(f,j) in ['b','q','\\bar q']" :key="f" :x="[44,140,212][j]" :y="j===0?80:98" width="28" height="29"><div class="math-label"><LaTeX :formula="f"/></div></foreignObject>
            </svg>
            <svg v-if="k===2" viewBox="0 0 270 215" role="img" aria-label="Eight of ten objects are grouped into two top quarks and a Z boson">
              <g v-for="(group,j) in [{x:66,y:80,n:3,f:'t'},{x:204,y:80,n:3,f:'\\bar t'},{x:135,y:165,n:2,f:'Z'}]" :key="j">
                <ellipse :cx="group.x" :cy="group.y" rx="50" ry="31" fill="var(--task-color)" :fill-opacity=".03+.09*prog(2)" stroke="var(--task-color)" stroke-width="1.7" pathLength="100" stroke-dasharray="100" :stroke-dashoffset="100*(1-prog(2))" />
                <circle v-for="i in group.n" :key="i" :cx="group.x+(i-(group.n+1)/2)*24" :cy="group.y+(i%2?6:-6)" r="6" :fill="prog(2)>.5 ? 'var(--task-color)' : 'var(--model-muted)'" />
                <foreignObject :x="group.x-20" :y="group.y-58" width="40" height="28" :style="{opacity:prog(2)}"><div class="math-label"><LaTeX :formula="group.f" /></div></foreignObject>
              </g>
              <circle cx="30" cy="165" r="6" fill="var(--model-muted)"/><circle cx="240" cy="165" r="6" fill="var(--model-muted)"/>
            </svg>
          </div>
          <p class="task-question">{{questions[k]}}</p>
          <p class="task-purpose">{{outputs[k]}}</p>
        </section>
      </div>
    </template>
    <template v-else>
      <div class="generation-columns">
        <section v-for="(name,k) in ['Self-supervised generation','Supervised generation']" :key="name" :class="{waiting:!on(k)}" :style="{'--task-color':k===0?'var(--task-ssl)':'var(--task-sup)'}">
          <h2>{{name}}</h2>
          <div class="gen-diagram">
            <div class="gen-stages"><span>{{k===0?'Part of the event hidden by noise':'Observed event'}}</span><span>{{k===0?'Recovered event':'Samples of the invisible particles'}}</span></div>
            <svg viewBox="0 0 390 172" role="img" :aria-label="k===0?'Self-supervised denoising of perturbed observed features':'Truth-supervised generation of invisible particles conditioned on the observed event'">
              <path d="M122 89 H166 M222 89 H266" stroke="var(--model-muted)" stroke-opacity=".6" stroke-width="1.5"/>
              <path d="M260 85 L266 89 L260 93" fill="none" stroke="var(--model-muted)"/>
              <circle cx="194" cy="89" r="26" fill="transparent" :stroke="k===0?'var(--task-ssl)':'var(--task-sup)'" stroke-opacity=".6"/>
              <circle cx="194" cy="89" r="20" fill="none" :stroke="k===0?'var(--task-ssl)':'var(--task-sup)'" stroke-width="2" stroke-dasharray="24 102" :transform="`rotate(${spin(k)} 194 89)`"/>
              <circle v-for="(p,i) in cloud" :key="i" :cx="p.x+(k===0&&p.masked?p.dx:0)" :cy="p.y+(k===0&&p.masked?p.dy:0)" r="3.7" :fill="k===0&&p.masked?'var(--task-ssl)':'var(--model-muted)'" />
              <template v-if="k===0">
                <circle v-for="(p,i) in cloud" :key="i" :cx="p.x+248+(p.masked?p.dx*(1-prog(0)):0)" :cy="p.y+(p.masked?p.dy*(1-prog(0)):0)" r="3.7" :fill="p.masked?'var(--task-ssl)':'var(--model-muted)'"/>
              </template>
              <template v-else>
                <circle v-for="(p,i) in invisible" :key="i" :cx="mix(p.nx,p.x,prog(1))" :cy="mix(p.ny,p.y,prog(1))" r="3.5" fill="var(--task-color)" :style="{opacity:i%2 ? .55 : 1}"/>
                <ellipse cx="305" cy="80" rx="22" ry="20" fill="none" stroke="var(--task-color)" :stroke-opacity=".45*prog(1)" stroke-dasharray="3 4"/>
                <ellipse cx="343" cy="118" rx="22" ry="20" fill="none" stroke="var(--task-color)" :stroke-opacity=".45*prog(1)" stroke-dasharray="3 4"/>
                <circle cx="52" cy="146" r="4" fill="var(--task-color)"/><circle cx="65" cy="146" r="4" fill="var(--task-color)" :style="{opacity:.55}"/><text x="75" y="150" class="svg-note" style="text-anchor:start">noise</text>
                <foreignObject x="262" y="66" width="24" height="28"><div class="math-label gen-math"><LaTeX formula="\nu" /></div></foreignObject><foreignObject x="366" y="104" width="24" height="28"><div class="math-label gen-math"><LaTeX formula="\bar\nu" /></div></foreignObject>
              </template>
            </svg>
          </div>
          <p class="learning-signal">{{k===0?'Learns from the input itself.':'Learns from simulation truth.'}}</p>
          <p class="gen-purpose">{{k===0?'Hide part of an event, then recover it.':'Sample the invisible particles, given the event.'}}</p>
          <div class="truth-note">{{k===0?'No labels needed, so it scales to very large samples.':'Each sample is one consistent answer; many samples give a distribution.'}}</div>
        </section>
      </div>
    </template>
  </div>
</template>

<style scoped>
.iml-tasks { margin-top:0; color:var(--model-fg); }
.task-common { display:flex; align-items:center; gap:15px; height:42px; border-bottom:1px solid var(--model-line); color:var(--model-muted); font-size:15px; }
.task-common strong { color:var(--model-fg); font-weight:500; }
.flow-arrow { color:var(--task-asg); }
.task-common-end { margin-left:auto; color:var(--model-muted); font-size:13px; }
.task-columns { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:30px; margin-top:14px; }
.iml-tasks section { transition:opacity .6s, filter .6s; }
.iml-tasks section.waiting { opacity:.3; filter:grayscale(1); }
.svg-note { font-size:11px; fill:var(--model-muted); text-anchor:middle; font-family:inherit; }
.math-label.proc { font-size:15px!important; color:var(--task-color); }
.task-columns section { min-width:0; }
.task-heading { display:flex; align-items:center; gap:9px; }
.task-dot { width:7px; height:7px; background:var(--task-color); border-radius:50%; }
.iml-tasks h2 { margin:0!important; text-transform:none!important; letter-spacing:-.01em!important; font-size:21px!important; font-weight:650!important; color:var(--task-color)!important; line-height:1.25!important; }
.task-diagram { margin-top:12px; }
.task-diagram svg { width:100%; height:226px; display:block; overflow:hidden; }
.math-label { font-size:18px!important; line-height:27px!important; text-align:center; color:var(--model-fg); }
.diagram-caption { font-size:14px; font-weight:550; color:var(--model-fg); text-align:center; margin:4px 0 15px; }
.iml-tasks .task-question { white-space:nowrap; font-size:15px; line-height:1.3; font-weight:600; color:var(--model-fg); margin:10px 0 6px; text-align:center; }
.iml-tasks .task-purpose { font-size:15px; line-height:1.35; color:var(--model-muted); margin:0; text-align:center; }
.task-footnote { font-size:12px!important; color:var(--model-muted); line-height:1.3!important; margin:24px 0 0!important; }
.generation-columns { display:grid; grid-template-columns:1fr 1fr; gap:44px; margin-top:16px; }
.generation-columns section+section { border-left:1px solid var(--model-line); padding-left:27px; }
.gen-kicker { color:var(--model-muted); font-size:12px; letter-spacing:.02em; margin-bottom:7px; }
.gen-stages { display:flex; justify-content:space-between; gap:15px; color:var(--model-muted); font-size:12px; margin:18px 0 0; }
.gen-stages span { max-width:48%; }
.gen-stages span:last-child { text-align:right; }
.gen-diagram svg { width:100%; height:176px; display:block; overflow:hidden; }
.gen-math { font-size:15px!important; }
.iml-tasks .learning-signal { color:var(--task-color); font-size:20px; font-weight:500; line-height:1.3; margin:9px 0 10px; }
.iml-tasks .gen-purpose { font-size:16px; line-height:1.4; color:var(--model-fg); margin:0 0 12px; }
.truth-note { font-size:14px; color:var(--model-muted); border-left:2px solid var(--task-color); padding-left:10px; }
.iml-tasks[data-mode='generative'] .task-footnote { margin-top:22px!important; }
</style>
