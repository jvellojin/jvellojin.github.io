---
layout: page
permalink: /research/
title: Research
description: Numerical analysis of partial differential equations, with a focus on eigenvalue problems and their applications in fluid and solid mechanics.
nav: true
nav_order: 1
related_publications: true
---

My research is distinguished by a strong computational focus, emphasizing efficiency and robustness as fundamental pillars. I design, analyze and implement finite element, virtual element and discontinuous Galerkin methods, proving a priori and a posteriori error estimates and validating them with numerical experiments in two and three dimensions. Below are my main research lines; the publications associated with each line are listed at the end of the page.

---

## Eigenvalue problems in fluid mechanics

I study the spectral approximation of the Stokes, Oseen and Stokes–Brinkman eigenvalue problems, the latter modelling flows in porous media. A recurring theme is the use of **mixed formulations**, in which the stress, pseudostress or vorticity are introduced as additional unknowns of physical interest while the pressure is recovered by a post-process. The Oseen problem is non-symmetric and leads to complex eigenvalues, which calls for the spectral theory of non-compact and non-selfadjoint operators. I analyze conforming mixed methods and discontinuous Galerkin schemes, the influence of stabilization parameters on the appearance of spurious eigenvalues, and reliable and efficient a posteriori estimators that drive adaptive refinement {% cite lepe2022stokesvpp LEPE2023114798 lepe_calcolo_stokes LEPE2024116959 lepe2024mixedfiniteelementmethod lepe2025stokesbrinkmanporous lepe2026dgstokesbrinkman lepe2026pseudostressstokesbrinkman lepe2026ipdgoseen lepe2027vorticitystokesbrinkman %}.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/fluid_eigen_stokes_brinkman.jpg" title="Stokes-Brinkman eigenfunctions" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Stokes–Brinkman eigenvalue problem in a heterogeneous porous medium: stress and velocity eigenfunctions as the inverse permeability varies over several orders of magnitude. From Lepe, Rivera &amp; Vellojin, <em>J. Comput. Appl. Math.</em> (2027).
</div>

---

## Spectral problems in solid mechanics and vibrations

I work on eigenvalue problems for linear elasticity and related vibration problems, with special attention to the **nearly incompressible** regime, where standard discretizations suffer from locking. This includes elasticity with variable coefficients and heterogeneous media, the Navier–Lamé system, Herrmann pressure formulations of the elastoacoustic problem, pseudostress-based formulations that avoid imposing symmetry, and the acoustic vibration problem. The goal is to obtain convergence and error estimates that are robust with respect to the Lamé coefficients {% cite lepe2022_afem LEPE2024115700 lepe2024finite khan2023finiteelementanalysisnearly khan2024interiorpenaltydiscontinuousgalerkin khan2026herrmannelastoacoustic khan2026pseudostresselasticity %}.

<div class="row justify-content-sm-center">
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/elasticity_eigen_3d.jpg" title="Elasticity eigenmodes in 3D" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Three-dimensional elasticity eigenmodes (displacement and Herrmann pressure) for a compressible and a nearly incompressible material. From Khan, Lepe, Mora &amp; Vellojin, <em>Numer. Math.</em> (2026).
</div>

---

## Virtual element methods and Nitsche's technique

The **virtual element method** extends finite elements to general polygonal and polyhedral meshes, which is useful for complex geometries and adaptive refinement. I develop conforming and non-conforming virtual element methods for eigenvalue problems, such as the Schrödinger equation and the fourth-order Steklov problem on non-convex domains with minimum regularity. I also use **Nitsche's technique** to impose non-standard boundary conditions weakly—slip and mixed conditions, or conditions on the pressure—in Brinkman and Biot–Brinkman models, both with virtual and finite elements {% cite adak2025nonconforming adak2027steklovvem mora2024nitschestabilizedvirtualelement mora2026biotbrinkman anaya2026nitschebrinkman %}.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/vem_steklov_perforated.jpg" title="Steklov eigenfunctions with virtual elements" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Biharmonic Steklov eigenfunctions on a perforated disk computed with the virtual element method. From Adak, Boffi, Gardini, Manzini &amp; Vellojin, <em>Comput. Methods Appl. Mech. Engrg.</em> (2027).
</div>

