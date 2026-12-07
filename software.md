---
layout: page
title: "Software"
subtitle: "Twelve free research tools, tested in public and archived with DOIs."
permalink: /software/
description: "Open-source software by Tanvir Mahmud Mahim: ramansep, kpenvelope, sqzcomb, absnoise, cavsqueeze, sparq-triage, vacspin, hamop, fabtwin, fracpll, lockkernel and labplan: tools for Raman analysis of 2D materials, nitride semiconductor devices, squeezed light, superconducting thermal detectors, spin squeezing, single-photon-emitter screening, materials modeling, yield-aware optical design, color-center spin-light interfaces, frequency-synthesizer design, synchronization and measurement planning, maintained under the TaN-MM-Org organization."
---

Twelve research tools grew out of the <a href="{{ '/research/' | relative_url }}">research projects</a>. They are free and open source, live under the <a href="https://github.com/TaN-MM-Org" rel="noopener">TaN-MM-Org</a> organization on GitHub, and each installs with one <code>pip install</code> command.

All twelve are built the same way. Automated tests run in public on every change and compare the main results with textbook formulas, published results or a second calculation done another way. Built-in constants carry a citation. Each package says what it does not do, and stops with an explanation when the data cannot answer the question. Each release is archived on Zenodo with its own DOI.

They are also made for a lab's own measurements. Most can plan a measurement before it is taken (which settings to measure, and how many repeats a target error bar will cost) and then fit the data with error bars. labplan does just that planning and fitting, for any model you can write as a Python function.

## Which tool does what

<div class="table-scroll">
<table class="tool-table">
<thead><tr><th>Tool</th><th>What it is for</th><th>Latest</th></tr></thead>
<tbody>
<tr><td><a href="#ramansep">ramansep</a></td><td>Raman maps of 2D materials: separate strain from extra charge</td><td class="ver">0.18.0</td></tr>
<tr><td><a href="#kpenvelope">kpenvelope</a></td><td>Nitride semiconductors (GaN, AlN): from layers to transistors</td><td class="ver">0.42.0</td></tr>
<tr><td><a href="#sqzcomb">sqzcomb</a></td><td>Squeezed light from ring resonators</td><td class="ver">0.22.0</td></tr>
<tr><td><a href="#absnoise">absnoise</a></td><td>Built-in noise of superconducting junctions and thermal detectors</td><td class="ver">0.18.0</td></tr>
<tr><td><a href="#cavsqueeze">cavsqueeze</a></td><td>Spin ensembles in resonators driven into quieter states</td><td class="ver">1.22.0</td></tr>
<tr><td><a href="#sparq">SPARQ</a></td><td>Screening candidate single-photon sources</td><td class="ver">0.17.0</td></tr>
<tr><td><a href="#vacspin">vacspin</a></td><td>Diamond color centers as quantum memories that talk to light</td><td class="ver">0.12.0</td></tr>
<tr><td><a href="#hamop">hamop</a></td><td>One material model, every property</td><td class="ver">0.19.0</td></tr>
<tr><td><a href="#fabtwin">fabtwin</a></td><td>Optical coatings designed for a machine's real errors</td><td class="ver">0.14.0</td></tr>
<tr><td><a href="#fracpll">fracpll</a></td><td>Frequency synthesizers (phase-locked loops) from measured parts</td><td class="ver">0.10.0</td></tr>
<tr><td><a href="#lockkernel">lockkernel</a></td><td>When a crowd of oscillators starts to beat together</td><td class="ver">1.8.0</td></tr>
<tr><td><a href="#labplan">labplan</a></td><td>Plan, fit and document a calibration of any model</td><td class="ver">0.11.0</td></tr>
</tbody>
</table>
</div>

