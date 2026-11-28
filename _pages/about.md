---
layout: about
title: About
permalink: /
subtitle: Bioengineering M.S. Student | Stanford University

profile:
  align: right
  image: Santiago.jpg
  image_circular: false
  more_info: >
    <p>Stanford University</p>
    <p>Department of Bioengineering</p>
    <p>California, United States</p>

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<div style="margin: 10px 0 28px 0;">
  <p style="font-size: 1.15rem; color: #4AA3FF; font-weight: 600; margin-bottom: 8px;">
    Translational Bioengineering & Therapeutic Delivery
  </p>

  <p style="font-size: 1.05rem; line-height: 1.7; max-width: 780px; margin-bottom: 18px;">
    I am a bioengineer and researcher interested in biomaterials, nanomedicine, molecular engineering, and therapeutic delivery systems with translational potential.
  </p>

  <div style="display: flex; flex-wrap: wrap; gap: 12px; margin-top: 12px;">
    <a href="/projects/" style="background-color: #1F5FAF; color: white; padding: 10px 18px; border-radius: 8px; text-decoration: none; font-weight: 600;">
      Explore Research
    </a>

    <a href="/cv/" style="background-color: #F28C28; color: white; padding: 10px 18px; border-radius: 8px; text-decoration: none; font-weight: 600;">
      View CV
    </a>
  </div>
</div>

I am a Bioengineering M.S. student at Stanford University with a background in Nanotechnology Engineering from Tecnológico de Monterrey.

My research interests lie at the intersection of biomaterials, nanotechnology, molecular engineering, and translational medicine. I am particularly interested in developing therapeutic delivery platforms that overcome physiological barriers and improve therapeutic efficacy, stability, scalability, and accessibility.

My research experience spans academic institutions in Mexico, the United States, and Germany, encompassing polymeric nanoparticles, injectable hydrogels, cancer therapeutics, mRNA vaccines, and molecular biology.

Currently, I conduct research in the Peter Yang Lab at Stanford University, where I focus on engineering biomaterial-based platforms for localized therapeutic delivery and tissue regeneration.

### Research Interests

- Biomaterials and nanomedicine
- Controlled and targeted drug delivery
- Stimuli-responsive therapeutic platforms
- Gene delivery and mRNA therapeutics
- Regenerative medicine
- Translational bioengineering

### Research, Education & Training

<div style="clear: both; display: flex; flex-wrap: wrap; justify-content: center; gap: 16px; margin: 25px 0 35px;">

  {% assign institutions = "Stanford|Stanford University,BWH|Harvard Medical School,tum|Technical University of Munich,MCQST|MCQST,MIT nano|MIT.nano,Wyss|Wyss Institute,BIDMC|BIDMC,Tec de Monterrey|Tecnológico de Monterrey" | split: "," %}

{% for institution in institutions %}
{% assign item = institution | split: "|" %}
{% assign path = "/assets/img/" | append: item[0] | append: ".png" %}

<div style="flex: 1 1 22%; min-width: 130px; max-width: 220px; height: 105px; background: white; border-radius: 8px; padding: 8px; display: flex; align-items: center; justify-content: center; box-sizing: border-box;">
<img src="{{ path | relative_url }}" alt="{{ item[1] }}" style="width: 100%; height: 100%; max-height: 89px; object-fit: contain;">
</div>

{% endfor %}

</div>



### Research Experience

- **Stanford University** — Peter Yang Lab  
  Biomaterials, therapeutic delivery, and regenerative medicine.

- **Harvard Medical School / Beth Israel Deaconess Medical Center** — Barouch Lab  
  mRNA vaccine development, molecular engineering, and immunology.

- **Technical University of Munich / Munich Center for Quantum Science and Technology (MCQST)** — Bucher Lab  
  Quantum sensing for biological applications.

- **Harvard Medical School / Brigham and Women's Hospital / Wyss Institute** — Artzi Lab  
  Nanocomposite therapeutic platforms for cancer treatment.

#### Additional Research Experience

- **Tecnológico de Monterrey** — Core Lab Genomics
- **Institute of Applied Nanotechnology (INA)** — Research and Development Department

#### Specialized Technical Training

- **MIT.nano — Massachusetts Institute of Technology**  
  Micro/Nanofabrication Training (2023–2024), including in-person laboratory training.

<div style="clear: both; background: #142C46; color: #F5F7FA; border-radius: 12px; padding: 32px; margin: 40px 0; border-left: 5px solid #F28C28;">
<p style="color: #FFB357; font-size: 0.85rem; font-weight: 600; letter-spacing: 2px;">MY RESEARCH VISION</p>
<h2 style="color: #FFFFFF; font-weight: 600;">From scientific innovation to accessible therapeutics.</h2>
<p style="color: #D8E2EC; font-size: 1.05rem; line-height: 1.8;">My long-term goal is to develop innovative therapeutic technologies that bridge the gap between scientific discovery and clinical translation, with accessibility considered from the earliest stages of development.</p>
<p style="color: #FFB357; margin-bottom: 0; font-weight: 500;">Innovation &nbsp; · &nbsp; Clinical Translation &nbsp; · &nbsp; Health Equity</p>
</div>

