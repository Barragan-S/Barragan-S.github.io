---
layout: page
title: Gallery
permalink: /gallery/
description: Moments from my scientific, academic, and international journey.
nav: true
nav_order: 6
---

{% assign photos = "gallery-Center-for-Virology-and-Vaccine-Research-BIDMC-2026.jpg|Center for Virology and Vaccine Research|BIDMC · Boston, 2026;gallery-Stanford.jpg|Stanford University|California;gallery-MCQST-Symposium-Summer-2024.jpg|MCQST Summer Research Symposium|Munich, 2024;gallery-MCQST-Cohort-2024.jpg|MCQST Summer Research Cohort|Munich, 2024;gallery-MIT.nano-Cleanroom-Team.jpg|Microfabrication Cleanroom Team|MIT.nano · Cambridge, 2024;gallery-Artzi-Lab-2024.jpg|Artzi Lab|Boston, 2024;gallery-Wyss-Institute-Artzi-Lab-2024.jpg|Wyss Institute|Artzi Lab · Boston, 2024;gallery-MIT.nano-Cleanroom-Certificate.jpg|Microfabrication Training Certificate|MIT.nano · Cambridge, 2024;gallery-clinical-shadowing-2025.jpg|Clinical Shadowing Experience|2025;gallery-Cambridge-Science-Festival-2024.jpg|Cambridge Science Festival|Cambridge;gallery-Top-1%25-Outstanding-Student-2024.jpg|Outstanding Academic Trajectory Award — Top 1%|Tecnológico de Monterrey, 2024;gallery-Engineering-School-Representative-Patada-del-Exito.jpg|Engineering School Graduation Representative|Patada del Éxito, 2024;gallery-Engineering-School-Representative-Time-Capsule.jpg|Engineering School Time Capsule|Tecnológico de Monterrey, 2024" | split: ";" %}

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap: 22px; margin: 30px 0;">
{% for photo in photos %}
{% assign item = photo | split: "|" %}
{% assign path = "/assets/img/" | relative_url | append: item[0] %}

<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-radius: 12px; overflow: hidden;">

<a href="{{ path }}" target="_blank" rel="noopener" style="display: block;">
<img src="{{ path }}" alt="{{ item[1] }}" loading="lazy" style="display: block; width: 100%; height: 280px; object-fit: contain; object-position: center; background: var(--global-card-bg-color);">
</a>

<div style="padding: 18px; border-top: 3px solid #F28C28;">
<h3 style="font-size: 1.05rem; font-weight: 600; margin-bottom: 6px;">{{ item[1] }}</h3>
<p style="color: var(--global-theme-color); font-size: 0.85rem; margin-bottom: 0;">{{ item[2] }}</p>
</div>

</div>
{% endfor %}
</div>
