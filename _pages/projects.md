---
layout: page
permalink: /projects/
title: Projects
description: Some projects I've worked for my own learning
nav: true
nav_order: 5
_styles: >
  .app-embed {
    position: relative;
    width: 100%;
    height: 80vh;
    min-height: 600px;
    margin-bottom: 0.75rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 8px;
    overflow: hidden;
  }
  .app-embed iframe {
    width: 100%;
    height: 100%;
    border: 0;
    display: block;
  }
  .app-embed-note {
    font-size: 0.85rem;
    color: var(--global-text-color-light);
  }
  @media (max-width: 768px) {
    .app-embed {
      display: none;
    }
  }
---

### **Causal Inference Simulator**

<div class="app-embed">
  <iframe
    src="https://causal-simulator-541479313754.us-central1.run.app/?embed=true"
    title="Causal Inference Simulator"
    loading="lazy"
    allow="clipboard-write"
  ></iframe>
</div>

<p class="app-embed-note">
  <a href="https://causal-simulator-541479313754.us-central1.run.app" target="_blank" rel="noopener">Open the simulator in a new tab &rarr;</a>
  It's hosted on Cloud Run, so it may take a few seconds to spin up on first visit.
</p>

### **Switchback Testing Simulator**

A simulated ride-sharing market where a standard A/B test on drivers reports a large gain that is really just rides taken from the control group. Randomizing the whole market by time block (a switchback test) removes that bias.

<div class="app-embed">
  <iframe
    src="https://switchback-simulator-541479313754.us-central1.run.app/?embed=true"
    title="Switchback Testing Simulator"
    loading="lazy"
    allow="clipboard-write"
  ></iframe>
</div>

<p class="app-embed-note">
  <a href="https://switchback-simulator-541479313754.us-central1.run.app" target="_blank" rel="noopener">Open the app in a new tab &rarr;</a>
  It's hosted on Cloud Run, so it may take a few seconds to spin up on first visit.
</p>

### **Price Elasticity with Double Machine Learning**

Rain and rush hour raise both prices and demand, so a simple regression on this simulated data suggests that higher prices increase demand. Double machine learning adjusts for those confounders and recovers the true negative price effect, including how it varies by income tier.

<div class="app-embed">
  <iframe
    src="https://dml-price-elasticity-541479313754.us-central1.run.app/?embed=true"
    title="Price Elasticity with Double Machine Learning"
    loading="lazy"
    allow="clipboard-write"
  ></iframe>
</div>

<p class="app-embed-note">
  <a href="https://dml-price-elasticity-541479313754.us-central1.run.app" target="_blank" rel="noopener">Open the app in a new tab &rarr;</a>
  It's hosted on Cloud Run, so it may take a few seconds to spin up on first visit.
</p>
