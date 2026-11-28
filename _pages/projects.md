---
layout: page
title: Research
permalink: /projects/
description: Exploring the intersection of engineering, biology, and translational medicine.
nav: true
nav_order: 1
---

## Selected Research Experiences

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr)); gap: 24px; margin: 30px 0;">

{% assign research = site.projects | where: "category", "research" | sort: "importance" %}

{% for project in research %}

<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-top: 4px solid #F28C28; border-radius: 12px; overflow: hidden;">

<a href="{{ project.url | relative_url }}" style="color: inherit; text-decoration: none; display: block;">

{% if project.img %}
<div style="background: #FFFFFF; height: 160px; padding: 20px; display: flex; align-items: center; justify-content: center;">
<img src="{{ project.img | relative_url }}" alt="{{ project.institution }}" style="width: 100%; height: 120px; object-fit: contain;">
</div>
{% endif %}

<div style="padding: 22px;">

<p style="font-size: 0.85rem; color: var(--global-theme-color); font-weight: 600; margin-bottom: 8px;">
{{ project.institution }}
</p>

<h3 style="font-size: 1.3rem; font-weight: 600; margin-bottom: 12px;">
{{ project.title }}
</h3>

<p style="font-size: 0.95rem; line-height: 1.6;">
{{ project.description }}
</p>

<span style="color: #D97720; font-weight: 600;">
Explore research →
</span>

</div>

</a>

</div>

{% endfor %}

</div>


## Selected Research Experiences

<div class="research-grid">

  {% assign research = site.projects | where: "category", "research" | sort: "importance" %}

  {% for project in research %}
    <div class="research-card">
      <a href="{{ project.url | relative_url }}" style="color: inherit; text-decoration: none;">
        {% if project.img %}
          <img src="{{ project.img | relative_url }}" alt="{{ project.title }}">
        {% endif %}
        <div class="research-card-content">
          <h3>{{ project.title }}</h3>
          <p><strong>{{ project.institution }}</strong></p>
          <p>{{ project.description }}</p>
          <span style="color: var(--global-theme-color);">Explore research →</span>
        </div>
      </a>
    </div>
  {% endfor %}

</div>

## Additional Research Experience

- **Institute of Applied Nanotechnology (INA)** — Research and Development
- **Tecnológico de Monterrey** — Core Lab Genomics

## Specialized Technical Training

- **MIT.nano — Massachusetts Institute of Technology** — Micro/Nanofabrication Training

## Academic & Research Journey

<div style="border-left: 2px solid var(--global-theme-color); padding-left: 24px; margin: 30px 0;">

<h4>2026 | Boston, United States</h4>
<strong>Harvard Medical School / BIDMC — Barouch Lab</strong>
<p>Vaccine development, molecular engineering, and immunology.</p>

<h4>2025–Present | Stanford, United States</h4>
<strong>Stanford University — Yang Lab</strong>
<p>M.S. in Bioengineering and research in biomaterials and therapeutic delivery.</p>

<h4>2024 | Munich, Germany</h4>
<strong>Technical University of Munich / MCQST — Bucher Lab</strong>
<p>Quantum sensing and biological applications.</p>

<h4>2024 | Cambridge, United States</h4>
<strong>MIT.nano</strong>
<p>Hands-on microfabrication and cleanroom training.</p>

<h4>2023–2024 | Boston, United States</h4>
<strong>Harvard Medical School / BWH / Wyss Institute — Artzi Lab</strong>
<p>Nanocomposite therapeutic platforms for cancer treatment.</p>

<h4>2020–2024 | Mexico</h4>
<strong>Tecnológico de Monterrey</strong>
<p>B.S. in Nanotechnology Engineering, with additional research experience at INA (2023) and Core Lab Genomics (2024).</p>

</div>

