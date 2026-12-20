<script setup>
// The HEP foundation-model tree: one trunk (pretraining on physics data), four boughs (what the model sees),
// leaves placed at their arXiv date on elliptical growth rings (one ring per year). Clicks grow it year by year.
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue'
import FoundationModelDetail from './FoundationModelDetail.vue'
import { modelById } from '../data/foundationModels.js'

const props = defineProps({
  leaves: { type: Array, required: true },
  step: { type: Number, default: 99 },          // 0: 2024, 1: to 2025, 2: to 2026, 3: focus on `focus`
  start: { type: String, default: '2024-01-01' },
  end: { type: String, default: '2027-01-01' },
  focus: { type: String, default: 'event' },
})

const LEVELS = [
  { key: 'raw', label: 'Raw detector', sub: 'hits, cells, waveforms', color: '#86b6e6' },
  { key: 'jet', label: 'Jet', sub: 'particles inside a jet', color: '#b6a3ea' },
  { key: 'event', label: 'Event', sub: 'the whole collision', color: '#e6bd6e' },
  { key: 'cross', label: 'Cross-domain', sub: 'HEP models reused elsewhere', color: '#7fcfaa' },
]

// geometry, in viewBox units (1000 x 400)
const W = 1000, H = 400, CX = 500, CY = 382, RX = 462, RY = 342
const R0 = 0.31, RH = 0.24, M = 0.2, GAP = 0.06
const FORK = { x: CX, y: CY - 0.11 * RY }
const t0 = Date.parse(props.start), t1 = Date.parse(props.end)
// each year's ring is as wide as its number of papers needs (sqrt), linear in time inside the ring
const yearW = computed(() => {
  const c = {}
  for (const l of props.leaves) c[l.date.slice(0, 4)] = (c[l.date.slice(0, 4)] ?? 0) + 1
  return c
})
function rOf(d) {
  const t = Date.parse(d), y0 = new Date(t0).getUTCFullYear(), y1 = new Date(t1).getUTCFullYear()
  const ws = []; for (let y = y0; y < y1; y++) ws.push(Math.sqrt(Math.max(4, yearW.value[y] ?? 0)))
  const tot = ws.reduce((a, b) => a + b, 0)
  let acc = 0
  for (let y = y0, k = 0; y < y1; y++, k++) {
    const a = Date.UTC(y, 0, 1), b = Date.UTC(y + 1, 0, 1)
    if (t < b || y === y1 - 1) return R0 + (1 - R0) * (acc + ws[k] * Math.min(1, Math.max(0, (t - a) / (b - a)))) / tot
    acc += ws[k]
  }
  return 1
}
const P = (th, r) => [CX + RX * r * Math.cos(th), CY - RY * r * Math.sin(th)]
const f = n => n.toFixed(1)

const YEARS = []
for (let y = new Date(t0).getUTCFullYear(); y < new Date(t1).getUTCFullYear(); y++) YEARS.push(y)
const rYear = y => rOf(`${y}-01-01`)

const sectors = computed(() => {
  const counts = LEVELS.map(l => props.leaves.filter(x => x.level === l.key).length)
  const w = counts.map(n => Math.max(n, 5))
  const total = w.reduce((a, b) => a + b, 0)
  const span = Math.PI - 2 * M - GAP * (LEVELS.length - 1)
  let th = Math.PI - M
  return LEVELS.map((l, i) => {
    const a = (span * w[i]) / total
    const s = { ...l, n: counts[i], hi: th, lo: th - a, mid: th - a / 2 }
    th -= a + GAP
    return s
  })
})

// label metrics: measured after mount, estimated before
const canvasEl = ref(null)
const pxToVb = ref(1.08)
const textW = ref({})
const NAME_PX = 8.4
function estimate(name) { return name.replace(/\$[^$]*\$/g, 'a').length * NAME_PX * 0.56 }
function labelW(l) { return (textW.value[l.name] ?? estimate(l.name)) * pxToVb.value + 4 }
const LABEL_H = 10.5

function measure() {
  const el = canvasEl.value
  if (!el || !el.clientWidth) return
  pxToVb.value = W / el.clientWidth
  const out = {}
  el.querySelectorAll('.lf .nm').forEach(n => { out[n.dataset.name] = n.getBoundingClientRect().width / (el.getBoundingClientRect().width / el.clientWidth) })
  textW.value = out
}