---

## Flow–transport coupling and water desalination

Motivated by **reverse osmosis** desalination, I study models that couple the Navier–Stokes equations with the transport of salt concentration, including membrane conditions that capture permeability, rejection and concentration polarization. I analyze well-posedness of these nonlinear coupled problems, design conforming, H(div)-conforming and three-field finite element methods, and simulate cross-flow channels with feed spacers. Related work addresses quasi-Newtonian flows coupled with nonlinear heat and concentration equations {% cite carro2024membranechannel aldana2026reverseosmosisthreefield khan2024divergenceconformingfiniteelement campana2026quasinewtonian %}.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/reverse_osmosis_streamlines.jpg" title="Reverse osmosis channel" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Velocity streamlines around a feed spacer in a reverse osmosis membrane channel. From Aldana, Oyarzúa &amp; Vellojin, <em>IMA J. Numer. Anal.</em> (2026).
</div>

---

## Thin and viscoelastic structures

Slender structures such as beams, plates and shells are prone to **numerical locking** as their thickness tends to zero. During my PhD I studied linear viscoelastic Timoshenko beams and Reissner–Mindlin shells whose constitutive law is written in hereditary integral form, leading to Volterra equations. I developed locking-free mixed finite element formulations with error estimates independent of the thickness {% cite HERNANDEZ2020180 HERNANDEZ2021305 refId0 %}.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/viscoelastic_plate.jpg" title="Viscoelastic plate deflection" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Deflection of a viscoelastic Reissner–Mindlin plate at different times. From Hernández, Lepe &amp; Vellojin, <em>ESAIM: M2AN</em> (2024).
</div>

---

## Collaborators

My research is carried out in collaboration with colleagues from Chile and abroad:

**Chile**

| Collaborator | Institution |
| --- | --- |
| Eider Aldana | Universidad del Bío-Bío |
| Verónica Anaya | Universidad del Bío-Bío & CI²MA, Universidad de Concepción |
| Gilberto Campaña | Universidad Técnica Federico Santa María |
| Yuliza Capuñay | Universidad del Bío-Bío |
| Federico Fuentes | Pontificia Universidad Católica de Chile |
| Erwin Hernández | Universidad Técnica Federico Santa María |
| Felipe Lepe | Universidad del Bío-Bío |
| David Mora | Universidad del Bío-Bío & CI²MA, Universidad de Concepción |
| César Naranjo | Universidad Técnica Federico Santa María |
| Ricardo Oyarzúa | Universidad del Bío-Bío & CI²MA, Universidad de Concepción |
| Gonzalo Rivera | Universidad de Los Lagos |
| Pablo Venegas | Universidad del Bío-Bío |
| Nitesh Verma | Universidad del Bío-Bío |

**International**

| Collaborator | Institution | Country |
| --- | --- | --- |
| Dibyendu Adak | Indian Institute of Technology Kharagpur | India |
| Arbaz Khan | Indian Institute of Technology Roorkee | India |
| Daniele Boffi | KAUST & Università di Pavia | Saudi Arabia / Italy |
| Francesca Gardini | Università di Pavia | Italy |
| Gianmarco Manzini | IMATI-CNR, Pavia | Italy |
| Rubén Caraballo | Università di Milano-Bicocca | Italy |
| Franco Dassi | Università di Milano-Bicocca | Italy |
| Ricardo Ruiz-Baier | Monash University | Australia |
| Nicolás Carro | Technical University of Denmark | Denmark |
| Edgar Mauricio Munar | Universidad Militar Nueva Granada | Colombia |
| Iván Velásquez | Universidad Militar Nueva Granada | Colombia |
