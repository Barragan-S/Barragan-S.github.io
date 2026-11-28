---
layout: page
title: Technical Expertise
permalink: /expertise/
description: Experimental and computational experience across bioengineering, nanotechnology, and molecular sciences.
nav: true
nav_order: 5
---

<div style="width: 65px; height: 3px; background: #F28C28; margin: 25px 0;"></div>

{% assign expertise = "Biomaterials &amp; Therapeutic Delivery|Polymeric nanoparticle synthesis and formulation;Lipid nanoparticle encapsulation;Injectable hydrogel development;Drug encapsulation and controlled release;Microencapsulation;Lyophilization#Materials Characterization|Dynamic light scattering (DLS);Oscillatory rheometry;Scanning electron microscopy (SEM);UV–Vis absorption and fluorescence spectroscopy;Inductively coupled plasma optical emission spectroscopy (ICP-OES);Fourier-transform infrared spectroscopy (FTIR);Thermogravimetric analysis (TGA)#Molecular Biology &amp; mRNA Therapeutics|DNA cloning and Gibson assembly;Polymerase chain reaction (PCR);Bacterial transformation;Plasmid preparation (miniprep and maxiprep);DNA extraction, purification, and linearization;In vitro transcription (IVT);Nucleic acid quality control;Sequencing-library preparation#Virology &amp; Immunology|Viral neutralization assays;High-throughput assay development;Enzyme-linked immunosorbent assay (ELISA);Plaque and focus-forming assays;HIV pseudovirus production;Viral titration;Viral load quantification#Cell Biology &amp; In Vitro Studies|Mammalian cell culture;MTS cell-viability assays;Aseptic techniques;In vitro therapeutic formulation evaluation#In Vivo Research|Animal handling;Blood collection;Tissue collection;Biological sample processing;Preclinical vaccine evaluation#Microfabrication &amp; Quantum Sensing|Hands-on microfabrication training at MIT.nano;Cleanroom practices;NV-center quantum sensing;Microwave pulse parameter optimization;Surface coatings for cell adhesion#Computational Tools|Python;Experimental data analysis;Scientific data visualization" | split: "#" %}

{% for section in expertise %}
{% assign item = section | split: "|" %}
{% assign skills = item[1] | split: ";" %}

<div style="display: flex; gap: 22px; padding: 28px 0; border-bottom: 1px solid var(--global-divider-color);">

<div style="color: #D97720; font-size: 1.4rem; font-weight: 300; min-width: 28px;">
{% if forloop.index < 10 %}0{% endif %}{{ forloop.index }}
</div>

<div style="flex: 1; min-width: 0;">

<h4 style="color: var(--global-theme-color); font-weight: 500; margin-bottom: 20px;">
{{ item[0] }}
</h4>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr)); column-gap: 25px; row-gap: 12px;">

{% for skill in skills %}

<div style="display: flex; align-items: baseline; gap: 10px;">
<span style="color: #F28C28; font-size: 0.85rem;">•</span>
<span style="font-size: 0.95rem; line-height: 1.7;">{{ skill }}</span>
</div>

{% endfor %}

</div>

</div>

</div>

{% endfor %}

<h2 style="margin-top: 40px;">Languages</h2>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 25px; margin: 25px 0;">

<div>
<h5 style="color: var(--global-theme-color); font-weight: 500;">Spanish</h5>
<p>Native</p>
</div>

<div>
<h5 style="color: var(--global-theme-color); font-weight: 500;">English</h5>
<p>C1 — Advanced</p>
</div>

<div>
<h5 style="color: var(--global-theme-color); font-weight: 500;">German</h5>
<p>B1 — Intermediate</p>
</div>

</div>

<div style="border-top: 1px solid var(--global-divider-color); margin-top: 35px; padding-top: 20px;">
<a href="{{ '/projects/' | relative_url }}">Explore my research experiences →</a>
</div>
