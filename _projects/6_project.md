---
layout: page
title: UMNG INV-CIAS-4323 (2026-2027)
description: Modeling and spectral approximation of convection-diffusion problems on complex polygonal meshes
img: assets/img/projects/umng_spectral_card.jpg
importance: 1
category: work
related_publications: false
---

**Modelado y aproximación espectral de problemas convección-difusión en mallas poligonales complejas** is a research project funded by the [Universidad Militar Nueva Granada](https://www.umng.edu.co) (UMNG), Colombia, under code INV-CIAS-4323. The project is led by **Mauricio Munar** (UMNG), principal investigator, together with **Iván Velásquez** (UMNG), co-investigator. I take part as **research assistant and scientific programmer**.

The goal of the project is to study, analyze and validate a mixed virtual element method for the eigenvalue problem associated with non-symmetric convection-diffusion equations in two dimensions. Convection makes the problem non-symmetric, so its eigenvalues can be complex, and a poor discretization may produce spurious solutions that do not correspond to the physical problem. The project addresses these difficulties through:

- The analysis of the convergence and stability of the method, ensuring that it is free of spurious solutions.
- Its implementation on complex polygonal meshes, assessing its accuracy and order of convergence.
- The design of residual-based a posteriori error estimators that drive adaptive mesh refinement.

<div style="display: flex; gap: 0.75rem; align-items: flex-start;">
    <div style="flex: 1 1 0; min-width: 0;">
        {% include figure.liquid loading="eager" path="assets/img/projects/umng_spectral_velocity.jpg" title="Velocity magnitude and streamlines" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div style="flex: 1 1 0; min-width: 0;">
        {% include figure.liquid loading="eager" path="assets/img/projects/umng_spectral_pressure.jpg" title="Pressure" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div style="flex: 1 1 0; min-width: 0;">
        {% include figure.liquid loading="eager" path="assets/img/projects/umng_spectral_eigenfunction.jpg" title="Computed eigenfunction" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Sample simulations: velocity magnitude and streamlines of a flow through a medium with obstacles (left), pressure field (middle), and magnitude and streamlines of a computed velocity eigenfunction (right).
</div>
