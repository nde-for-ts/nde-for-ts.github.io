---
layout: page
title: A Practical Guide to Neural Differential Equations
seo_title: A Practical Guide to Neural Differential Equations
description: A self-study guide with eight demos on neural ODEs, CDEs, SDEs, irregular observations, continuous-time generative modeling, and state-space models.
permalink: /guide/
nav: true
nav_order: 0
nav_title: Practical Guide
_styles: |
  .ksc-demo-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
    margin: 1rem 0 2rem;
  }
  @media (min-width: 992px) {
    .ksc-demo-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  .ksc-demo { min-width: 0; }
  .ksc-demo-model { margin: 0 0 .25rem; font-size: .875rem; font-weight: 600; color: var(--global-text-color-light); }
  .ksc-demo-model span { margin-right: .5em; font-variant-numeric: tabular-nums; }
  .ksc-demo h3 { font-size: 1.25rem; line-height: 1.25; margin-bottom: .65rem; }
  .ksc-result { line-height: 1.5; margin: 0; }
  .ksc-reference { margin: .4rem 0 0; font-size: .9rem; }
  @media (min-width: 992px) { .ksc-demo h3 { min-height: 2.5em; } }
  .ksc-demo h3 { scroll-margin-top: 5rem; }
  .ksc-subhead { font-size: 1.4rem; font-weight: 600; margin: 2.5rem 0 .75rem; scroll-margin-top: 5rem; }
  .ksc-media {
    aspect-ratio: 27 / 16;
    background: #101820;
    border: 1px solid var(--global-divider-color);
    border-radius: .25rem;
    margin-bottom: .625rem;
  }
  .ksc-media video {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: contain;
    border-radius: inherit;
  }
  .ksc-demo a { text-decoration: underline; text-underline-offset: .15em; }
  .ksc-demo :focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 3px; }
  .ksc-methods { width: 100%; margin-bottom: 1rem; }
  .ksc-methods th, .ksc-methods td {
    padding: .5rem .375rem;
    border-bottom: 1px solid var(--global-divider-color);
    text-align: left;
    vertical-align: top;
  }
  @media (max-width: 575.98px) {
    .ksc-methods { table-layout: fixed; font-size: .875rem; overflow-wrap: anywhere; }
  }
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LearningResource",
  "@id": {{ page.url | absolute_url | append: "#tutorial" | jsonify }},
  "url": {{ page.url | absolute_url | jsonify }},
  "name": {{ page.title | jsonify }},
  "description": {{ page.description | jsonify }},
  "inLanguage": "en",
  "learningResourceType": "Tutorial",
  "author": { "@type": "Person", "name": "YongKyung Oh", "url": "https://yongkyung-oh.github.io/" },
  "teaches": ["Neural ODEs", "Neural CDEs", "Neural SDEs", "Continuous-time generative modeling", "State-space models"]
}
</script>

YongKyung Oh · Pusan National University

These materials were prepared for a KSC 2026 tutorial. The session was canceled, and the guide and demos are available for self-study.

## Overview {#abstract}

Neural differential equations use neural networks to model dynamics in continuous time. This guide covers neural ODEs, CDEs, and SDEs for irregular observations, dynamical systems, and generative modeling. Eight visual demos illustrate how observation times, solvers, and model choices affect the result.

## Learning a Vector Field

A Neural ODE learns how the state changes and uses a numerical solver to compute its trajectory. Solver choice, stiffness, and adjoint methods affect the cost of learning these dynamics. The two examples below show why the actual observation times matter and how a solver spends a fixed budget of field evaluations.

<div class="ksc-demo-grid">
  {% include ksc-demo.liquid id="irregular-observations" number="01" model="Latent ODE" title="What changes when observations arrive unevenly?" asset="irregular-clock" caption="Using the actual time gaps reduces error against this simulated signal from 0.370 to 0.023 RMSE with the same observations and update rule." %}
  {% include ksc-demo.liquid id="solver-budget" number="02" model="ODE solver" title="Which solver spends 40 field evaluations better?" asset="solver-budget" caption="Both panels integrate the same learned oscillator field with 40 evaluations. Euler with step 0.15 drifts up to 0.62 from a tight reference solution, while RK4 with step 0.6 stays within 0.01." %}
</div>

## Learning from Time Series

A Neural CDE interpolates the observed values into an input path that drives the hidden state. Including time as a channel preserves the actual spacing between observations. A Neural SDE adds a diffusion term, so repeated forecasts from the same last observation can follow different trajectories.