const layout = computed(() => {
  const sec = Object.fromEntries(sectors.value.map(s => [s.key, s]))
  const items = props.leaves.map((l, i) => ({ ...l, i, r: rOf(l.date), r0: rOf(l.date), s: sec[l.level], w: labelW(l) }))

  // initial angles: interleave by golden ratio so leaves of similar date start apart
  for (const s of sectors.value) {
    const g = items.filter(x => x.level === s.key).sort((a, b) => a.r - b.r)
    g.forEach((x, k) => {
      const slot = g.length <= 1 ? 0.5 : (k * 0.618034 + 0.31) % 1
      x.th = s.lo + (s.hi - s.lo) * (0.1 + 0.8 * slot)
    })
  }

  const out = (qx, qy) => Math.hypot((qx - CX) / RX, (CY - qy) / RY) > 0.985
  const side = x => {
    const [px] = P(x.th, x.r)
    const [, py] = P(x.th, x.r)
    if (x.force !== undefined) return x.force
    let left = Math.cos(x.th) < -0.05
    if (left && (px - x.w - 6 < 4 || out(px - x.w - 8, py))) left = false
    else if (!left && (px + x.w + 6 > W - 4 || out(px + x.w + 8, py))) left = true
    return left
  }
  const box = x => {
    const [px, py] = P(x.th, x.r)
    x.left = side(x)
    const a = x.left ? px - x.w - 7 : px - 4
    return [a, py - LABEL_H / 2, a + x.w + 11, py + LABEL_H / 2]
  }

  // relax: separate label boxes by sliding along the ring (angle), with at most ~1 month of radial slack
  const hits = (B, a) => B.reduce((n, C, b) => n + (b !== a && Math.min(B[a][2], C[2]) > Math.max(B[a][0], C[0]) && Math.min(B[a][3], C[3]) > Math.max(B[a][1], C[1]) ? 1 : 0), 0)
  for (let it = 0; it < 700; it++) {
    let moved = false
    const B = items.map(box)
    if (it % 25 === 12) items.forEach((x, a) => {
      // try the other side when it is free and stays inside the rim and canvas
      const keep = hits(B, a); if (!keep) return
      x.force = !x.left; const nb = box(x); const B2 = B.slice(); B2[a] = nb
      const inside = nb[0] > 4 && nb[2] < W - 4 && !out(nb[0], nb[1]) && !out(nb[2], nb[1])
      if (inside && hits(B2, a) < keep) B[a] = nb; else { x.force = undefined; B[a] = box(x) }
    })
    for (let a = 0; a < items.length; a++) {
      for (let b = a + 1; b < items.length; b++) {
        const A = B[a], C = B[b]
        const ox = Math.min(A[2], C[2]) - Math.max(A[0], C[0]) + 2
        const oy = Math.min(A[3], C[3]) - Math.max(A[1], C[1]) + 1.5
        if (ox <= 0 || oy <= 0) continue
        moved = true
        const x = items[a], y = items[b]
        const dir = x.th >= y.th ? 1 : -1
        const step = Math.min(0.012, 0.0009 * Math.min(ox, oy * 3))
        x.th += dir * step / Math.max(x.r, 0.4)
        y.th -= dir * step / Math.max(y.r, 0.4)
        const dr = x.r >= y.r ? 1 : -1
        x.r += dr * 0.0012; y.r -= dr * 0.0012
      }
    }
    for (const x of items) {
      const pad = 0.012
      x.th = Math.min(x.s.hi - pad, Math.max(x.s.lo + pad, x.th))
      x.r = Math.min(0.975, x.r0 + 0.04, Math.max(x.r0 - 0.04, x.r))
    }
    if (!moved) break
  }
  items.forEach(box)

  // branches: one main limb per sector along a gently bent radial line, a twig to every leaf
  const limbs = sectors.value.map(s => {
    const g = items.filter(x => x.level === s.key)
    const rMax = Math.max(RH + 0.12, ...g.map(x => x.r - 0.05))
    // limbs leave the trunk steeply and splay out to their sector's direction
    const thAt = r => s.mid + (Math.PI / 2 - s.mid) * 0.5 * Math.pow(1 - Math.min(1, (r - RH) / (rMax - RH)), 1.6)
    const along = r => P(thAt(r), r)
    // bough (fork -> hub) then limb (hub -> tip), sampled for a tapered outline
    const hub = along(RH)
    const c1 = [FORK.x, FORK.y - 0.1 * RY], c2 = P(thAt(RH) + (Math.PI / 2 - s.mid) * 0.25, RH * 0.6)
    const pts = []
    for (let k = 0; k <= 14; k++) {
      const t = k / 14, u = 1 - t
      pts.push([u * u * u * FORK.x + 3 * u * u * t * c1[0] + 3 * u * t * t * c2[0] + t * t * t * hub[0],
                u * u * u * FORK.y + 3 * u * u * t * c1[1] + 3 * u * t * t * c2[1] + t * t * t * hub[1]])
    }
    for (let k = 1; k <= 26; k++) pts.push(along(RH + ((rMax - RH) * k) / 26))
    const w0 = Math.min(6.5, 2.4 + 0.3 * s.n), w1 = 0.7
    const L = [], R = []
    pts.forEach((p, k) => {
      const q = pts[Math.min(k + 1, pts.length - 1)], o = pts[Math.max(k - 1, 0)]
      const dx = q[0] - o[0], dy = q[1] - o[1], len = Math.hypot(dx, dy) || 1
      const hw = (w0 + (w1 - w0) * Math.pow(k / (pts.length - 1), 0.8)) / 2
      L.push([p[0] - (dy / len) * hw, p[1] + (dx / len) * hw]); R.push([p[0] + (dy / len) * hw, p[1] - (dx / len) * hw])
    })
    const poly = 'M' + [...L, ...R.reverse()].map(p => f(p[0]) + ' ' + f(p[1])).join('L') + 'Z'
    const spine = 'M' + pts.map(p => f(p[0]) + ' ' + f(p[1])).join('L')
    const tip = pts[pts.length - 1]
    const twigs = g.map(x => {
      const ra = Math.min(rMax, Math.max(RH + 0.03, x.r - 0.085))
      const A = along(ra), Lp = P(x.th, x.r)
      const C = P(thAt(ra) * 0.45 + x.th * 0.55, (ra + x.r) / 2 + 0.015)
      return { i: x.i, d: `M${f(A[0])} ${f(A[1])}Q${f(C[0])} ${f(C[1])} ${f(Lp[0])} ${f(Lp[1])}`, w: 0.9 }
    })
    return { ...s, poly, spine, tip, twigs, grad: `fmg-${s.key}` }
  })

  return { items, limbs }
})

