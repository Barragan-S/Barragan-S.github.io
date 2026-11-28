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
