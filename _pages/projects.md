---
layout: page
title: Research
permalink: /projects/
description: Exploring the intersection of engineering, biology, and translational medicine.
nav: true
nav_order: 1
---

## Selected Research Experiences

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 360px), 1fr)); max-width: 1050px; gap: 24px; margin: 30px auto;">
{% assign research = site.projects | where: "category", "research" | sort: "importance" %}
{% assign dates = "2025–Present,2026,2024,2023–2024" | split: "," %}
{% for project in research %}
<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-top: 4px solid #F28C28; border-radius: 12px; overflow: hidden;">
<a href="{{ project.url | relative_url }}" style="color: inherit; text-decoration: none; display: block;">
<div style="background: white; height: 160px; padding: 20px; display: flex; align-items: center; justify-content: center;">
<img src="{{ project.img | relative_url }}" alt="{{ project.institution }}" style="width: 100%; max-width: 280px; height: 120px; object-fit: contain;">
</div>
<div style="padding: 24px;">
<p style="font-size: 0.85rem; font-weight: 600; color: var(--global-hover-color);">{{ dates[forloop.index0] }}</p>
<p style="font-size: 0.9rem; color: var(--global-theme-color); font-weight: 600;">{{ project.institution }}</p>
<h3 style="font-size: 1.35rem; font-weight: 600;">{{ project.title }}</h3>
<p style="font-size: 0.95rem; line-height: 1.7;">{{ project.description }}</p>
<span style="color: var(--global-hover-color); font-weight: 600;">Explore research →</span>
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