// clicks: grow ring by ring
const grown = ref(false)
const visibleYear = computed(() => (props.step >= YEARS.length - 1 ? 9999 : YEARS[0] + Math.max(0, props.step)))
const reach = computed(() => (!grown.value ? 0.0 : visibleYear.value >= YEARS[YEARS.length - 1] ? 1.04 : rYear(visibleYear.value + 1) + 0.01))
const focusOn = computed(() => props.step >= YEARS.length)
const shown = l => Number(l.date.slice(0, 4)) <= visibleYear.value && grown.value
const rank = computed(() => {
  const out = {}
  const byYear = {}
  for (const x of [...props.leaves].map((l, i) => ({ ...l, i })).sort((a, b) => (a.date < b.date ? -1 : 1))) {
    const y = x.date.slice(0, 4); byYear[y] = (byYear[y] ?? 0) + 1; out[x.i] = byYear[y]
  }
  return out
})

// interaction: model card for leaves with a curated record, the arXiv abstract otherwise
const selected = ref(null), highlightDate = ref(null)
function openLeaf(l) {
  const m = l.modelId ? modelById(l.modelId) : null
  if (m) { selected.value = m; highlightDate.value = l.date; return }
  if (l.arxiv) window.open(`https://arxiv.org/abs/${l.arxiv}`, '_blank', 'noopener')
}
function closeDetail() { selected.value = null; highlightDate.value = null }
const onKey = e => { if (e.key === 'Escape' && selected.value) closeDetail() }

let ro
onMounted(async () => {
  window.addEventListener('keydown', onKey)
  await nextTick()
  if (document.fonts?.ready) await document.fonts.ready
  measure()
  ro = new ResizeObserver(measure); if (canvasEl.value) ro.observe(canvasEl.value)
  requestAnimationFrame(() => requestAnimationFrame(() => { grown.value = true }))
})
onUnmounted(() => { window.removeEventListener('keydown', onKey); ro?.disconnect() })

const bandPath = (ra, rb) =>
  `M${f(CX - RX * rb)} ${CY}A${f(RX * rb)} ${f(RY * rb)} 0 0 1 ${f(CX + RX * rb)} ${CY}` +
  `L${f(CX + RX * ra)} ${CY}A${f(RX * ra)} ${f(RY * ra)} 0 0 0 ${f(CX - RX * ra)} ${CY}Z`
