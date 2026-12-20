---
layout: model
part: 2
clicks: 3
---

# Test 4: neutrino reconstruction and entanglement in <LaTeX formula="t\bar t" /> dilepton

::subtitle::

Dileptonic <LaTeX formula="t\bar t\to b\ell^+\nu\;\bar b\ell^-\bar\nu" /> in simulation; benchmark and observable of <a href="https://doi.org/10.1140/epjc/s10052-022-10245-9">EPJC 82 (2022) 285</a>, only the reconstruction is ours

::stage::

<div class="qepage">
<NeutrinoInference :step="$clicks" />
<QePrecision />
</div>


::message::

**3.33%** on <LaTeX formula="\Delta" /> against 5.26% published, **5×** more stable under JES and <LaTeX formula="E_\mathrm{T}^\mathrm{miss}" /> shifts; the gain comes from **physics-supervised** pretraining

<style>
.qepage { display:grid; grid-template-columns:1fr 330px; gap:26px; align-items:center; }
:global(.slidev-layout .subtitle a) { color:var(--blue); text-decoration:none; font-style:italic; }
</style>

<!--
Test four is about the invisible particles. In dileptonic top pairs, two neutrinos escape, and we need them to boost into the top rest frames and read the spin correlations. They give one number, Delta: if it is greater than zero, the pair is entangled. ATLAS and CMS have observed this entanglement in data.

[click] The assignment head decides which b jet goes with which lepton.

[click] The generative head samples the two neutrino momenta, conditioned on everything observed.

[click] With the event completed, we rebuild both tops and measure Delta. Data and evaluation are those of the published benchmark; only the reconstruction is ours.

Precision on Delta: 3.3 percent, against 5.3 for the published method. With 1.5 percent of the training data, already 3.9, while from scratch gives 5.6. And five times more stable under detector calibration shifts.

One lesson: the grey curve, self-supervised pretraining only, does not help here. The gain comes from the supervised stage, where the model was taught neutrino inference with simulation truth. In physics, unlike language, we have exact labels in simulation, and we should use them.
-->
