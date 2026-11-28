---
layout: about
title: About
permalink: /
subtitle: M.S. in Bioengineering | Stanford University

profile:
  align: right
  image: Santiago.jpg
  image_circular: false
  more_info: >
    <p>Stanford University</p>
    <p>Department of Bioengineering</p>
    <p>California, United States</p>

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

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

<div style="clear: both; display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 20px; align-items: center; margin: 25px 0 35px 0;">

  {% assign institutions = "Stanford|Stanford University,BWH|Harvard Medical School,tum|Technical University of Munich,MCQST|MCQST,MIT nano|MIT.nano,Wyss|Wyss Institute,BIDMC|BIDMC,Tec de Monterrey|Tecnológico de Monterrey" | split: "," %}

  {% for institution in institutions %}
    {% assign item = institution | split: "|" %}
    {% assign path = "/assets/img/" | append: item[0] | append: ".png" %}
    {% assign logo = site.static_files | where: "path", path | first %}

    <div style="text-align: center; padding: 12px;">
      {% if logo %}
        <img src="{{ path | relative_url }}" alt="{{ item[1] }}" style="width: 100%; max-width: 160px; height: 65px; object-fit: contain; background: white; padding: 8px; border-radius: 5px;">
      {% else %}
        <strong>{{ item[1] }}</strong>
      {% endif %}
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


My long-term goal is to contribute to the development of innovative therapeutic technologies that are not only scientifically impactful but also clinically relevant and accessible.