The latest releases came out between late November and early December 2026. Two of them add new science. hamop 0.17 computes how a 2D semiconductor absorbs light when the excited electron and the hole it leaves behind bind into an exciton, works out the light absorbed by point defects, and takes the matrices of a first-principles calculation directly. sqzcomb 0.20 adds the Raman noise of glass and the timing noise it causes in soliton microcombs. Then, on 3 December, all twelve tools got easier documentation: each README is now a short overview with a first example, and the examples, the list of functions, the checks and the limits each have their own page, in plainer words. That last update changes no code and no result. On 4 December, sqzcomb 0.21 and labplan 0.8 followed the revised version of our Raman timing-noise manuscript: sqzcomb checks whether a comb's stated pump power, linewidth and detuning can hold a soliton at all, and plans a detuning scan that tests the Raman noise, and labplan gives the chance that a planned measurement rejects a wrong model. On 5 December, kpenvelope 0.39, hamop 0.18 and labplan 0.9 followed our manuscript on Mg-capped GaN hole gases: kpenvelope works out what scatters the holes and the quantum corrections that decide whether a gas conducts better or worse on cooling, hamop computes how a disordered 2D metal loses its conductance, and labplan fits several samples at once with shared and own parameters. On 6 December, kpenvelope 0.40, hamop 0.18.1 and labplan 0.10 made these new tools faster and more robust, with the same results, and kpenvelope 0.41 added the full theory of how the interaction between holes changes the conductance and the Hall effect at any temperature, not only in its two limits, checked against the published formulas and by redoing the main fit of the manuscript. Later on 6 December every tool got a further upgrade, each closing a gap its own limits page listed or a feature its competitors offer: labplan 0.11 (correlated reading errors, bounds, robust fits, profile intervals), fracpll 0.10 (fourth-order filters, filter resistor noise, the jitter-optimal bandwidth), lockkernel 1.8 (a direct simulation of coupled oscillators), absnoise 0.18 (modified Allan and Hadamard variances with exact intervals), vacspin 0.12 (strong coupling solved exactly), SPARQ 0.17 (lifetimes at high count rates, random starts), cavsqueeze 1.22 (an honest test of squeezing), fabtwin 0.14 (needle optimization), ramansep 0.18 (overlapping Voigt peaks), sqzcomb 0.22 (quantum noise beyond small fluctuations), hamop 0.19 (the Hall coefficient) and kpenvelope 0.42 (a faster solver on fine grids). Earlier results stay the same, apart from the fixes each changelog lists.

Every release is checked the same way. New features are tested against an exact answer, a published number or a second, independent calculation, the limits that could not be closed are still listed with the reason, and each changelog on GitHub lists every change.

## The tools in detail

