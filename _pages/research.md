---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

We study how to reconstruct images when the imaging model is incomplete and how to perform optical functions in software. In low-dose cryo-electron microscopy (cryo-EM), we test whether these methods preserve the structural information scientists need.

<h2 class="pi-direction" id="imaging"><span>01</span> Imaging under model uncertainty</h2>

In lens-free microscopy, even a small error in the sample-to-sensor distance changes the predicted diffraction pattern. A reconstruction algorithm can mistake that mismatch for structure in the sample. A network trained on a single setup may also fail when the setup changes.

We are developing **implicit physics surrogates** that learn the parts of the imaging process we cannot model precisely. We combine known propagation physics with differentiable simulation and learn from the measurements themselves. Our aim is to estimate the unknown degradation and recover the image together, even with few or noisy observations.

**Related publications**

- [Single-shot phase retrieval from a fractional Fourier perspective](https://doi.org/10.1109/TSP.2024.3423784) · IEEE TSP, 2024
- [Self-supervised blind phase retrieval](https://doi.org/10.1364/OE.559847) · Optics Express, 2025
- [Reference-guided construction of complex-valued training data](https://doi.org/10.1364/OE.619477) · Optics Express, 2026

<h2 class="pi-direction" id="microscopy"><span>02</span> Optical functions in software</h2>

A camera records intensity, but focusing a wave numerically also requires its phase. In lens-free microscopy, we study how to recover both amplitude and phase from diffraction patterns and propagate the reconstructed wave back to the sample plane.

We are exploring **virtual optical elements** that act on reconstructed waves. Can a digital phase plate enhance contrast in an electron micrograph? Can computational correction compensate for wavelength-dependent defocus in broadband microscopy? We study how the recorded measurements limit what each operation can recover.

**Related publications**

- [Snapshot coherent diffraction imaging](https://doi.org/10.1364/OL.537909) · Optics Letters, 2024
- [A physically parameterized network for lens-free microscopy](https://doi.org/10.1109/JSTSP.2025.3620707) · IEEE JSTSP, 2025

<h2 class="pi-direction" id="cryo"><span>03</span> AI for low-dose cryo-EM</h2>

Limiting electron exposure protects sensitive specimens but leaves individual images noisy. We study how much phase information we can recover from a single exposure and whether combining frames helps us reconstruct the electron wave leaving the specimen.

We use **two-dimensional particle classification** to test whether reconstruction preserves differences between particle views. This gives us a way to assess whether an apparent improvement in contrast also helps scientists group images of particles in similar orientations.

**Conference contributions**

- [Physics-informed single-shot phase retrieval in cryo-EM]({{ '/publications/' | relative_url }}#ai4x25) · AI4X, 2025
- [Can computational phase retrieval help 2D classification in cryo-EM?](https://doi.org/10.14293/APMC13-2025-0390) · APMC, 2025

[All publications]({{ '/publications/' | relative_url }}) · [Collaborators]({{ '/connections/' | relative_url }})
