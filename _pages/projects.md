---
layout: page
title: Research
permalink: /projects/
description: Exploring the intersection of engineering, biology, and translational medicine.
nav: true
nav_order: 1
---

<style>
  .research-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 24px;
    margin: 30px 0;
  }

  .research-card {
    border: 1px solid var(--global-divider-color, #888);
    border-radius: 10px;
    overflow: hidden;
    transition: transform 0.2s ease;
  }

  .research-card:hover {
    transform: translateY(-4px);
  }

  .research-card img {
    width: 100%;
    height: 190px;
    object-fit: contain;
    background: white;
    padding: 20px;
  }

  .research-card-content {
    padding: 20px;
  }

  @media (max-width: 600px) {
    .research-grid {
      grid-template-columns: 1fr;
    }
  }
</style>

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

