---
layout: default
title: Home
permalink: /
featured_publications: [P10, P11, P01, P02, P03]
---

<div class="hero">
  <img class="hero-photo" src="{{ site.author.photo | relative_url }}" alt="{{ site.author.name }}">
  <div class="hero-text">
    <h1>{{ site.author.name }}</h1>
    <p class="hero-role">{{ site.author.role }}, {{ site.author.affiliation }}</p>
    <p class="hero-place">{{ site.author.lab }} &middot; {{ site.author.location }}</p>
    <ul class="linkbar">
      <li><a class="primary" href="{{ site.author.cv | relative_url }}">CV (PDF)</a></li>
      {% for l in site.links %}
      <li><a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.name }}</a></li>
      {% endfor %}
      <li><a href="mailto:{{ site.author.email }}">Email</a></li>
    </ul>
  </div>
</div>

Senior Researcher at the Electronics and Telecommunications Research
Institute (ETRI) since 2021, and previously a Staff Engineer at Samsung
Research, Samsung Electronics. B.S. (2012) and Ph.D. (2019) in physics from
Pohang University of Science and Technology (POSTECH), with doctoral work on
the statistical physics of complex systems.

My research applies machine learning to scientific, clinical and industrial
data, drawing on statistical physics and complex systems. It asks how the
structure of a system, the timing of its events, the relations among its parts
and the modalities in which it is observed, can be turned into models that
predict, generate and explain. My current work develops science-specialized
encoders and tokenizers, with applications to drug discovery. Earlier work
on speech-based cognitive assessment produced an MCI screening model that was
deployed in the field and transferred to two companies in 2026.

<ul class="keywords">
  <li>AI for science and complex systems</li>
  <li>Graph learning and constrained generation</li>
  <li>Event-sequence learning</li>
  <li>Multimodal cognitive assessment</li>
</ul>

[Read more about my research →]({{ '/research/' | relative_url }})

## Selected publications

{% assign featured_keys = page.featured_publications | join: "," %}
{% include research-papers.html keys=featured_keys %}

[View all publications →]({{ '/publications/' | relative_url }})

## Contact

<div class="rows">
  <div class="row">
    <div class="row-when">Email</div>
    <div class="row-what">
      <p><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></p>
      <p class="sub"><a href="mailto:{{ site.author.email_alt }}">{{ site.author.email_alt }}</a></p>
    </div>
  </div>
  <div class="row">
    <div class="row-when">Profiles</div>
    <div class="row-what">
      <p class="inline-list">{% for l in site.links %}<a href="{{ l.url }}" target="_blank" rel="noopener">{{ l.name }}</a>{% unless forloop.last %} &middot; {% endunless %}{% endfor %}</p>
    </div>
  </div>
</div>