<section class="project" id="ramansep">
<h3>ramansep</h3>
<p class="project-meta">Raman maps of 2D materials · separating strain from doping</p>
<p>When an atomically thin material such as MoS<sub>2</sub> is stretched, or picks up extra electric charge, its Raman peaks shift. Both effects move the same peaks, so one peak alone cannot tell them apart. ramansep combines peaks that respond differently and turns a Raman map into separate maps of strain and charge, each with error bars. With three or more peaks it also flags any pixel that strain and charge alone cannot explain. It ships cited coefficients for MoS<sub>2</sub> and graphene, and its tests reproduce the edge-charge result of the nanoribbon study on the Research page.</p>
<p class="release-note"><strong>Latest new features (0.18.0).</strong> Two overlapping peaks whose shape is broadened by the spectrometer (Voigt peaks) can now be fitted together, so neither pulls the other's position; before, only the plain Lorentzian shape could be fitted this way. On a noiseless test pair the positions come out exact, where fitting each peak alone, or both with the wrong shape, puts them off by about 0.02 cm<sup>-1</sup>. (0.17.0 chose the smoothing of a map from the data itself and made large maps much faster.)</p>
<p><code>pip install ramansep</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/ramansep" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/ramansep/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22014913" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/ramansep/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="kpenvelope">
<h3>kpenvelope</h3>
<p class="project-meta">Nitride semiconductors · from a stack of layers to a working transistor</p>
<p>It began with one question: what energy levels do holes (missing electrons) have when they are trapped in a thin GaN layer? That is the physics behind the hole-mass study on the Research page. The package has since grown to cover the path from a stack of layers to a working transistor: the charges and electron densities of nitride stacks, with fits to measured C-V and Hall data; current, traps, self-heating and breakdown in 2D and 3D devices; quantum transport; electron mobility; and the process steps that give a device its shape and doping. A browser app runs many of these calculations without code, and every material number in it has a written source.</p>
<p class="release-note"><strong>Latest new features (0.41.0).</strong> What limits a hole gas at low temperature. A neutral Mg acceptor keeps its own hole, so the holes around it cannot screen it away; kpenvelope now solves how strongly one such atom scatters a hole, exactly rather than in the usual weak-scattering approximation, and gives the most any such centre can scatter (the quantum limit). It adds the quantum corrections that decide, near a conductance of about e<sup>2</sup>/h, whether a gas grows more or less resistive on cooling, the mobility edge of insulating gases, the scaling law of the resistance and the reasons a Hall density can differ from the true one. The tests reproduce the numbers of our manuscript on Mg-capped GaN hole gases. Since 0.40.0 this exact scattering is 8 to 40 times faster, finds by itself how many partial waves it needs, and can refine its own steps until the answer settles. Since 0.41.0 the interaction correction works at any temperature, between the two limits that were given before, with the change of the Hall coefficient too; the tests redo the main fit of the manuscript from its data. (0.38.0 solved tunneling and self-heating together.) New in 0.42.0: on fine grids the energy levels can be found by a method that computes only the few states the holes need, several times faster (about 45 s down to 8 to 12 s on a 1601-point grid), with the same energies to about 10<sup>-13</sup> eV.</p>
<p><code>pip install kpenvelope</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/kpenvelope" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/kpenvelope/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22015269" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/kpenvelope/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="sqzcomb">
<h3>sqzcomb</h3>
<p class="project-meta">Microcombs · squeezed light · quantum noise</p>
<p>Tiny ring resonators can make squeezed light: light whose noise drops below the usual quantum limit when it is measured the right way. sqzcomb predicts how much of that squeezing a detector will see after everything that eats it on the way, such as losses, imperfect detectors and the way the light is coupled out. It also handles pairs of coupled rings, which its tests drive past the single-ring limit, and the entanglement between pairs of comb lines. It also predicts how steadily a soliton comb ticks.</p>
<p class="release-note"><strong>Latest new features (0.22.0).</strong> The quantum noise of every line of a comb can now be computed without assuming that the noise is small, by following many random copies of the light inside the ring (the truncated Wigner method). For one mode holding a few photons it agrees with the exact quantum calculation, where the classical number is visibly off. <strong>Earlier (0.21.0).</strong> The glass of a ring resonator answers light with a slight delay (its Raman response), which pulls a soliton's spectrum toward the red and also jostles it at random, so the comb ticks less steadily (added in 0.20). New in 0.21: a check of whether a stated pump power, linewidth and detuning can hold a soliton at all; the red shift from a textbook formula, next to the full calculation; which vibrations of the glass make the noise; and the planning of a detuning scan, with the exact chance that it tells the models apart. The tests reproduce the new numbers of the revised manuscript.</p>
<p><code>pip install sqzcomb</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/sqzcomb" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/sqzcomb/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22015375" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/sqzcomb/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="absnoise">
<h3>absnoise</h3>
<p class="project-meta">Superconducting junctions · noise limits of thermal detectors</p>
<p>In some superconducting devices the current is carried by a few quantum levels whose occupation flickers at random, even in perfect equilibrium. absnoise computes that flicker and what it means for using such devices as very sensitive thermometers and photon-energy detectors: how precisely they can read temperature, and where the hard limits are. It ships junction recipes taken from published devices. It also works backward: from a noisy measured readout, it recovers the hidden level occupation and the flip rates.</p>
<p class="release-note"><strong>Latest new features (0.18.0).</strong> A readout trace now gets two more stability measures, the modified Allan variance and the Hadamard variance (which ignores a slow drift), and every one of the three gets an exact confidence interval for the noise you expect, with no table of noise types; the tests check them against the allantools package. (0.17.0 modeled readouts that average over each sample, gave each state its own noise width when decoding a trace, and picked the best set of temperatures to measure at.)</p>
<p><code>pip install absnoise</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/absnoise" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/absnoise/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22048608" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/absnoise/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="cavsqueeze">
<h3>cavsqueeze</h3>
<p class="project-meta">Spin ensembles in resonators · spin squeezing</p>
<p>It simulates how a huge number of spins inside a resonator can be driven into a collectively quieter, squeezed state, a route to better clocks and magnetometers. The cost of its solver depends on the shape of the spin ensemble rather than its size (one documented example has 10<sup>15</sup> spins), and it checks itself against exact results for small ensembles and against a second method. It was built for <sup>171</sup>Yb<sup>3+</sup>:CaWO<sub>4</sub> crystals but works for any spin ensemble in a resonator. It turns its results into the numbers an experiment is designed against, clock stability and magnetic-field sensitivity, and it exports its states to the QuTiP toolbox.</p>
<p class="release-note"><strong>Latest new features (1.22.0).</strong> Is the state really squeezed? The smallest measured variance comes out low by about one error bar even for a state that is not squeezed, so reading squeezing off the error bar claims it far too often (61 times in 200 runs of an unsqueezed state, where 10 would be expected). A new test simulates the experiment to give an honest p-value and an upper bound on the squeezing parameter: in 1000 unsqueezed states it claimed squeezing 54 times at the 5% level. <strong>Earlier (1.21.0).</strong> A new exact reference keeps the cavity itself for a few spins, which measures the error of leaving it out. It showed that the documented sign of the detuning was backwards (corrected in the documentation; no number changes) and added a small frequency shift from thermal photons. The calibration now takes error bars on the atom numbers, and the shot planner no longer asks for one shot too many.</p>
<p><code>pip install cavsqueeze</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/cavsqueeze" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/cavsqueeze/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22278034" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/cavsqueeze/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="sparq">
<h3>SPARQ</h3>
<p class="project-meta">Single-photon emitters · automated screening</p>
<p>Finding a good single-photon source (the light source behind many quantum technologies) means measuring hundreds of candidate spots, most of them useless. SPARQ automates that screening. It simulates the standard photon-correlation measurement, analyzes real data with error bars, and decides spot by spot how long to keep measuring, stopping as soon as the evidence is enough instead of waiting out a fixed time. It also includes the machine-learning agents from our <a href="https://doi.org/10.1021/acsphotonics.6c01984" rel="noopener">SPARQ paper</a> (<em>ACS Photonics</em>, 2026). It ships parameter ranges for four kinds of emitter (NV and SiV centers in diamond, and emitters in hBN and GaN), and you can add your own.</p>
<p class="release-note"><strong>Latest new features (0.17.0).</strong> Lifetimes stay right at high count rates: when the counting card can time only the first photon of each laser pulse, later photons are lost and the decay looks too fast (1.6 ns instead of 3.0 ns in the example); the fit now corrects for that. Model fits can also start from many random points, which finds a much better fit when a model's likelihood has several minima. <strong>Earlier (0.16.0).</strong> Saturation fits now give correct intervals when the counts scatter more than photon counting alone explains, for example with a drifting focus: with 1% drift, 38 of 40 intervals covered the true value in a test, against 19 before. A stationarity check now works with few counts, and profile intervals are about 4.5 times faster. Inputs that gave wrong answers without any warning are now refused.</p>
<p><code>pip install sparq-triage</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/sparq-triage" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/sparq-triage/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22278040" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/sparq-triage/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="vacspin">
<h3>vacspin</h3>
<p class="project-meta">Diamond color centers · spin-photon interfaces</p>
<p>Some atom-sized defects in diamond, such as the silicon-, germanium- and tin-vacancy centers, are tiny quantum memories that talk to light, which makes them building blocks for quantum networks. vacspin computes how such a center behaves in a real sample: how strain and magnetic fields shift its energy levels, how cleanly it can be read in a single shot, and how its light splits between its optical lines. The tin-vacancy set uses the values of a published experiment. For the silicon- and germanium-vacancy centers only the measured energy splittings are built in, and sample values such as strain are left for you to fit. The lead-vacancy center is documented but not shipped, because its parameters are not fully measured yet. vacspin grew out of our tin-vacancy readout study, published in <a href="https://doi.org/10.1364/OE.618386" rel="noopener"><em>Optics Express</em></a> and described on the <a href="{{ '/research/#snv-readout' | relative_url }}">Research</a> page.</p>
<p class="release-note"><strong>Latest new features (0.12.0).</strong> It now solves exactly where each photon goes when the color center and the cavity are strongly coupled, where the usual Purcell formulas stop holding and the package used to refuse; in the strong-coupling example the usual formulas overstate the number of photons per spin flip more than four times. (0.11.0 let the spin turn bright and dark any number of times during a readout and added spin relaxation.)</p>
<p><code>pip install vacspin</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/vacspin" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/vacspin/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22819698" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/vacspin/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="hamop">
<h3>hamop</h3>
<p class="project-meta">Materials modeling · one model, every property</p>
<p>Many properties of a material, such as its energy levels, how it absorbs light, how well it carries current and its topological properties, are usually computed by separate programs with separate conventions, and the answers can drift apart without anyone noticing. hamop computes all of them from one simple model of electrons hopping between atoms. It handles magnetic fields, spin, disorder and very large systems. Its tests compare it with textbook results, with symmetries or with a second calculation done another way. It was distilled from the modeling behind our MoS<sub>2</sub> defect study and works with any material model.</p>
<p class="release-note"><strong>Latest new features (0.19.0).</strong> The Hall coefficient of a material from its bands, in the same picture as the conductivity, checked against the free-electron result and against an independent geometric formula for bent Fermi lines. It shows, for example, how a band less than half full can act as if it carried holes. <strong>Earlier (0.18.1).</strong> How a disordered 2D metal loses its conductance as it grows: the scaling function from the theory of weak localization (to five loops, with and without strong spin-orbit coupling), and the same slope measured numerically on the Anderson model of a disordered square lattice. Since 0.18.1 the disorder samples are solved together, 4 to 200 times faster, with the same results. (0.17.0 added optics straight from first-principles matrices, excitons in 2D semiconductors and point defects in supercells, from our study of sulfur vacancies in MoS<sub>2</sub>.)</p>
<p><code>pip install hamop</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/hamop" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/hamop/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22311381" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/hamop/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="fabtwin">
<h3>fabtwin</h3>
<p class="project-meta">Optical coatings · designing for the factory's real errors</p>
<p>Optical filters are built from many thin layers, and no deposition machine hits its targets exactly. The errors are not simple random scatter: they drift, they depend on the recipe, and the rare bad runs, not the average one, decide how many filters work. fabtwin learns a machine's errors from its own production logs and then redesigns the filter so that even the bad runs come out well. Its optics is exact, and each derivative it uses is checked against an independent method. It grew out of our <a href="https://doi.org/10.1109/JSEN.2026.3732239" rel="noopener">FabGAN-ID paper</a> (<em>IEEE Sensors Journal</em>, 2026), reads any lab's logs in a documented format, and says clearly what a model learned from logs can and cannot promise.</p>
<p class="release-note"><strong>Latest new features (0.14.0).</strong> The design can now choose how many layers a coating needs, and of which material, by the needle method of commercial thin-film programs: from one layer it builds a 7-layer antireflection coating that reflects 0.11% of the light on average, where the usual search with the same seven layers ends at 0.89%. <strong>Earlier (0.13.0).</strong> It models errors in each layer's refractive index during a monitored run, and monitoring through a plate that absorbs, checked against the independent tmm package. Scoring designs is about 6 times faster. Five fixes, among them a negative layer thickness that gave more light out than in.</p>
<p><code>pip install fabtwin</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/fabtwin" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/fabtwin/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22697049" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/fabtwin/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="fracpll">
<h3>fracpll</h3>
<p class="project-meta">Frequency synthesizers · loop design from measured pieces</p>
<p>Almost every radio, radar and fast chip has a phase-locked loop: a circuit that multiplies a clean reference clock up to the frequency the system needs. fracpll answers the usual design questions from your own measured parts (tuning curves, noise points, pump current): is the loop stable and by how much, how much noise the fractional divider adds, how much timing jitter comes out, and whether it will lock. Every input carries a note of where it came from. It computes the divider's control sequence with exact integer arithmetic, can simulate the loop edge by edge as the phase detector and charge pump switch, and refuses, with an explanation, where its simpler model stops being trustworthy. Those edge-by-edge runs showed that a fractional divider raises the noise near the loop bandwidth (by 15 dB in the worked example) because each charge-pump pulse lasts a finite time, and a fast model now predicts this without fitted numbers. It grew out of the GaN-on-SOI synthesizer study on the Research page and works for any charge-pump loop in any technology.</p>
<p class="release-note"><strong>Latest new features (0.10.0).</strong> It now designs fourth-order loop filters, counts the thermal noise of the filter&#8217;s own resistors in the output phase noise, and finds the loop bandwidth that gives the least timing jitter. A rare failure (a loop whose bandwidth fell on a point of the internal frequency scan) is fixed. (0.9.0 added the closed-loop bandwidth and peaking of the per-cycle model, third-order filter design and correlated inputs in the error bar of the stability margin.)</p>
<p><code>pip install fracpll</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/fracpll" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/fracpll/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22829473" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/fracpll/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="lockkernel">
<h3>lockkernel</h3>
<p class="project-meta">Synchronization transitions · exact thresholds and exponents</p>
<p>Fireflies, heart cells, power grids and laser arrays all do the same thing: above a critical coupling, a crowd of slightly different oscillators suddenly starts beating together. How sharply that order grows near the onset is set by one object, the locking kernel. lockkernel computes the whole transition exactly for any spread of frequencies and any kernel, with no fitting and no simulation error near the critical point. It also works the other way: from a measured synchronization curve it fits the threshold and the growth exponent with error bars, says what the exponent reveals about the kernel, refuses to over-claim when the data cannot tell the candidates apart, and tells you how many measurement points a target error bar will cost. It is the maintained version of the code behind the locking-kernel universality study.</p>
<p class="release-note"><strong>Latest new features (1.8.0).</strong> It now simulates the oscillators themselves (the Kuramoto model, all-to-all or on a network), so the exact theory can be checked against the dynamics; the tests agree with the exact results to within the scatter of a finite crowd. (1.7.0 brought amplitudes to 40 to 60 digits and covered line shapes whose top is not rounded.)</p>
<p><code>pip install lockkernel</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/lockkernel" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/lockkernel/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22829483" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/lockkernel/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

