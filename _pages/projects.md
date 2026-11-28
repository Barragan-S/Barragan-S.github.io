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

<h2 style="margin-top: 45px;">Additional Research Experiences</h2>

<div style="width: 65px; height: 3px; background: #F28C28; margin: 20px 0;"></div>

<div style="padding: 20px 0 25px; border-bottom: 1px solid var(--global-divider-color);">

<h4 style="color: var(--global-theme-color); font-weight: 500;">Core Genomics Laboratory</h4>

<p style="font-weight: 500; margin-bottom: 6px;">Tecnológico de Monterrey · Mexico</p>

<div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; margin-bottom: 15px; font-size: 0.9rem;">
<span>Undergraduate Researcher | Dr. Alejandra Chávez Santoscoy</span>
<span style="color: var(--global-hover-color);">September – December 2024</span>
</div>

<p style="line-height: 1.8;">
Contributed to genomic studies of contemporary and ancestral plant specimens through DNA extraction and purification, PCR amplification, sequencing-library preparation, and Sanger sequencing and fragment-analysis workflows.
</p>

<p style="font-size: 0.85rem; color: var(--global-text-color-light); margin-bottom: 0;">
Plant genomics · Molecular biology · DNA sequencing
</p>

</div>

<div style="padding: 25px 0; border-bottom: 1px solid var(--global-divider-color);">

<h4 style="color: var(--global-theme-color); font-weight: 500;">Institute of Applied Nanotechnology (INA)</h4>

<p style="font-weight: 500; margin-bottom: 6px;">Mexico · Remote research collaboration</p>

<div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; margin-bottom: 15px; font-size: 0.9rem;">
<span>Research Student | Yosemik Arjuna</span>
<span style="color: var(--global-hover-color);">January – April 2023</span>
</div>

<p style="line-height: 1.8;">
Conducted literature-based research and proposed zinc oxide quantum-dot nanosystems for controlled drug delivery. Coordinated research directions with laboratory teammates and contributed to a technical report and conference poster.
</p>

<p style="font-size: 0.85rem; color: var(--global-text-color-light); margin-bottom: 0;">
Nanomedicine · Quantum dots · Controlled drug delivery
</p>

</div>

<h2 style="margin-top: 45px;">Specialized Technical Training</h2>

<div style="width: 65px; height: 3px; background: #F28C28; margin: 20px 0;"></div>

<div style="padding: 20px 0 25px; border-bottom: 1px solid var(--global-divider-color);">

<h4 style="color: var(--global-theme-color); font-weight: 500;">MIT.nano — NanoLab</h4>

<p style="font-weight: 500; margin-bottom: 6px;">Massachusetts Institute of Technology</p>

<div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; margin-bottom: 15px; font-size: 0.9rem;">
<span>Microfabrication &amp; Cleanroom Training</span>
<span style="color: var(--global-hover-color);">May 2024</span>
</div>

<p style="line-height: 1.8;">
Completed a one-week, hands-on microfabrication course at MIT.nano, following completion of the online foundations module in April 2023.
</p>

<p style="font-size: 0.85rem; color: var(--global-text-color-light); margin-bottom: 0;">
Microfabrication · Cleanroom practices · Nanotechnology
</p>

</div>

<h2 style="margin-top: 45px;">Scientific Presentations</h2>

<div style="width: 65px; height: 3px; background: #F28C28; margin: 20px 0;"></div>

<h4 style="margin-top: 25px;">Conference &amp; Symposium Presentations</h4>

{% assign presentations = "NOV 2024|Self-Healing Coatings by Microencapsulation for Maximum Durability|24th Expo Ingenierías|Tecnológico de Monterrey · Monterrey, Mexico;AUG 2024|Heat Management in Single-Cell Analysis Using NV-Center Quantum Sensing|MCQST Summer Bachelor Program Symposium|Munich, Germany;JUN 2023|Hydrogels for Water Retention in Agriculture Using Nanotechnology|21st Expo Ingenierías|Tecnológico de Monterrey · Monterrey, Mexico;MAR 2023|Design of Zinc Oxide Quantum-Dot Nanosystems for Controlled Drug Release|II State Congress of Science and Materials Engineering|Tultitlán, Mexico" | split: ";" %}

{% for presentation in presentations %}
{% assign item = presentation | split: "|" %}

<div style="display: flex; gap: 22px; padding: 25px 0; border-bottom: 1px solid var(--global-divider-color);">

<div style="width: 65px; flex-shrink: 0; color: #D97720; font-size: 0.8rem; font-weight: 600; padding-top: 4px;">
{{ item[0] }}
</div>

<div style="flex: 1; min-width: 0;">

<h5 style="color: var(--global-theme-color); font-weight: 500;">
{{ item[1] }}
</h5>

<p style="margin-bottom: 4px;">
{{ item[2] }}
</p>

<p style="font-size: 0.9rem; margin-bottom: 5px;">
{{ item[3] }}
</p>

<p style="font-size: 0.85rem; font-style: italic; margin-bottom: 0;">
{% if item[0] == "MAR 2023" %}
Poster contribution (co-author)
{% else %}
Poster presentation
{% endif %}
</p>

</div>
</div>

{% endfor %}

<h4 style="margin-top: 35px;">Research Group Presentations</h4>

<div style="padding: 20px 0;">

<h5 style="color: var(--global-theme-color); font-weight: 500;">
Peter Yang Lab | Stanford University
</h5>

<p style="color: var(--global-hover-color); font-size: 0.9rem;">
September 2025 – Present
</p>

<p style="line-height: 1.8;">
Regular oral presentations of research progress and experimental findings, approximately twice per academic quarter.
</p>

<p>Topics include:</p>

<ul style="line-height: 1.9;">
<li>Polymeric nanoparticle formulation and characterization</li>
<li>Drug encapsulation and controlled release</li>
<li>Injectable hydrogel development and characterization</li>
</ul>

</div>
