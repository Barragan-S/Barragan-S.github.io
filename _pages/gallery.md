---
layout: page
title: Gallery
permalink: /gallery/
description: Moments from my academic, scientific, and international experiences.
nav: true
nav_order: 6
---

## Beyond the Lab

A collection of moments from my research, scientific training, and academic journey across different institutions and countries.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 290px), 1fr)); gap: 24px; margin: 30px 0;">
{% assign photos = site.static_files | sort: "name" %}
{% for photo in photos %}
{% if photo.path contains "/assets/img/gallery-" %}
{% assign caption = photo.basename | remove_first: "gallery-" | replace: "-", " " %}
<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-radius: 12px; overflow: hidden;">
<a href="{{ photo.path | relative_url }}" target="_blank" rel="noopener">
<img src="{{ photo.path | relative_url }}" alt="{{ caption }}" loading="lazy" style="width: 100%; height: 250px; object-fit: cover;">
</a>
<div style="padding: 18px; border-top: 3px solid #F28C28;">
<strong>{{ caption }}</strong>
</div>
</div>
{% endif %}
{% endfor %}
</div>