<section class="project" id="labplan">
<h3>labplan</h3>
<p class="project-meta">Any experiment · plan, fit, and certify a calibration</p>
<p>Before every calibration, a lab has to decide which settings to measure and how many repeats the error bar it needs will cost. labplan answers that for any instrument or experiment you can describe with a Python function. It plans the measurement, fits the data once you have it, and tells you when a planned measurement cannot determine what you asked for. It can also wrap the result in error bounds that hold even if the model is wrong. Then it writes the record an audit or a lab notebook needs: values with error bars, a fingerprint of the raw data, software versions, time and operator. It needs only NumPy, and every model must carry a literature reference.</p>
<p class="release-note"><strong>Latest new features (0.11.0).</strong> Fits now take reading errors that move together (a drifting baseline), bounds on the parameters, parameters held fixed, and robust losses for readings with glitches; any parameter gets an honest profile-likelihood interval when the model bends; and planning can aim at one number you care about or at the average prediction, not only at all parameters jointly, each with a proven efficiency bound. Without the new options every result is the same as before. (0.10.0 made fits of several samples at once about four times cheaper.)</p>
<p><code>pip install labplan</code></p>
<ul class="pub-actions">
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/labplan" rel="noopener">Code · GitHub</a></li>
<li><a class="chip chip-data" href="https://pypi.org/project/labplan/" rel="noopener">Install · PyPI</a></li>
<li><a class="chip chip-data" href="https://doi.org/10.5281/zenodo.22826765" rel="noopener">Archive · Zenodo DOI</a></li>
<li><a class="chip chip-code" href="https://github.com/TaN-MM-Org/labplan/blob/main/CHANGELOG.md" rel="noopener">Changelog</a></li>
</ul>
</section>

## Citing the tools

Each repository carries a <code>CITATION.cff</code> file with citation details that GitHub shows directly, and each release has its own Zenodo DOI. If one of these tools contributes to a publication, please cite the versioned DOI you used.

## Contributing

Issues and pull requests are welcome on each repository. A change that touches the physics should come with a test, and a constant with its source.

## Support this work

This software is developed at the Department of Electrical and Electronic Engineering, BRAC University, and released openly under the Apache-2.0 license. The <a href="{{ '/support/' | relative_url }}">Support</a> page lists every way to help, from citing the tools to a small monthly donation.

<p class="support-cta">
<a class="btn-support" href="{{ '/support/' | relative_url }}">Support this work</a>
</p>
