---
title: "Research"
hideMeta: true
ShowBreadCrumbs: false
---

<style>
.research h2 { margin-top: 2.2rem; }
.research h3 { margin-top: 1.4rem; margin-bottom: 0.4rem; }
.research .lead { font-size: 1.05rem; }
.research .contrib { margin: 1rem 0 1.3rem; padding: 0.9rem 1.1rem; border-left: 3px solid var(--border); background: var(--code-bg); border-radius: 0 6px 6px 0; }
.research .contrib p { margin: 0.3rem 0 0; }
.research .contrib b { font-size: 1rem; }
.research .refs { color: var(--secondary); font-size: 0.9rem; }
</style>

<div class="research">

<p class="lead">
Living matter operates far from equilibrium and is organized across many length and time scales, so its mechanics are richer than those of passive materials and harder to model, predict, and control. My research uses tools from <b>active matter physics, continuum mechanics, and dynamical systems theory</b> to find the order hidden in these complex dynamics and to explain the mechanisms that produce it. I work closely with experimental groups, using theory to interpret data and to design new experiments.
</p>

My PhD research, with <a href="https://www.mattiaserra.com" target="_blank" rel="noopener">Prof. Mattia Serra</a> at UC San Diego, has followed two connected themes:

1. **Mechanics of living matter.** What physical interactions, feedbacks, and constraints are sufficient to explain how cells and tissues organize and move?
2. **Transport in complex flows.** How can we identify, directly from data, the structures that organize material transport and deformation in biological and fluid flows?

## Mechanics of living matter

<h3>Odd mechanics of cell monolayers</h3>

Cell monolayers are active, orientationally ordered materials, but most continuum theories of them borrow assumptions from equilibrium liquid-crystal physics. Starting from symmetry principles, I developed a continuum theory of monolayers that accounts for their nematic order and their nonequilibrium nature. The theory admits an **achiral odd modulus**, a nonreciprocal coupling between monolayer expansion and shear that arises without any chirality. The model reproduces the flows and stresses observed near topological defects in several monolayer systems, each of which had previously been explained by a separate model with its own assumptions. Using measured stress, velocity, and orientation fields in MDCK epithelial monolayers, we showed that this odd modulus is present and estimated its size.
<span class="refs">[<a href="/publications/">Santhosh &amp; Serra, bioRxiv 2026</a>]</span>

<h3>How a closed tissue starts to rotate</h3>

In collaboration with Sally Horne-Badovinac's group (University of Chicago), I developed the first theoretical model for the onset of rotation in the *Drosophila* egg chamber, an epithelium with no free edge. The model shows that feedback between cell polarity and motion, together with strong cell–cell adhesion, can synchronize migration across the tissue and break chiral symmetry to start rotation, while tissue geometry and non-migrating cells set the rotation axis. I also developed a framework to quantify follicle-cell polarity from imaging data. This mechanism is an alternative to the flocking models usually used to explain rotation in epithelial spheroids, with possible relevance to other rotating tissues such as mammary organoids.
<span class="refs">[<a href="/publications/">Schwabach*, Santhosh*, et al., PNAS 2026</a>]</span>

<h3>Other mechanisms in living and active matter</h3>

- **Gastrulation.** With Kees Weijer's group (University of Dundee), I modeled tissue and cell dynamics during chick gastrulation, part of a mechanochemical model that also recapitulates the distinct gastrulation modes of other vertebrates. <span class="refs">[<a href="/publications/">Serra et al., Science Advances 2023</a>]</span>
- **Activity-induced order.** I showed that activity alone can create nematic order in a liquid crystal that would otherwise be isotropic. <span class="refs">[<a href="/publications/">Santhosh et al., J. Stat. Phys. 2020</a>]</span>
- **Optimal locomotion.** Using optimal control theory, I showed that peristalsis is the optimal gait for limbless crawling. <span class="refs">[<a href="/publications/">Santhosh &amp; Serra, PRE 2022</a>]</span>

## Transport in complex flows

