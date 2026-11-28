---
layout: page
title: Honors & Awards
permalink: /honors/
description: Academic distinctions, competitive scholarships, and recognitions.
nav: true
nav_order: 3
---

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap: 20px; margin: 30px 0;">

{% assign awards = "France Excellence Eiffel Scholarship|French Ministry for Europe and Foreign Affairs|Awarded an international graduate scholarship. Declined to pursue graduate studies at Stanford University.;Graduate Scholarship|Stanford University|Merit-based graduate funding in Bioengineering.;Graduate Studies Scholarship|SECIHTI|Government-funded scholarship supporting international graduate education.;Exportación de Talentos|Government of Sonora|Educational funding for graduate studies abroad.;Outstanding Academic Trajectory Award|Tecnológico de Monterrey|Recognized among the top 1% of students in the School of Engineering and Sciences.;Graduation Representative|Tecnológico de Monterrey|Selected to represent the graduating class of the School of Engineering and Sciences.;Highest Academic Talent Scholarship|Tecnológico de Monterrey|Merit-based scholarship recognizing outstanding academic achievement.;Roberto Rocca Scholarship|Roberto Rocca Education Program|Recognition of academic excellence and potential in engineering." | split: ";" %}

{% for award in awards %}
{% assign item = award | split: "|" %}

<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-left: 4px solid #F28C28; border-radius: 10px; padding: 24px;">

<i class="fas fa-award" style="font-size: 26px; color: #F28C28; margin-bottom: 15px;"></i>

<h3 style="font-size: 1.2rem; font-weight: 600;">
{{ item[0] }}
</h3>

<p style="color: var(--global-theme-color); font-weight: 500;">
{{ item[1] }}
</p>

<p style="font-size: 0.95rem; margin-bottom: 0;">
{{ item[2] }}
</p>

</div>

{% endfor %}

</div>
