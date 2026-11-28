---
layout: page
title: Honors & Awards
permalink: /honors/
description: Academic distinctions, competitive scholarships, fellowships, and leadership recognitions.
nav: true
nav_order: 3
---

{% assign scholarships = "SECIHTI Postgraduate Scholarship Abroad|Government of Mexico|2025|Competitive scholarship supporting my M.S. studies in Bioengineering at Stanford University. Value: USD 34,925.;France Excellence Eiffel Scholarship|French Government|2025|Awarded for master's studies at the University of Lille. Value: €1,181 per month for two years. Opted to pursue my M.S. at Stanford University.;Exportación de Talentos|Juventudes Guanajuato, Mexico|2025|Competitive educational funding supporting my M.S. studies at Stanford University. MXN 700,000 in conditionally forgivable educational financing.;MCQST Summer Bachelor Program Fellowship|Munich Center for Quantum Science and Technology|2024|Fully funded research fellowship at the Technical University of Munich. Selected among the top 4% of applicants.;Academic Talent Scholarship|Tecnológico de Monterrey|2020–2024|Merit-based scholarship covering 70% of undergraduate tuition, the highest institutional merit-scholarship tier available.;Roberto Rocca Scholarship|Ternium|2022–2023|Merit-based scholarship recognizing academic excellence in engineering. Value: USD 1,000." | split: ";" %}

{% assign honors = "Outstanding Academic Trajectory Award|Tecnológico de Monterrey|2024|Recognized among the top 1% of students across the School of Engineering and Sciences.;Graduation Representative|Tecnológico de Monterrey|2024|Selected to represent the School of Engineering and Sciences at the 2024 graduation ceremony.;Second Place, Research Poster Competition|II State Congress of Science and Materials Engineering|2023|Recognized for research on zinc oxide quantum-dot nanosystems for controlled drug release.;First Place, Tec Social Challenge|Tecnológico de Monterrey|2020|Awarded first place in the Tec Social Challenge." | split: ";" %}

{% assign diplomas = "International Diploma in Scientific Communication and Public Engagement|Instituto Mexicano de Fauna, Flora y Sustentabilidad Social|2024|Completed a 120-hour program and received an honorable mention.;International Diploma in Multicultural Learning and Global Leadership|Tecnológico de Monterrey|2020–2024|Multidisciplinary training in multicultural learning, global leadership, and intercultural competencies.;Student Development Diploma in Professional and Social Leadership|Tecnológico de Monterrey|2024|Recognition of over 2,000 hours of professional development activities, primarily in scientific research, alongside leadership and social development." | split: ";" %}

{% assign sections = "Scholarships & Fellowships|Academic Honors & Competitions|Diplomas & Leadership" | split: "|" %}

{% for section in sections %}

<h2 style="color: var(--global-theme-color); margin-top: 35px; margin-bottom: 20px;">{{ section }}</h2>

{% case forloop.index %}
{% when 1 %}
{% assign awards = scholarships %}
{% assign symbol = "award" %}
{% when 2 %}
{% assign awards = honors %}
{% assign symbol = "trophy" %}
{% when 3 %}
{% assign awards = diplomas %}
{% assign symbol = "graduation-cap" %}
{% endcase %}

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 320px), 1fr)); gap: 20px; margin-bottom: 35px;">
{% for award in awards %}
{% assign item = award | split: "|" %}
<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-left: 4px solid #F28C28; border-radius: 10px; padding: 24px;">
<div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
<i class="fas fa-{{ symbol }}" style="font-size: 26px; color: #F28C28;"></i>
<span style="font-size: 0.85rem; font-weight: 600; color: var(--global-hover-color);">{{ item[2] }}</span>
</div>
<h3 style="font-size: 1.2rem; font-weight: 600;">{{ item[0] }}</h3>
<p style="color: var(--global-theme-color); font-weight: 500;">{{ item[1] }}</p>
<p style="font-size: 0.95rem; line-height: 1.7; margin-bottom: 0;">{{ item[3] }}</p>
</div>
{% endfor %}
</div>

{% endfor %}