const arcPath = r => `M${f(CX - RX * r)} ${CY}A${f(RX * r)} ${f(RY * r)} 0 0 1 ${f(CX + RX * r)} ${CY}`
// rim for the bough names, sampled so a sector's mid-angle maps to a path length
const RIM = 1.04
const rim = (() => {
  const pts = [], len = [0]
  for (let k = 0; k <= 240; k++) pts.push(P(Math.PI - (Math.PI * k) / 240, RIM))
  for (let k = 1; k < pts.length; k++) len.push(len[k - 1] + Math.hypot(pts[k][0] - pts[k - 1][0], pts[k][1] - pts[k - 1][1]))
  return {
    d: 'M' + pts.map(p => f(p[0]) + ' ' + f(p[1])).join('L'),
    at: th => f(len[Math.round(((Math.PI - th) / Math.PI) * 240)]),
  }
})()
const pct = (x, y) => ({ left: `${(x / W) * 100}%`, top: `${(y / H) * 100}%` })

const motes = Array.from({ length: 18 }, (_, k) => {
  const a = Math.PI * (0.08 + 0.84 * ((k * 0.618034) % 1)), r = 0.45 + 0.5 * ((k * 0.414213) % 1)
  const [x, y] = P(a, r)
  return { ...pct(x, y), '--d': `${7 + (k % 5) * 1.6}s`, '--dl': `${-(k * 1.3) % 9}s` }
})
</script>

