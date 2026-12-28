---
layout: page
title: UMNG INV-CIAS-4115 (2025-2026)
description: New developments in the application of the virtual element method to flows in porous media
img: assets/img/projects/porous_medium_card.png
importance: 1
category: work
related_publications: false
---

**Nuevos desarrollos en la aplicación del método de elementos virtuales a flujos en medios porosos** is a research project funded by the [Universidad Militar Nueva Granada](https://www.umng.edu.co) (UMNG), Colombia, under code INV-CIAS-4115. The project is led by **Mauricio Munar** (UMNG), principal investigator, in collaboration with **Iván Velásquez** (UMNG). I take part as **research assistant and scientific programmer**.

The goal of the project is to develop virtual element methods for flow problems in porous media. Virtual elements work on general polygonal meshes, which makes them well suited to the complex geometries and internal interfaces found in these applications. The project covers the design of the numerical schemes, the analysis of their consistency and stability, their computational implementation, a posteriori error estimation, and the simulation of application problems on different families of meshes.

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/porous_medium_mesh.png" title="Porous medium and polygonal mesh" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    A heterogeneous porous medium discretized with a polygonal (Voronoi) mesh. The element edges follow the irregular boundaries of the low-permeability blocks.
</div>

The figure below illustrates the phenomenon of interest. When the blocks offer a moderate resistance, the fluid goes through them. When the resistance is very high, the flow is redirected and accelerates in the channels between the blocks.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/porous_medium_flow.png" title="Flow through a heterogeneous porous medium" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Flow from left to right through the medium above, for two values of the resistance of the blocks relative to the matrix. Lighter colors indicate faster flow. Illustrative simulation of the Stokes–Brinkman equations prepared for this page; it is not a result of the manuscript mentioned below.
</div>

## Associated work

The project has led to the manuscript _Virtual Discretizations for the Navier-Stokes-Brinkman model with nonsolenoidal velocity_, by Mauricio Munar, Iván Velásquez and Jesus Vellojin. We analyze a mixed virtual element method for the two-dimensional stationary Navier–Stokes–Brinkman model with nonsolenoidal velocity, variable viscosity and heterogeneous Brinkman resistance. The main unknowns are a pseudostress tensor and the velocity, while the pressure is recovered by a postprocessing formula. We establish the well-posedness of the continuous and discrete problems, derive a priori error estimates, and confirm the theoretical convergence rates with numerical experiments.
