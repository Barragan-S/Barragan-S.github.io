---
layout: page
title: Expertise
permalink: /expertise/
description: Experimental and engineering capabilities across multiple scientific disciplines.
nav: true
nav_order: 5
---

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 290px), 1fr)); gap: 20px; margin: 30px 0;">

{% assign fields = "flask|Biomaterials & Drug Delivery|Polymeric nanoparticles,Polymeric micelles,Lipid nanoparticles,Injectable hydrogels,Drug encapsulation,Controlled release,Microencapsulation,Lyophilization;dna|Molecular Biology & Genetic Engineering|Molecular cloning,Gibson assembly,Site-directed mutagenesis,PCR and qPCR,DNA purification and linearization,In vitro transcription,mRNA production;shield-alt|Immunology & Biological Evaluation|Mammalian cell culture,ELISA,Viral neutralization assays,Cell-based assays,Preclinical research;microscope|Materials Characterization|Dynamic light scattering (DLS),Scanning electron microscopy (SEM),Rheology,FTIR,TGA,Physicochemical characterization;microchip|Microfabrication & Emerging Technologies|Microfluidics,Micro/nanofabrication,Cleanroom training,Quantum sensing;chart-line|Experimental Design & Data Analysis|Experimental design,Statistical analysis,Experimental optimization,Quantitative characterization,Scientific data visualization" | split: ";" %}

{% for field in fields %}
{% assign item = field | split: "|" %}
{% assign skills = item[2] | split: "," %}

<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-top: 3px solid #F28C28; border-radius: 10px; padding: 24px;">

<i class="fas fa-{{ item[0] }}" style="font-size: 28px; color: #F28C28; margin-bottom: 15px;"></i>

<h3 style="color: var(--global-theme-color); font-size: 1.25rem; font-weight: 600;">
{{ item[1] }}
</h3>

<ul style="padding-left: 20px; line-height: 1.9; margin-bottom: 0;">

{% for skill in skills %}
<li>{{ skill }}</li>
{% endfor %}

</ul>

</div>

{% endfor %}

</div>

## Specialized Technical Training

- **MIT.nano** — Micro/Nanofabrication
- **Stanford Nano Shared Facilities** — Materials Characterization
- **Beth Israel Deaconess Medical Center** — Biosafety Training