<template>
  <div class="fmg" :class="{ focus: focusOn, grown }">
    <div ref="canvasEl" class="canvas">
      <svg :viewBox="`0 0 ${W} ${H}`" class="sky" aria-hidden="true">
        <defs>
          <radialGradient id="fmg-glow" :cx="CX" :cy="CY" :r="RX" gradientUnits="userSpaceOnUse" gradientTransform="translate(0 0)">
            <stop offset="0" stop-color="#e6bd6e" stop-opacity=".16" />
            <stop offset=".45" stop-color="#e6bd6e" stop-opacity=".05" />
            <stop offset="1" stop-color="#93bde8" stop-opacity="0" />
          </radialGradient>
          <linearGradient v-for="s in layout.limbs" :id="s.grad" :key="s.key" gradientUnits="userSpaceOnUse"
            :x1="FORK.x" :y1="FORK.y" :x2="s.tip[0]" :y2="s.tip[1]">
            <stop offset="0" stop-color="#f5e2b3" />
            <stop offset=".28" :stop-color="s.color" stop-opacity=".95" />
            <stop offset="1" :stop-color="s.color" stop-opacity=".55" />
          </linearGradient>
          <linearGradient id="fmg-ground" x1="0" x2="1">
            <stop offset="0" stop-color="#e6bd6e" stop-opacity="0" />
            <stop offset=".5" stop-color="#e6bd6e" stop-opacity=".7" />
            <stop offset="1" stop-color="#e6bd6e" stop-opacity="0" />
          </linearGradient>
          <filter id="fmg-blur" x="-20%" y="-20%" width="140%" height="140%"><feGaussianBlur stdDeviation="3.2" /></filter>
          <clipPath id="fmg-reach">
            <ellipse class="reach" :cx="CX" :cy="CY" :rx="RX * 1.08" :ry="RY * 1.08" :style="{ transform: `scale(${reach / 1.08})` }" />
          </clipPath>
        </defs>

        <!-- canopy glow and growth rings -->
        <path :d="bandPath(0, 1.04)" fill="url(#fmg-glow)" />
        <path v-for="(y, k) in YEARS" :key="'b' + y" class="band" :class="{ now: y === visibleYear || (visibleYear > 3000 && k === YEARS.length - 1) }"
          :d="bandPath(rYear(y), k === YEARS.length - 1 ? 1 : rYear(y + 1))" />
        <path v-for="y in YEARS" :key="'r' + y" class="ring" :d="arcPath(rYear(y))" />
        <path class="ring outer" :d="arcPath(1)" />
        <path id="fmg-rim" :d="rim.d" fill="none" />
        <text v-for="s in sectors" :key="'h' + s.key" class="bough" :class="{ dim: focusOn && s.key !== focus, hot: focusOn && s.key === focus }" :style="{ color: s.color }" fill="currentColor">
          <textPath href="#fmg-rim" :startOffset="rim.at(s.mid)" text-anchor="middle">{{ s.label }}<tspan class="n" dx="5">{{ s.n }}</tspan></textPath>
        </text>

        <!-- ground -->
        <line :x1="20" :x2="W - 20" :y1="CY" :y2="CY" stroke="url(#fmg-ground)" stroke-width="1" />

        <g clip-path="url(#fmg-reach)">
          <g v-for="s in layout.limbs" :key="'l' + s.key" class="limb" :class="{ dim: focusOn && s.key !== focus, hot: focusOn && s.key === focus }">
            <path :d="s.poly" :fill="`url(#${s.grad})`" class="halo" filter="url(#fmg-blur)" />
            <path v-for="t in s.twigs" :key="t.i" :d="t.d" :stroke="s.color" :stroke-width="t.w" class="twig" />
            <path :d="s.poly" :fill="`url(#${s.grad})`" />
            <path :d="s.spine" class="pulse" pathLength="1" />
          </g>
        </g>

        <!-- trunk: pretraining on physics data -->
        <path class="trunk-halo" filter="url(#fmg-blur)"
          :d="`M${CX - 11} ${CY}C${CX - 6} ${CY - 6} ${CX - 4.5} ${FORK.y + 8} ${CX - 3.5} ${FORK.y}L${CX + 3.5} ${FORK.y}C${CX + 4.5} ${FORK.y + 8} ${CX + 6} ${CY - 6} ${CX + 11} ${CY}Z`" />
        <path class="trunk"
          :d="`M${CX - 11} ${CY}C${CX - 6} ${CY - 6} ${CX - 4.5} ${FORK.y + 8} ${CX - 3.5} ${FORK.y}L${CX + 3.5} ${FORK.y}C${CX + 4.5} ${FORK.y + 8} ${CX + 6} ${CY - 6} ${CX + 11} ${CY}Z`" />
        <circle :cx="CX" :cy="CY" r="2.6" class="seed" />
      </svg>

      <!-- year labels on the ground, both sides -->
      <template v-for="(y, k) in YEARS" :key="'y' + y">
        <span v-for="sgn in [-1, 1]" :key="sgn" class="yr" :class="{ on: y <= visibleYear }"
          :style="pct(CX + sgn * RX * ((rYear(y) + (k === YEARS.length - 1 ? 1 : rYear(y + 1))) / 2), CY + 9)">{{ y }}</span>
      </template>
      <span class="root" :style="pct(CX, CY + 9)">pretraining on physics data</span>

      <!-- leaves -->
      <button v-for="l in layout.items" :key="l.i" class="lf"
        :class="{ left: l.left, on: shown(l), dim: focusOn && l.level !== focus, eve: /^EveNet/.test(l.name), study: l.kind === 'study' }"
        :style="{ ...pct(...P(l.th, l.r)), '--c': l.s.color, '--k': rank[l.i] }"
        :title="`${l.date}  arXiv:${l.arxiv}${l.title ? '\n' + l.title : ''}`" @click="openLeaf(l)">
        <span class="dot"></span>
        <span class="txt">
          <span class="nm" :data-name="l.name"><EveText v-if="/EveNet/.test(l.name)" :text="l.name" /><MathText v-else :text="l.name" /></span>
        </span>
      </button>

      <span v-for="(m, k) in motes" :key="'m' + k" class="mote" :style="m"></span>
    </div>

    <FoundationModelDetail :model="selected" :highlight-date="highlightDate" @close="closeDetail" />
  </div>
</template>

<style scoped>
.fmg { position:relative; width:100%; height:100%; container-type:size; }
.canvas { position:absolute; left:50%; top:50%; transform:translate(-50%, -50%); width:min(100cqw, 250cqh); aspect-ratio:1000 / 400; }
.sky { position:absolute; inset:0; width:100%; height:100%; overflow:visible; }

