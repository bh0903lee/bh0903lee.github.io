---
layout: page
title: Research
subtitle: Machine learning from the structure of scientific, clinical and industrial data.
permalink: /research/
description: Research by Byounghwa Lee on AI for science and complex systems, graph learning and constrained generation, event-sequence learning, and multimodal cognitive assessment.
---

My research builds machine-learning models for scientific, clinical and
industrial data on a basis of statistical physics and complex systems, asking
how a system's structure,
event timing, relations and observed modalities can be turned into models that
predict, generate and explain.

<ul class="keywords">
  <li>AI for science and complex systems</li>
  <li>Graph learning and constrained generation</li>
  <li>Event-sequence learning</li>
  <li>Multimodal and data-efficient learning</li>
</ul>

<figure class="figure">
  <a href="{{ '/assets/img/research-overview.svg' | relative_url }}" target="_blank" rel="noopener" title="Open full-size figure">
    <img src="{{ '/assets/img/research-overview.svg' | relative_url }}" width="1280" height="716" alt="Overview of research threads: healthcare AI, bursty dynamics and complex networks lead to multimodal cognitive assessment, event-sequence learning and constrained graph generation, whose methods and perspective carry into the current AI-for-science work.">
  </a>
  <figcaption>
    How the threads connect. Colours mark where the work was done; dashed boxes
    are ongoing. Click to enlarge.
  </figcaption>
</figure>

## Current work

<div class="theme" id="current-drug-discovery">
  <h3>Scientific representation learning for drug discovery</h3>
  <p>
    Encoders and tokenizers for molecules and proteins, combining sequence and
    3D structure for protein–ligand binding-affinity prediction, with a focus on
    generalization to unseen targets.
  </p>
  <p class="basis">ETRI, since 2026. Ongoing.</p>
</div>

<div class="theme" id="current-event-sequences">
  <h3>Event-sequence learning</h3>
  <p>
    When do the statistical signatures of bursty activity help a neural
    temporal point process, and where should they enter the model?
  </p>
  <p class="basis">
    Builds on the Burst and Memory-aware Transformer (2023) and patent
    applications on time-series pattern prediction. One study published in
    <em>IEEE Access</em> (2026); two more under review.
  </p>
  {% include research-papers.html keys="P11" %}
</div>

<div class="theme" id="current-graph-generation">
  <h3>Graph generation under structural constraints</h3>
  <p>
    Generating and editing graphs that must satisfy several structural
    constraints at once, and how far learned models can replace explicit search.
  </p>
  <p class="basis">
    Grows out of a granted Korean patent
    (<a href="{{ '/patents/#patent-t01' | relative_url }}">KR 10-3005917</a>).
    Manuscript under review.
  </p>
</div>

## Selected research contributions

<div class="theme" id="cognitive-assessment">
  <h3>1. Multimodal learning for cognitive assessment</h3>
  <p>
    Graph models of image–sentence relations in picture-description speech,
    fused with text and audio, for Alzheimer's disease recognition; then one
    model trained across five speech corpora to assess five neurological
    language disorders at once.
  </p>
  <p class="finding">
    <strong>Key finding.</strong> Image–sentence relations alone carry
    diagnostic signal, and cross-modal attention drives most of the multimodal
    gain. Benchmark results, not a clinical validation.
  </p>
  <p class="basis">
    First and corresponding author on all three papers. Granted Korean patent
    (<a href="{{ '/patents/#patent-t04' | relative_url }}">KR 10-2968743</a>) and
    pending application
    (<a href="{{ '/patents/#patent-t05' | relative_url }}">KR 10-2026-0021243</a>),
    both as first inventor. Led to the Korean MCI screening model under
    <a href="#technology-transfer">Technology transfer</a>.
  </p>
  {% include research-papers.html keys="P10,P01,P02,P12" %}
</div>

<div class="theme" id="bursty-dynamics">
  <h3>2. Bursty dynamics and temporal point processes</h3>
  <p>
    Generative models of bursty event sequences, carried into neural
    event-time prediction.
  </p>
  <p class="finding">
    <strong>Key finding.</strong> The scaling relation α + γ = 2 survives
    correlated intervals; in neural models, burst and memory statistics help
    mainly where temporal heterogeneity is strong.
  </p>
  {% include research-papers.html keys="P08,P07,P03" %}
</div>

<div class="theme" id="complex-networks">
  <h3>3. Complex networks and urban structure</h3>
  <p>
    Street networks of 22 Korean cities, related to demographic and economic
    characteristics.
  </p>
  <p class="finding">
    <strong>Key finding.</strong> Cities grouped by centrality inequality share
    demographic and planning traits.
  </p>
  {% include research-papers.html keys="P09" %}
</div>

## Technology transfer and deployment {#technology-transfer}

<div class="theme">
  <p>
    <strong>Korean speech-based MCI screening model</strong> (ETRI, 2024 –
    2026). Primary developer of the classification model and lead contributor
    to its field deployment, including a tablet screening app (2025) and an
    interactive digital-human assessment system (2026). Transferred to two
    companies in 2026. A field deployment, not a commercial service or clinical
    validation; one part of a team project.
  </p>
  <p class="basis">
    Demonstrated at IEEE ICASSP 2025 Show &amp; Tell; see
    <a href="{{ '/publications/#demonstrations-and-other-contributions' | relative_url }}">Publications</a>.
  </p>
</div>

## Industrial and collaborative work

At Samsung Research (2019 – 2021), work covered demand and material-order
forecasting evaluated through inventory simulation, a self-attention model for
multi-touch advertising attribution, and self-supervised cross-domain
recommendation, with a granted Korean patent on advertising engagement
prediction (<a href="{{ '/patents/#patent-t06' | relative_url }}">KR 10-2900832</a>).
At ETRI, collaborative work covered clinical treatment-choice analysis,
predictive coding for data-limited recognition, and classifiers that accept
new features.

{% include research-papers.html keys="P05,P06,P04" %}