Many complex flows, from developing tissues to turbulent boundary layers, contain coherent structures that organize where material goes and how it deforms. **Lagrangian coherent structures (LCSs)** identify these structures from finite-time data: attractors where material converges, and repellers where neighboring trajectories separate.

<h3>Coherent structures on curved, moving surfaces</h3>

Existing LCS methods were designed for flat or fixed domains, but many tissues and synthetic active materials flow on surfaces that bend and change shape. I developed the first theoretical framework and numerical methods for computing LCSs on curved, dynamically evolving surfaces, working directly on triangulated meshes without a parameterization. In active nematic vesicles, pancreatic spheroids, and beating zebrafish hearts, this approach revealed flow structures and deformation patterns that conventional analyses miss.
<span class="refs">[<a href="/publications/">Santhosh et al., PNAS Nexus 2026</a>]</span>

<h3>Linking tissue flows to cell fate</h3>

In zebrafish axis elongation, in collaboration with the Royer Lab (Chan Zuckerberg Biohub), I used LCS analysis to uncover a repelling structure in the tissue flow whose disappearance coincides with the narrowing of progenitor cell fates. This links morphogenetic flows to cell fate decisions.
<span class="refs">[<a href="/publications/">Lange et al., Cell 2024</a>]</span>

<h3>The backbone of 3D flow separation</h3>

Flow separation, where fluid is ejected from a no-slip wall, governs drag, stall, and the onset of turbulence. I developed an LCS theory of material spike formation in three-dimensional unsteady flows that identifies the Lagrangian backbone of separation and instantaneous measures of its onset, with potential applications to flow control on wings.
<span class="refs">[<a href="/publications/">Santhosh et al., J. Fluid Mech. 2023</a>]</span>

<h3>Open-source tools</h3>

To make these methods accessible to researchers in biology and active matter, I released open-source code and documentation for computing FTLE fields and LCSs in 2D, 3D, and on curved dynamic surfaces: <a href="https://sreejithsanthosh.github.io/FTLEhub/" target="_blank" rel="noopener">FTLEHub</a> and <a href="https://github.com/SreejithSanthosh/curvedSurface-LCS" target="_blank" rel="noopener">curvedSurface-LCS</a>.

## Key contributions

<div class="contrib">
<b>1. An odd-mechanics framework for cell monolayers.</b>
<p>I conceived this project by bringing ideas from odd mechanics, first developed for metamaterials, to cell monolayers. It revealed a regime in which nonreciprocal mechanical responses arise without chirality, unified observations of defect mechanics previously explained by separate models, and is now being pursued with experimental cell biology groups.</p>
</div>

<div class="contrib">
<b>2. A minimal model for the onset of tissue rotation.</b>
<p>I led the modeling of <i>Drosophila</i> egg chamber rotation in close collaboration with experimentalists, identifying mechanosensitive cell polarity and strong cell–cell adhesion as sufficient ingredients for synchronized rotation, and revealing the role of non-migratory cells in setting the rotation axis.</p>
</div>

<div class="contrib">
<b>3. Coherent structures on curved, dynamic surfaces, with open software.</b>
<p>I developed the mathematical framework, implemented the code, and released it openly with documentation, examples, and a tutorial website, lowering the barrier for researchers who want to analyze transport and deformation in biological and active flows.</p>
</div>

## Looking ahead

Building on this work, I want to establish how the mechanics of living matter can be **inferred from data, traced to its microscopic origins, and steered with minimal information**:

- **Inferring tissue mechanics from data.** Learn the constitutive laws of tissues, the relations between stress, deformation, and internal organization, directly from full-field imaging and force measurements, using physics-constrained, PDE-based inference instead of hand-picked models.
- **From molecular to tissue chirality.** Understand how the handedness of actin filaments and motors is transmitted and amplified to produce chiral cells and tissues, and coarse-grain these mechanisms into tissue-scale theories.
- **Controlling active matter.** Determine the minimal model and the minimal measurement information a controller needs to steer chaotic active flows, for example to transport material in light-activated active nematics, and test whether that information rate is set by how fast the flow stretches material.

For the full list of papers, see the <a href="/publications/">Publications</a> page.

</div>