.band { fill:#eceef1; fill-opacity:.012; transition:fill-opacity .8s, fill .8s; }
.band.now { fill:#e6bd6e; fill-opacity:.035; }
.ring { fill:none; stroke:#eceef1; stroke-opacity:.12; stroke-width:.7; stroke-dasharray:2 4; }
.ring.outer { stroke-opacity:.2; stroke-dasharray:none; }

.reach { transform-box:view-box; transform-origin:500px 382px; transition:transform 1.6s cubic-bezier(.2,.7,.2,1); }
.limb { transition:opacity .7s; }
.limb .halo { opacity:.45; }
.limb.hot .halo { opacity:.95; }
.limb.dim { opacity:.22; }
.twig { fill:none; stroke-opacity:.55; stroke-linecap:round; }
.pulse { fill:none; stroke:#fff6dc; stroke-width:1.6; stroke-linecap:round; stroke-dasharray:.05 .95; stroke-dashoffset:1; opacity:.7;
  animation:fmg-pulse 4.8s linear infinite; }
.limb:nth-child(2) .pulse { animation-delay:-1.2s; } .limb:nth-child(3) .pulse { animation-delay:-2.4s; } .limb:nth-child(4) .pulse { animation-delay:-3.6s; }
@keyframes fmg-pulse { to { stroke-dashoffset:0; } }

.trunk { fill:#f0d394; }
.trunk-halo { fill:#e6bd6e; opacity:.8; }
.seed { fill:#fff6dc; filter:drop-shadow(0 0 4px #e6bd6e) drop-shadow(0 0 10px #e6bd6e); }

.yr, .root { position:absolute; transform:translate(-50%, -50%); font-size:8.5px; font-weight:650; letter-spacing:.12em; color:var(--muted); opacity:.35; transition:opacity .6s, color .6s; }
.yr.on { opacity:.95; color:var(--champagne); }
.root { opacity:.8; letter-spacing:.08em; font-size:7.5px; font-weight:600; text-transform:uppercase; color:var(--gold); }

.bough { font-size:10.5px; font-weight:700; letter-spacing:.22em; text-transform:uppercase; transition:opacity .7s;
  filter:drop-shadow(0 0 6px color-mix(in srgb, currentColor 60%, transparent)); }
.bough .n { font-size:9px; letter-spacing:.04em; opacity:.75; }
.bough.dim { opacity:.35; }
.lf { position:absolute; display:flex; align-items:center; gap:4px; transform:translate(-3px, -50%); padding:0; border:0; background:none; cursor:pointer;
  color:var(--ink); font:inherit; text-align:left; opacity:0; transition:opacity .5s calc(.35s + var(--k) * 28ms), filter .3s; }
.lf.left { flex-direction:row-reverse; transform:translate(calc(-100% + 3px), -50%); text-align:right; }
.lf.on { opacity:1; }
.lf.on.dim { opacity:.28; transition-delay:0s; }
.dot { position:relative; flex:none; width:6px; height:6px; border-radius:50%; background:var(--c);
  box-shadow:0 0 0 1.5px color-mix(in srgb, var(--c) 30%, transparent), 0 0 9px 1px var(--c); transform:scale(.2); transition:transform .45s calc(.35s + var(--k) * 28ms) cubic-bezier(.3,1.6,.5,1); }
.lf.on .dot { transform:scale(1); }
.txt { display:flex; flex-direction:column; line-height:1.02; white-space:nowrap; }
.nm { font-size:8.6px; font-weight:650; letter-spacing:-.005em; }
.ref { font-size:5.9px; font-weight:500; color:var(--muted); letter-spacing:.02em; font-variant-numeric:tabular-nums; }
.lf:hover .nm { color:var(--c); }
.lf.study .dot { background:var(--paper); box-shadow:inset 0 0 0 1.3px var(--c), 0 0 6px 0 color-mix(in srgb, var(--c) 60%, transparent); }
.lf.study .nm { font-weight:500; font-style:italic; color:color-mix(in srgb, var(--ink) 78%, transparent); }
.lf:hover .dot { box-shadow:0 0 0 2px var(--c), 0 0 14px 3px var(--c); }

.lf.eve .nm { font-size:11px; }
.lf.eve .dot { width:9px; height:9px; background:#fff6dc; box-shadow:0 0 0 2px #e6bd6e, 0 0 14px 4px #e6bd6e; }
.lf.eve.on .dot::after { content:''; position:absolute; inset:-5px; border-radius:50%; border:1px solid #e6bd6e; animation:fmg-ping 2.4s ease-out infinite; }
@keyframes fmg-ping { from { transform:scale(.6); opacity:.9; } to { transform:scale(2.4); opacity:0; } }

.mote { position:absolute; width:2px; height:2px; border-radius:50%; background:#f5e2b3; box-shadow:0 0 6px #e6bd6e; opacity:0;
  animation:fmg-mote var(--d) ease-in-out infinite; animation-delay:var(--dl); pointer-events:none; }
@keyframes fmg-mote { 0% { opacity:0; transform:translate(0, 6px); } 40% { opacity:.55; } 100% { opacity:0; transform:translate(8px, -26px); } }

@media (prefers-reduced-motion: reduce) {
  .pulse, .mote, .lf.eve .dot::after { animation:none; }
  .reach, .lf, .dot { transition:none; }
}
</style>
