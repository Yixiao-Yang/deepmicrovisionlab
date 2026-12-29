---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

Our work starts with the measurement. We model how an instrument forms an image, identify what the detector leaves out, and test which features a reconstruction can recover reliably.

<h2 class="pi-direction" id="imaging"><span>01</span> Physics-informed computational imaging</h2>

An optical detector measures intensity. Recovering the phase of a wave from a single image requires additional information. We study how to combine diffraction models with learned priors while keeping the reconstruction consistent with the measured intensity.

We use fractional Fourier transforms to analyze propagation and investigate how reconstruction algorithms respond to uncertain imaging parameters. For complex-valued objects, we also study how the choice of training data affects the recovery of amplitude and phase.

**Selected work**

- [Single-shot phase retrieval from a fractional Fourier perspective](https://doi.org/10.1109/TSP.2024.3423784) · IEEE TSP, 2024
- [Self-supervised blind phase retrieval](https://doi.org/10.1364/OE.559847) · Optics Express, 2025
- [Reference-guided construction of complex-valued training data](https://doi.org/10.1364/OE.619477) · Optics Express, 2026

<h2 class="pi-direction" id="microscopy"><span>02</span> Computational microscopy and imaging instruments</h2>

In a lens-free microscope, the distance between the sample and sensor changes the diffraction pattern. We study how to represent these physical parameters in reconstruction algorithms and how to choose a propagation model for a given field of view and sampling grid.

Our interests include coherent diffraction imaging, ptychography, hyperspectral microscopy and portable instruments. A common question is how the optical design affects the spatial and spectral detail that can be recovered.

**Selected work**

- [Snapshot coherent diffraction imaging](https://doi.org/10.1364/OL.537909) · Optics Letters, 2024
- [A physically parameterized network for lens-free microscopy](https://doi.org/10.1109/JSTSP.2025.3620707) · IEEE JSTSP, 2025
- [A review of near-field diffraction models](https://journal.bit.edu.cn/jbit/article/doi/10.15918/j.jbit1004-0579.2026.042) · Journal of Beijing Institute of Technology, 2026

<h2 class="pi-direction" id="cryo"><span>03</span> AI for cryo-electron microscopy</h2>

Biological specimens are sensitive to electron exposure. At low doses, individual frames are noisy and particle views can be hard to distinguish. We investigate which image information can be recovered from a single exposure and how that information affects downstream analysis.

We study the contrast transfer function, phase recovery, noise and motion. We evaluate reconstructed images on tasks such as two-dimensional particle classification.

**Conference contributions**

- [Physics-informed single-shot phase retrieval in cryo-EM]({{ '/publications/' | relative_url }}#ai4x25) · AI4X, 2025
- [Can computational phase retrieval help 2D classification in cryo-EM?](https://doi.org/10.14293/APMC13-2025-0390) · APMC, 2025

[All publications]({{ '/publications/' | relative_url }}) · [Collaborators]({{ '/connections/' | relative_url }})