<div class="ksc-demo-grid">
  {% include ksc-demo.liquid id="controlled-path" number="03" model="Neural CDE" title="Does the direction around a loop matter?" asset="path-memory" caption="The two loops have the same endpoints, but the accumulated signed area is +2.54 counterclockwise and −2.54 clockwise." reference="https://arxiv.org/abs/2005.08926" reference_label="Neural CDEs for irregular time series" %}
  {% include ksc-demo.liquid id="probabilistic-forecast" number="04" model="Neural SDE" title="How wide is the forecast?" asset="forecast-fan" caption="Eight of 480 Euler–Maruyama paths are shown at left. Their full ensemble gives a median and pointwise 10th–90th percentile band that widens from 0 at t = 3 to 1.51 at t = 8." %}
</div>

## Transporting Distributions

A continuous normalizing flow (CNF) uses an invertible ODE to transform samples and track their probability density. A score-based model learns the gradient of the log density by denoising regression and generates samples by solving a reverse-time SDE or the probability-flow ODE. Flow matching trains the ODE's velocity field by regressing against velocities along paths between source and target samples.

<div class="ksc-demo-grid">
  {% include ksc-demo.liquid id="continuous-normalizing-flow" number="05" model="Continuous normalizing flow" title="Where does probability density rise?" asset="density-transport" caption="Density rises where the invertible flow compresses space, following d log p/dt = −div f (density per unit area)." reference="https://arxiv.org/abs/1810.01367" reference_label="Continuous density estimation with FFJORD" %}
  {% include ksc-demo.liquid id="score-based-sde" number="06" model="Score-based SDE" title="How do shapes emerge from noisy pixels?" asset="score-glyphs" caption="The score of a Gaussian mixture fitted to four synthetic shapes guides the reverse drift, while Brownian increments add fresh noise." reference="https://arxiv.org/abs/2011.13456" reference_label="Score-based generative modeling" %}
  {% include ksc-demo.liquid id="flow-matching" number="07" model="Conditional flow matching" title="How can noise form two strands?" asset="helix-flow-matching" caption="Integrating the learned velocity turns the fixed noise cloud into two strands. Each sample’s strand label is supplied in training and sampling." reference="https://arxiv.org/abs/2210.02747" reference_label="Flow Matching for Generative Modeling" %}
</div>

<h3 id="comparison" class="ksc-subhead">Training and Sampling</h3>

<table class="ksc-methods">
  <thead>
    <tr><th scope="col">Method</th><th scope="col">What is trained</th><th scope="col">What is solved at sampling time</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">CNF</th><td>Maximum likelihood, using the divergence of the field f<sub>θ</sub></td><td>The ODE dz/dt = f<sub>θ</sub>(t, z)</td></tr>
    <tr><th scope="row">Score-based SDE</th><td>Denoising regression for the score s<sub>θ</sub></td><td>The reverse-time SDE or the probability-flow ODE</td></tr>
    <tr><th scope="row">Flow matching</th><td>Regression on path velocities for the field v<sub>θ</sub></td><td>The ODE dz/dt = v<sub>θ</sub>(t, z)</td></tr>
  </tbody>
</table>

A field trained by flow matching can also be used as a CNF.

<h3 id="state-space-models" class="ksc-subhead">State-Space Models</h3>

The training objective and the network backbone are separate choices. A state-space model is a sequence backbone. Holding each input fixed between updates, a zero-order hold, turns the linear state equation dh/dt = Ah + Bu into an exact recurrence. S4 uses structured fixed dynamics. Mamba makes parameters such as the step Δ depend on the input, so the input decides what the state keeps.

<div class="ksc-demo-grid">
  {% include ksc-demo.liquid id="selective-state" number="08" model="State-space model" title="Can a state keep one input it has seen?" asset="selective-state" caption="Both panels apply the same zero-order-hold update h ← e^(−Δ)h + (1 − e^(−Δ))u. With Δ fixed at 0.5, later inputs overwrite the marked value and h ends at 0.09. Choosing Δ from each input (3.0 for the marked input, 0.01 otherwise) keeps h at 0.77." %}
</div>

## Choosing a Model

Start with the structure of the problem. An ODE can describe deterministic dynamics or transform a representation. A CDE lets the observation path drive the state. An SDE can model a distribution of possible trajectories. For generation, choose the training objective and sampler together, and choose the network backbone separately. Check the cost and accuracy of the numerical solver.

## Resources

- [CIKM 2025 tutorial on continuous-time modeling](https://nde-for-ts.github.io/cikm-2025/), for background on ODEs, CDEs, and SDEs.
- [IJCAI 2025 review of neural differential equations for time series]({{ '/ijcai-2025/' | relative_url }}), for theory, numerical methods, and benchmarks.

<script defer src="{{ '/assets/js/ksc-2026-video.js' | relative_url }}"></script>
